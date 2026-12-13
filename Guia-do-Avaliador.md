# Guia do Avaliador

Este documento mapeia cada requisito para **onde olhar**, **como executar** e
**qual evidência esperar**. O objetivo é permitir uma avaliação rápida.

## Resumo executivo

Monorepo Turborepo + pnpm com dois microsserviços NestJS que se comunicam por
eventos no RabbitMQ. Cada serviço tem banco próprio. Há uma biblioteca
compartilhada (`@trackland/shared`) para configuração, mensageria, outbox,
idempotência, JWT/RBAC, auditoria, health, métricas, correlação e rate limit.

Pontos fortes:

- fluxo assíncrono completo com **outbox transacional**;
- idempotência (mensagens e HTTP), DLQ, reconciliação e expiração;
- reserva concorrente correta (`FOR UPDATE SKIP LOCKED LIMIT 1` + advisory lock);
- RBAC por cliente, refresh token com rotação/reuse detection e auditoria;
- API `/v1` com paginação/filtros e `Idempotency-Key`;
- testes unitários, **Testcontainers**, **Pact**, E2E e gate de performance;
- OpenTelemetry (Tempo), Loki/Promtail, Prometheus/Grafana/Alertmanager e SLO;
- CI (lint/build/unit/integração/Pact/Docker), E2E, performance e CD/GHCR;
- desenvolvimento e produção documentados e executáveis.

## Matriz requisito → evidência

| Requisito | Como verificar | Evidência |
| --- | --- | --- |
| **Desenvolvimento** | `pnpm install && pnpm stack:up` | [Desenvolvimento](Desenvolvimento) |
| **Produção** | `cp .env.production.example .env.production`, editar, `pnpm prod:up` | [Produção](Producao) |
| **Monitoramento em tempo real** | Grafana + `pnpm k6:dev:load` | [Monitoramento](Monitoramento) |
| **Documentação direcionada** | [Índice](Indice) | docs/README.md |
| **Wiki / explicação íntegra** | [Fluxo Completo](Fluxo-Completo) | este wiki |
| **Testes** | `pnpm test`, `pnpm test:integration`, `pnpm test:pact`, `pnpm e2e`, `pnpm perf` | [Testes](Testes) |
| **Build** | `pnpm build` | `dist/main.js` nos dois apps |
| **CI/CD** | GitHub Actions | `ci.yml`, `e2e.yml`, `performance.yml`, `cd.yml` |
| **OpenAPI** | `http://localhost:3000/docs` e `:3001/docs` | Swagger + `/docs-json` |
| **Concorrência** | `reserva-concorrencia.integ.spec.ts` | Testcontainers |
| **Contratos** | `pnpm test:pact` | Pact consumidor/provider |
| **SLO/performance** | `pnpm perf` / workflow Performance | k6 thresholds + Prometheus |

## Roteiro de avaliação em 20 minutos

### 1. Build, testes e contratos (7 min)

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm build
pnpm test
pnpm test:integration   # Testcontainers (Docker)
pnpm test:pact          # Pact consumidor + provider
```

Esperado: tudo verde. Cobertura atual: OS ~94%, estoque ~95%, shared com suíte
própria.

### 2. Stack de desenvolvimento (5 min)

```bash
pnpm stack:up
```

URLs:

- OS: `http://localhost:3000/health/ready` · Swagger `/docs`
- Estoque: `http://localhost:3001/health/ready` · Swagger `/docs`
- Grafana: `http://localhost:3002` (`dev` / `dev-pass`)
- Prometheus: `http://localhost:9090` · Alertmanager `:9093`
- Loki `:3100` · Tempo `:3200`
- RabbitMQ: `http://localhost:15672` (`dev` / `dev-pass`)

Login e fluxo feliz (API `/v1`):

```bash
TOKEN=$(curl -s -X POST http://localhost:3000/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"dev","password":"dev-pass"}' | jq -r .accessToken)

OS=$(curl -s -X POST http://localhost:3000/v1/ordens \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: avaliador-12345' \
  -d '{"clienteId":"11111111-1111-4111-8111-111111111111","veiculoId":"22222222-2222-4222-8222-222222222222","perfilMonitoramentoId":"33333333-3333-4333-8333-333333333333"}')

ID=$(echo "$OS" | jq -r .id)
sleep 4
curl -s http://localhost:3000/v1/ordens/$ID -H "Authorization: Bearer $TOKEN" | jq
```

Esperado: `ALOCADA` com 3 dispositivos. Repita o POST com a mesma
`Idempotency-Key` e veja `Idempotent-Replayed: true` + mesmo id.

### 3. E2E (3 min)

```bash
pnpm e2e
```

Esperado: fluxo feliz, pendência, cancelamento e rate limit com 100% dos checks.

### 4. Monitoramento, logs e traces (3 min)

```bash
pnpm k6:dev:load
```

No Grafana:

- dashboard **Track Land — Visão Geral** (k6, OS, estoque, outbox, DLQ, SLO);
- Explore → **Loki** `{service="ms-ordem-servico"}`;
- Explore → **Tempo** serviço `ms-ordem-servico`/`ms-estoque`.

Headers `x-request-id`/`x-trace-id` correlacionam request, logs e trace.

### 5. Performance/SLO (2 min)

```bash
pnpm perf   # 2m de carga; falha se p95 >= 500ms, erro >= 1% ou checks < 99%
```

## O que observar no código

- `apps/ms-ordem-servico/src/ordens/ordens.service.ts` — criação/cancelamento,
  outbox, auditoria, RBAC.
- `apps/ms-ordem-servico/src/idempotency/*` — `Idempotency-Key`.
- `apps/ms-ordem-servico/src/auth/*` — refresh rotation/reuse detection, roles.
- `apps/ms-estoque/src/estoque/estoque.service.ts` — reserva, liberação,
  expiração, auditoria.
- `apps/ms-estoque/src/estoque/repositories/dispositivo.repository.ts` — lock
  `FOR UPDATE SKIP LOCKED LIMIT 1`.
- `packages/shared/src/outbox/*` — outbox publisher/claimer.
- `packages/shared/src/messaging/*` — envelope, publisher, DLQ, idempotência.
- `packages/shared/src/correlation/*` e `tracing/*` — correlação/OTel.
- `apps/*/test/*.integ.spec.ts` — Testcontainers.
- `apps/*/test/*.pact.spec.ts` — Pact.
- `.github/workflows/*` — CI, E2E, performance e CD.
- `docker/*` — Prometheus/Alertmanager, Loki/Promtail, Tempo/OTel, Grafana.

## Pontos de atenção / trade-offs

1. **Produção single-host** via Compose; para HA real, Kubernetes/ECS com
   secrets gerenciados, HPA e probes.
2. **Deploy automatizado** não incluso: o CD publica imagens no GHCR e cria a
   release; o deploy no host é manual/plugável.
3. **Auditoria não é WORM**: exporte para storage imutável em produção real.
4. **Sem MFA e sem secret manager**: use Vault/Secrets Manager e MFA na borda.
5. **Frontend fora do escopo**; a API é documentada via Swagger.
6. **Sampling/retenção** de Tempo/Loki deve ser ajustado para escala.

## Veredito sugerido

- **Contratação para microsserviços/NestJS:** sim, com boa margem. O projeto
  demonstra domínio de mensageria, concorrência, idempotência, outbox,
  observabilidade, testes, Docker, CI/CD e documentação.
- **Se a vaga exigir Kubernetes/cloud-native avançado:** complementar com Helm
  chart/manifests e gestão de segredos. A base já cobre OTel, SLO e CI/CD.
