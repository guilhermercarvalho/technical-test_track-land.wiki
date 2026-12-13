# Índice da documentação

Mapa de leitura da wiki e dos documentos do repositório.

## Por perfil

| Perfil | Página |
| --- | --- |
| **Avaliador / recrutador** | [Guia do Avaliador](Guia-do-Avaliador) — requisito → evidência → comando |
| **Entender o projeto** | [Visão Geral](Visao-Geral), [Fluxo Completo](Fluxo-Completo), [Arquitetura](Arquitetura) |
| **Consumir a API** | [API](API) e Swagger `/docs` |
| **Rodar em dev** | [Desenvolvimento](Desenvolvimento) |
| **Rodar em produção** | [Produção](Producao) |
| **Monitorar** | [Monitoramento](Monitoramento) |
| **Testar** | [Testes](Testes) |
| **Operar / incidentes** | [Operação](Operacao) |
| **Contribuir** | [Contribuindo](Contribuindo) |
| **Segurança** | [Segurança](Seguranca) |
| **Decisões** | [Decisões](Decisoes) |
| **Histórico de problemas** | [Diagnóstico](Diagnostico) |
| **Navegar no código** | [Mapa do Código](Mapa-do-Codigo) |

## Documentos do repositório

```
README.md                  visão geral
CONTRIBUTING.md            fluxo de contribuição
CHANGELOG.md               versão atual

docs/
  ARQUITETURA.md           componentes, fronteiras, sequências
  API.md                   endpoints, exemplos e erros
  EVENTOS.md               topologia, outbox, idempotência, DLQ
  DESENVOLVIMENTO.md       dev local, migrations, debug
  PRODUCAO.md              deploy single-host, secrets, backup
  MONITORAMENTO.md         métricas, logs, traces, SLO e alertas
  TESTES.md                unit, Testcontainers, Pact, E2E, k6
  CI-CD.md                 workflows, GHCR, release
  OPERACAO.md              runbook e troubleshooting
  SEGURANCA.md             controles e checklist
  DECISOES.md              ADRs
  DIAGNOSTICO.md           histórico do refactor
```

## Documentação viva

- OpenAPI/Swagger em `/docs` e `/docs-json` em cada serviço.
- Diagramas em Mermaid onde faz sentido.
- Comandos e URLs validados no CI (lint, build, testes, compose, alertas).
- Código: https://github.com/guilhermercarvalho/technical-test_track-land
