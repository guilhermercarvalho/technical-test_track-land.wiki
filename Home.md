# Bem‑vindo ao projeto de demonstração para a vaga FullStack Pleno (Track Land)

**Repositório:** [technical-test_track-land](https://github.com/guilhermercarvalho/technical-test_track-land)

> ⏩ **Quer ver logo o resultado da avaliação?**
> Vá direto para [Avaliação do Candidato](Avaliacao-do-Candidato).

## 🔭 Motivação
Simular uma entrevista técnica real utilizando o domínio de negócio da Track Land – monitoramento veicular e telemetria. A partir de uma conversa aprofundada, modelei e implementei um microsserviço de **Ordens de Serviço** que se comunica assíncronamente com um serviço de estoque de ativos, aplicando princípios **SOLID**, **Clean Architecture** e **Domain‑Driven Design**.

## 🎯 Objetivos
- Demonstrar habilidades práticas com TypeScript, NestJS, RabbitMQ, PostgreSQL, Redis, OpenTelemetry e AWS.
- Construir um serviço resiliente capaz de lidar com alta concorrência (alvo de testes de carga com k6).
- Documentar todo o processo de forma spec‑driven, com avaliação crítica e correções.
- Servir como portfólio para a vaga FullStack, mostrando além do código, a forma de pensar e resolver problemas.

## 📦 O que foi desenvolvido
- **Microsserviço `ms-ordem-servico`** completo em NestJS (TypeScript) com:
  - Domínio rico (value objects, eventos, idempotência).
  - API REST segura (JWT, rate‑limit, Helmet, CORS).
  - Mensageria resiliente com RabbitMQ: padrão Outbox transacional, DLQ, retry com `x-death`.
  - Observabilidade: tracing (OpenTelemetry + Jaeger), logs estruturados (Pino) e métricas Prometheus.
  - Testes unitários, de integração, e2e e de contrato (Pact).
- **Infraestrutura local** com Docker Compose (PostgreSQL, RabbitMQ, Redis, Jaeger, Prometheus, Grafana).
- **Testes de carga** com k6 que expuseram gargalos reais.

## 🟢 Status atual (maio/2026)
- ✅ Arquitetura Clean Architecture implementada.
- ✅ Módulos core funcionando (criação de OS, decisão de pendência).
- ✅ Segurança e observabilidade operacionais.
- ⚠️ **Fluxo assíncrono não finaliza** – as OS criadas não mudam de estado nos testes de carga k6. A investigação está em andamento (issue documentada).
- ❌ **Front‑end Vue 3 + Vuetify 3** ainda não implementado (planejamento completo existe no Grupo 9).

> As páginas da Wiki detalham cada um dos **9 grupos de especificações** que guiaram a implementação, permitindo que qualquer pessoa entenda o que foi feito, o que está pendente e as decisões tomadas.

**Próximo ⏭️:** [Motivação da Proposta](Motivacao-da-Proposta)
