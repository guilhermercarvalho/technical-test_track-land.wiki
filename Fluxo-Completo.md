# Explicação íntegra do funcionamento

Este documento percorre o ciclo de vida completo de uma Ordem de Serviço (OS),
do request HTTP até a reserva física no estoque e os caminhos de falha.

## Atores e dados

- **Cliente/operador**: autentica no `ms-ordem-servico` e cria/cancela OS.
- **ms-ordem-servico**: dono do agregado OS e da máquina de estados.
- **ms-estoque**: dono de dispositivos, perfis e reservas.
- **RabbitMQ**: transporte dos eventos.
- **PostgreSQL**: um banco por serviço.
- **Redis**: contadores de rate limit.
- **Prometheus/Grafana**: métricas e dashboard.

## 1. Autenticação, RBAC e refresh

`POST /v1/auth/login` valida usuário/senha (bcrypt) e assina um JWT HS256 curto
(15m) com `sub`, `username`, `role` e `clienteId`. Também emite um refresh token
opaco (hash SHA-256 no banco, 7 dias).

- `POST /v1/auth/refresh` rotaciona o refresh; reutilização revoga a família.
- `POST /v1/auth/logout` revoga o refresh.
- Guards: `JwtAuthGuard`, `RolesGuard` (`ADMIN`/`CLIENTE`).
- `CLIENTE` só acessa suas OS; `ADMIN` vê todas. Acesso indevido responde 404.
- Auditoria: `audit_logs` registra login, refresh, criação/cancelamento,
  reservas e dispositivos.
- Rate limit: `UserThrottlerGuard` usa o `sub` do JWT; login usa IP.
- Correlação: `x-request-id`/`x-trace-id` e span OTel.

- Código: `apps/ms-ordem-servico/src/auth/*`, `packages/shared/src/auth/*`.

## 2. Criação da OS

`POST /v1/ordens` recebe `clienteId`, `veiculoId`, `perfilMonitoramentoId`
(UUIDs). A OS nasce `CRIADA` e `dispositivosReservados=[]`.

1. A transação grava a OS, a linha no **outbox** (`ordem.criada`) e a auditoria.
2. Se enviado `Idempotency-Key`, o claim HTTP, a OS e a resposta ficam na mesma
   transação; repetir retorna a mesma resposta (`Idempotent-Replayed: true`).
3. `OutboxPublisherJob` publica no exchange `trackland.events` com `eventId`
   estável e `correlationId`.
4. Responde 201 com a OS em `CRIADA`.

O commit nunca fica sem evento. Se o broker falhar, o outbox reagenda/DLQ e a
reconciliação reanuncia OS não alocadas.

- Código: `apps/ms-ordem-servico/src/ordens/ordens.service.ts`,
  `apps/ms-ordem-servico/src/idempotency/*`,
  `packages/shared/src/outbox/*`.

## 3. Consumo no estoque

O `OrdemServicoCriadaConsumer` consome `estoque.ordem.criada`.

1. Valida o envelope.
2. Abre uma transação.
3. `IdempotencyService.markProcessed` insere o `eventId` com
   `ON CONFLICT DO NOTHING RETURNING`. Se já existia, a transação termina sem
   efeito.
4. `EstoqueService.reservar`:
   - pega `pg_advisory_xact_lock(hashtext(ordemServicoId))` (serializa a mesma OS);
   - verifica reservas ativas existentes (republicação → devolve as existentes);
   - resolve os tipos exigidos pelo perfil em `perfil_dispositivo`;
   - para cada tipo, seleciona **um** dispositivo com
     `FOR UPDATE SKIP LOCKED LIMIT 1`;
   - se faltar qualquer tipo, **não muta nada** e retorna indisponível;
   - se houver todos, marca os dispositivos como `RESERVADO`, cria as reservas
     com TTL de 30 min e retorna os números de série.
5. Commita a idempotência + reservas + evento de resposta no **outbox**.
6. `OutboxPublisherJob` publica `estoque.reservado` ou `estoque.indisponivel`.

Por que o `LIMIT 1`: sem ele, `FOR UPDATE` bloquearia todas as linhas retornadas
do tipo; outro consumidor concorrente poderia receber `SKIP LOCKED` em tudo e
responder “sem estoque” mesmo com dezenas disponíveis. O teste de integração
cobre esse cenário.

