# Arquitetura

## Visão de contexto

```mermaid
flowchart LR
  U[Cliente / operador] -->|HTTP + JWT| OS[ms-ordem-servico]
  OS -->|ordem.criada / ordem.cancelada| MQ[(RabbitMQ)]
  MQ -->|eventos| ES[ms-estoque]
  ES -->|estoque.reservado / indisponivel| MQ
  MQ -->|respostas| OS
  OS --- DB1[(Postgres OS)]
  ES --- DB2[(Postgres Estoque)]
  OS -.-> REDIS[(Redis rate limit)]
  P[Prometheus] -->|scrape /metrics| OS
  P -->|scrape /metrics| ES
  G[Grafana] --> P
  K6[k6] -.->|remote write| P
```

## Fronteiras

| Serviço | Dono dos dados | Expõe | Consome |
| --- | --- | --- | --- |
| `ms-ordem-servico` | `users`, `ordens_servico`, `message_idempotency` | API HTTP autenticada | `estoque.reservado`, `estoque.indisponivel` |
| `ms-estoque` | `dispositivos`, `reservas`, `perfil_dispositivo`, `message_idempotency` | API HTTP de consulta/administração | `ordem.criada`, `ordem.cancelada` |

Não há acesso cruzado a banco. Toda integração é por eventos; consultas HTTP são
somente leitura/administração local de cada serviço.

## Componentes

```mermaid
flowchart TB
  subgraph OS[ms-ordem-servico]
    A[AuthModule] --> S[OrdensService]
    C[OrdensController] --> S
    S --> R[OrdensRepository]
    S --> P[OrdensEventPublisher]
    EC[EstoqueEventConsumer] --> S
    JOB[ReconciliaNaoAlocadasJob] --> S
    MET[OrdensMetricsJob] --> S
  end

  subgraph ES[ms-estoque]
    DC[DispositivosController] --> ESVC[EstoqueService]
    RC[ReservasController] --> ESVC
    OC[OrdemServicoCriadaConsumer] --> ESVC
    XC[OrdemServicoCanceladaConsumer] --> ESVC
    EXP[ReservaExpiradaJob] --> ESVC
    ESVC --> REP[Repositórios]
    ESVC --> PUB[EventPublisher]
  end

  subgraph SH[@trackland/shared]
    CFG[Config]
    MSG[Messaging + Idempotency]
    AUTH[JWT]
    HL[Health]
    MT[Metrics]
    RL[Rate limit]
  end

  OS -.-> SH
  ES -.-> SH
```

## Sequência — criação de OS e alocação

```mermaid
sequenceDiagram
  autonumber
  participant C as Cliente
  participant OS as ms-ordem-servico
  participant DB1 as Postgres OS
  participant MQ as RabbitMQ
  participant ES as ms-estoque
  participant DB2 as Postgres Estoque

  C->>OS: POST /v1/ordens (JWT)
  OS->>DB1: transação: INSERT OS + outbox (ordem.criada)
  OS-->>C: 201 CRIADA
  OS->>DB1: OutboxPublisherJob publica ordem.criada
  OS->>MQ: ordem.criada (envelope estável)
  MQ->>ES: ordem.criada
  ES->>DB2: transação: idempotência + advisory lock da OS
  ES->>DB2: SELECT dispositivo FOR UPDATE SKIP LOCKED LIMIT 1
  alt estoque suficiente
    ES->>DB2: reserva dispositivos + INSERT reservas + outbox
    ES->>MQ: estoque.reservado (via outbox)
    MQ->>OS: estoque.reservado
    OS->>DB1: transação: idempotência + OS ALOCADA
  else estoque insuficiente / perfil não mapeado
    ES->>MQ: estoque.indisponivel
    MQ->>OS: estoque.indisponivel
    OS->>DB1: transação: idempotência + OS PENDENTE
  end
```

## Sequência — cancelamento

```mermaid
sequenceDiagram
  autonumber
  participant C as Cliente
  participant OS as ms-ordem-servico
  participant MQ as RabbitMQ
  participant ES as ms-estoque
  C->>OS: POST /v1/ordens/{id}/cancelar
  OS->>OS: status CANCELADA
  OS->>MQ: ordem.cancelada (via outbox)
  MQ->>ES: ordem.cancelada
  ES->>ES: libera reservas ativas e dispositivos
```

