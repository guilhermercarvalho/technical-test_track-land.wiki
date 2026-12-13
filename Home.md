# Track Land — Wiki

Wiki oficial do teste técnico **Track Land**: microsserviços NestJS para
ordens de serviço e estoque, com RabbitMQ, PostgreSQL, Redis, Docker,
Prometheus/Grafana, k6, OpenAPI, CI/CD e Testcontainers.

> **Repositório de código:**
> https://github.com/guilhermercarvalho/technical-test_track-land

## Comece por aqui

| Página | Conteúdo |
| --- | --- |
| [Guia do Avaliador](Guia-do-Avaliador) | Cada requisito com comando, evidência e arquivo |
| [Fluxo Completo](Fluxo-Completo) | Explicação íntegra do ciclo de vida da OS |
| [Mapa do Código](Mapa-do-Codigo) | Navegação por arquivos, request, evento e banco |
| [Arquitetura](Arquitetura) | Componentes, fronteiras, sequências e dados |
| [Eventos](Eventos) | Topologia, envelope, idempotência, DLQ, reconciliação |
| [API](API) | Endpoints, exemplos e códigos de erro |
| [Desenvolvimento](Desenvolvimento) | Rodar em dev, migrations, debug |
| [Produção](Producao) | Rodar em produção single-host, secrets, backup |
| [Monitoramento](Monitoramento) | Prometheus, Grafana, alertas, métricas |
| [Testes](Testes) | Unitários, Testcontainers, E2E e k6 |
| [CI/CD](CI-CD) | Workflows, GHCR, release e deploy |
| [Operação](Operacao) | Runbook, troubleshooting, DLQ, banco |
| [Segurança](Seguranca) | Controles e checklist de produção |
| [Decisões](Decisoes) | ADRs e trade-offs |
| [Diagnóstico](Diagnostico) | Problemas encontrados e correções |
| [Contribuindo](Contribuindo) | Fluxo de contribuição |
| [Visão Geral](Visao-Geral) | README completo, requisitos e comandos |
| [Changelog](Changelog) | Versão 0.2.1 |
| [Índice](Indice) | Índice da documentação por perfil |

## Fluxo em uma frase

`POST /v1/ordens` → `ordem.criada` → reserva atômica no estoque →
`estoque.reservado`/`estoque.indisponivel` → OS `ALOCADA`/`PENDENTE`;
cancelamento libera reservas; reservas expiradas devolvem a OS para `PENDENTE`.

## Serviços

| Serviço | Porta | Banco | Responsabilidade |
| --- | --- | --- | --- |
| `ms-ordem-servico` | 3000 | `ms_ordem_servico_db` | Auth, OS, máquina de estados, outbox, reconciliação |
| `ms-estoque` | 3001 | `ms_estoque_db` | Dispositivos, perfis, reservas, expiração |
| Prometheus | 9090 | — | Scrape, SLOs e alertas |
| Alertmanager | 9093 | — | Notificações de alertas |
| Grafana | 3002 | — | Dashboards em tempo real |
| Loki | 3100 | — | Agregação de logs |
| Tempo | 3200 | — | Backend de traces OTel |
| OTel Collector | 4318 | — | Recebe traces dos serviços |
| RabbitMQ | 15672 | — | Management UI |

## Qualidade e operação

- **CI:** lint, build, unitários, integração com Testcontainers, Pact e build Docker.
- **E2E:** stack completa + k6 (manual/agendado).
- **Performance:** gate noturno de p95/erro/checks.
- **CD:** imagens no GHCR e release em tags `v*`.
- **SLO:** latência p95, taxa de erro e disponibilidade com alertas.
- **Outbox:** eventos atômicos ao commit, retry/backoff e DLQ.
- **RBAC/refresh/auditoria:** escopo por cliente, rotação de tokens e trilha.
- **Segurança:** JWT, RBAC, rate limit, auditoria, secrets e headers.

## Páginas antigas

As páginas `Avaliacao-do-Candidato`, `Motivacao-da-Proposta`,
`Perguntas-para-Entrevista`, `Roadmap`, `Arquitetura-e-Tecnologias` e os
arquivos em `spec/` pertencem a versões anteriores do projeto e permanecem como
histórico. O conteúdo atual é o das páginas acima.