- Código: `apps/ms-estoque/src/estoque/consumers/ordem-servico-criada.consumer.ts`,
  `apps/ms-estoque/src/estoque/estoque.service.ts`,
  `apps/ms-estoque/src/estoque/repositories/dispositivo.repository.ts`.

## 4. Resposta e transição da OS

`EstoqueEventConsumer` consome `estoque.reservado` ou `estoque.indisponivel` no
OS. Para cada um, dentro de uma transação:

1. marca o `eventId` como processado;
2. aplica a transição:
   - `CRIADA/PENDENTE → ALOCADA` (grava `dispositivosReservados`);
   - `CRIADA → PENDENTE` (indisponibilidade);
   - `ALOCADA → PENDENTE` apenas com `motivo=RESERVA_EXPIRADA`;
3. commita.

Transições repetidas são no-op. `CANCELADA` é terminal.

- Código: `apps/ms-ordem-servico/src/ordens/estoque-event.consumer.ts`,
  `apps/ms-ordem-servico/src/ordens/ordem.entity.ts`.

## 5. Cancelamento

`POST /ordens/{id}/cancelar`:

1. OS muda para `CANCELADA` e publica `ordem.cancelada`.
2. Estoque consome, marca idempotência, localiza reservas `ATIVA` da OS e:
   - devolve dispositivos para `DISPONIVEL`;
   - marca reservas como `LIBERADA`;
3. A OS mantém o histórico de `dispositivosReservados`, mas o estoque já está
   livre para outra OS.

## 6. Expiração de reserva

`ReservaExpiradaJob` roda a cada minuto:

1. seleciona reservas `ATIVA` com `expiraEm <= now` (com lock);
2. libera dispositivos (`DISPONIVEL`) e marca reservas `EXPIRADA`;
3. grava `estoque.indisponivel` (`motivo=RESERVA_EXPIRADA`) no outbox;
4. o outbox publica; a OS aceita `ALOCADA → PENDENTE` somente nesse motivo e
   limpa a lista de dispositivos, permitindo nova tentativa.

## 7. Reconciliação

`ReconciliaNaoAlocadasJob` roda a cada 30s e reanuncia `ordem.criada` para OS
`CRIADA`/`PENDENTE`. Isso cobre:

- publish original que falhou;
- estoque temporariamente indisponível;
- mensagens perdidas.

Se o estoque já tiver reservas para a OS, ele as devolve e republica
`estoque.reservado` (self-healing) em vez de reservar de novo.

## 8. Idempotência e falhas

- **Duplicata do mesmo eventId**: `ON CONFLICT DO NOTHING` → sem efeito.
- **Duplicata com eventId novo (reconciliação)**: advisory lock + reservas
  existentes evitam duplicidade na mesma OS.
- **Falha transitória no consumer**: erro é propagado; o Rabbit reencaminha para
  a DLX/DLQ.
- **Falha definitiva no publish**: outbox/publisher registram `FAILED`/DLQ e
  métricas; a reconciliação cobre a OS.
- **Crash durante publish**: linha `PROCESSING` é reivindicada após 60s e o
  `eventId` estável evita efeito duplicado.
- **Payload inválido**: logado e confirmado (ack), sem poluir a DLQ.
- **OS inexistente**: logado e confirmado (ack).
- **Idempotency-Key diferente com mesmo key**: 409 (payload distinto/em andamento).

## 9. O que o cliente vê

- `201 CRIADA`: OS aceita; alocação é assíncrona.
- `200 ALOCADA`: estoque reservado; `dispositivosReservados` preenchido.
- `200 PENDENTE`: sem estoque/perfil não mapeado; reconciliação tentará de novo.
- `200 CANCELADA`: cancelamento aplicado; estoque será liberado de forma
  assíncrona.
- `429`: rate limit (8/min por usuário no POST /v1/ordens).
- `401/403`: token inválido, role insuficiente ou fora do escopo do cliente.

## 10. Onde observar

- Swagger: `/docs` em cada serviço (rotas `/v1`).
- Logs: `docker compose logs -f ms-ordem-servico ms-estoque` e Loki no Grafana.
- Traces: Tempo no Grafana; correlacione por `x-request-id`/`x-trace-id`.
- RabbitMQ: filas e DLQ em `http://localhost:15672`.
- Métricas/SLO: `/metrics`, Prometheus, Alertmanager e Grafana.
- Outbox/auditoria/idempotência: queries em [Operação](Operacao).
