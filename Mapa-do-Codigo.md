# Mapa do código

Este mapa ajuda a navegar pelo repositório partindo do comportamento, não da
estrutura de pastas.

## Leia nesta ordem

1. [`Visao-Geral`](Visao-Geral) — o que o projeto faz e como rodar.
2. [`Fluxo-Completo`](Fluxo-Completo) — ciclo de vida da OS passo a passo.
3. [`Arquitetura`](Arquitetura) — fronteiras, componentes e sequências.
4. [`Eventos`](Eventos) — mensageria, outbox, idempotência e DLQ.
5. [`Mapa do código`](Mapa-do-Codigo) — este documento.
6. [`Testes`](Testes) e [`Operacao`](Operacao) — validação e runbook.

## Estrutura

```
apps/ms-ordem-servico/
  src/main.ts                 bootstrap + Swagger
  src/tracing.ts              inicializa OTel antes do Nest
  src/app.module.ts           módulos globais
  src/auth/                   login, refresh, users, seeder, guards
  src/ordens/                 controller, service, entidade, repositório, consumers, jobs
  src/idempotency/            Idempotency-Key HTTP + cleanup
  src/database/migrations/    schema OS

apps/ms-estoque/
  src/main.ts                 bootstrap + Swagger
  src/tracing.ts              OTel
  src/app.module.ts           módulos globais
  src/estoque/
    entities/                 Dispositivo, Reserva, PerfilDispositivo
    repositories/             SQL, locks, paginação
    consumers/                ordem.criada / ordem.cancelada
    jobs/                     expiração e métricas
    controllers/              dispositivos e reservas
    estoque.service.ts        reserva/liberação/expiração/auditoria
    estoque.seeder.ts         seed de perfis e dispositivos

packages/contracts/           eventos, enums, paginação, DTOs
packages/shared/              módulos NestJS compartilhados
docker/                       Postgres, Prometheus, Alertmanager, Grafana, Loki, Tempo, OTel
k6/                           cenários funcionais e de carga
.github/workflows/            CI, E2E, performance e CD
```

## Ciclo de uma requisição HTTP

```
HTTP request
  → correlationMiddleware (x-request-id / span)
  → ValidationPipe
  → Controller (JwtAuthGuard/RolesGuard)
  → Service (regra de negócio)
  → Repository / DataSource.transaction
  → OutboxService.enqueue (quando gera evento)
  → AuditService.record
  → response
```

Exemplos:

- `POST /v1/ordens`: `OrdensController.criar` → `OrdensService.criar`
  (ou `criarIn` com `Idempotency-Key`).
- `POST /v1/ordens/:id/cancelar`: `OrdensController.cancelar` →
  `OrdensService.cancelar`.
- `POST /v1/dispositivos`: `DispositivosController.criar` →
  `EstoqueService.criarDispositivo` (admin).

## Ciclo de um evento

```
transação de negócio
  → outbox_messages (PENDING)
  → commit
  → OutboxPublisherJob (claim)
  → EventPublisher (retry/DLQ)
  → RabbitMQ
  → consumer (@RabbitSubscribe)
  → IdempotencyService.markProcessed
  → efeito de negócio
  → commit
```

Arquivos-chave:

- `packages/shared/src/outbox/outbox-publisher.job.ts` — claim/publicação.
- `packages/shared/src/messaging/event-publisher.service.ts` — retry/DLQ.
- `packages/shared/src/messaging/idempotency/idempotency.service.ts` —
  `ON CONFLICT DO NOTHING RETURNING`.
- `apps/ms-ordem-servico/src/ordens/estoque-event.consumer.ts` — respostas do
  estoque.
- `apps/ms-estoque/src/estoque/consumers/*` — eventos da OS.

## Onde encontrar cada assunto

| Assunto | Arquivo/página |
| --- | --- |
| Máquina de estados | `apps/ms-ordem-servico/src/ordens/ordem.entity.ts` |
| Criação/cancelamento com outbox/auditoria | `apps/ms-ordem-servico/src/ordens/ordens.service.ts` |
| RBAC/escopo por cliente | `apps/ms-ordem-servico/src/ordens/ordens.service.ts`, `packages/shared/src/auth/roles.guard.ts` |
| Refresh/rotação/reuse detection | `apps/ms-ordem-servico/src/auth/auth.service.ts` |
| Idempotency-Key HTTP | `apps/ms-ordem-servico/src/idempotency/http-idempotency.service.ts` |
| Reserva concorrente | `apps/ms-estoque/src/estoque/estoque.service.ts` e `repositories/dispositivo.repository.ts` |
| Expiração | `apps/ms-estoque/src/estoque/jobs/reserva-expirada.job.ts` |
| Auditoria | `packages/shared/src/audit/audit.service.ts` |
| Correlação/OTel | `packages/shared/src/correlation/*`, `packages/shared/src/tracing/*` |
| Métricas/filas/DLQ | `packages/shared/src/metrics/*` |
| Migrations | `apps/*/src/database/migrations/*` |
| Contratos | `packages/contracts/src/*` |

## Banco de dados

- OS: `users`, `refresh_tokens`, `ordens_servico`, `outbox_messages`,
  `audit_logs`, `http_idempotency`, `message_idempotency`.
- Estoque: `dispositivos`, `reservas`, `perfil_dispositivo`,
  `outbox_messages`, `audit_logs`, `message_idempotency`.
- Enums e índices estão nas migrations; `synchronize=false`.

## Como adicionar uma feature

1. Contrato/evento em `packages/contracts`.
2. Entidade/migration no serviço dono.
3. Regra de negócio no service (e repositório quando há SQL/lock).
4. Se gera evento: `OutboxService.enqueue` na transação.
5. Se reage a evento: consumer + `IdempotencyService` + `withCorrelation`.
6. Se muda schema: migration idempotente e `down`.
7. Teste unitário + integração (Testcontainers) + Pact (se evento).
8. Swagger (`@Api*`) e documentação.
9. `pnpm lint && pnpm build && pnpm test && pnpm test:integration`.

## Testes e observabilidade

- Unitários: `apps/*/src/**/*.spec.ts`.
- Integração: `apps/*/test/*.integ.spec.ts` (Testcontainers).
- Pact: `apps/*/test/*.pact.spec.ts`, artefato em
  `apps/ms-ordem-servico/pacts/`.
- E2E/carga: `k6/scenarios/*`.
- Dashboard: Grafana (`docker/grafana`).
- Regras/alertas: `docker/prometheus`, `docker/alertmanager`.
- Logs/traces: Loki/Tempo via OTel Collector.