## Sequência — expiração de reserva

```mermaid
sequenceDiagram
  autonumber
  participant JOB as ReservaExpiradaJob
  participant ES as ms-estoque
  participant MQ as RabbitMQ
  participant OS as ms-ordem-servico
  JOB->>ES: expirar reservas com expiraEm <= now
  ES->>ES: dispositivos → DISPONIVEL, reservas → EXPIRADA
  ES->>MQ: estoque.indisponivel (motivo RESERVA_EXPIRADA)
  MQ->>OS: estoque.indisponivel
  OS->>OS: ALOCADA → PENDENTE (limpa dispositivos)
```

## Máquina de estados da OS

```mermaid
stateDiagram-v2
  [*] --> CRIADA
  CRIADA --> PENDENTE: indisponível
  CRIADA --> ALOCADA: reservado
  PENDENTE --> ALOCADA: reservado (reconciliação)
  ALOCADA --> PENDENTE: reserva expirada
  CRIADA --> CANCELADA
  PENDENTE --> CANCELADA
  ALOCADA --> CANCELADA
  CANCELADA --> [*]
```

Invariantes:

- `CANCELADA` é terminal.
- `ALOCADA → PENDENTE` só ocorre com motivo `RESERVA_EXPIRADA`.
- Transições repetidas são no-op (entrega at-least-once).
- `ALOCADA` guarda `dispositivosReservados` (JSONB) para auditoria/consulta.

## Dados

### OS

- `ordens_servico`: agregado principal (`status`, `dispositivosReservados`).
- `users`: credenciais (bcrypt), `role` e `clienteId`.
- `refresh_tokens`: hash do refresh token, expiração, revogação e rotação.
- `http_idempotency`: `Idempotency-Key` → resposta/replay.
- `audit_logs`: trilha de ações (ator, recurso, metadados, correlação).
- `outbox_messages`: eventos pendentes/publicados.
- `message_idempotency`: `eventId` PK, `eventType`, `processadoEm`.

### Estoque

- `dispositivos`: `numeroSerie` único, `tipo`, `status`, `especificacoes`.
- `perfil_dispositivo`: mapeia `perfilMonitoramentoId` → tipos exigidos.
- `reservas`: vínculo dispositivo ↔ OS, `expiraEm`, `status`.
- Índice único parcial garante no máximo uma reserva `ATIVA` por dispositivo.
- `audit_logs`, `outbox_messages`, `message_idempotency`.

## Módulos compartilhados

`@trackland/shared` evita duplicação de infraestrutura:

- ambiente e validação;
- bootstrap HTTP + OpenAPI + correlação (`x-request-id`);
- RabbitMQ, publisher, DLQ;
- **outbox transacional** com publisher/retenção;
- idempotência de mensagens e HTTP;
- JWT/guards + RBAC (`RolesGuard`);
- **auditoria persistente**;
- health/readiness;
- métricas Prometheus + profundidade de fila/DLQ;
- **OpenTelemetry** (traces) e shutdown;
- rate limit Redis por usuário.

## Decisões relevantes

- **Banco por serviço**: autonomia e isolamento; sem JOINs cross-service.
- **Eventos para escrita cross-service**: baixo acoplamento e tolerância a falhas.
- **HTTP apenas para leitura/administração local**: consultas não disparam efeitos
  em outro serviço.
- **Idempotência no consumidor**: entrega at-least-once com efeito exatamente uma
  vez por `eventId`; para a mesma OS, advisory lock evita duplicidade.
- **Reconciliação**: compensa falhas de publicação e indisponibilidade temporária.
- **Outbox**: commit e evento são atômicos; o publisher usa `eventId` estável
  e os consumidores deduplicam.
- **DLQ**: falhas definitivas não bloqueiam o fluxo principal.
- **RBAC/escopo**: clientes só veem/cancelam suas OS; admin vê tudo.
- **Observabilidade**: traces OTel no Tempo, logs no Loki, métricas/SLO no
  Prometheus/Grafana e alertas no Alertmanager.
- **API**: versionamento URI (`/v1`), paginação e `Idempotency-Key`.

Detalhes de eventos em [`EVENTOS.md`](Eventos) e decisões em
[`DECISOES.md`](Decisoes).
