# Por que este projeto existe?

Este repositório não é um sistema fictício. Ele foi construído como uma **simulação realista de entrevista técnica** para a vaga de **Desenvolvedor FullStack Pleno** da Track Land.

> ⏩ Quer pular para a [Avaliação do Candidato](Avaliacao-do-Candidato)?

A base de tudo foi o domínio de negócio da própria empresa: monitoramento veicular e telemetria. A partir de uma análise aprofundada do site e dos cases públicos (ex.: sistema de controle de efluentes em Bonito/MS), modelei um cenário onde um **microsserviço de Ordens de Serviço** coordena a ativação de planos de monitoramento, comunicando‑se de forma assíncrona com um serviço de estoque de ativos (rastreadores, sensores).

## Construção colaborativa com IA

Para acelerar a estruturação inicial, utilizei o *DeepSeek* nos modos **Expert** e **DeepThink**, combinado com buscas na internet. Essa abordagem me permitiu gerar uma arquitetura inicial robusta e depois iterar manualmente sobre ela, ajustando ao contexto da Track Land.

Dos três projetos propostos pela IA, foquei em apenas um — o `ms-ordem-servico` — e o desenvolvi o mais próximo possível de uma aplicação real, incluindo:

- Domínio rico com máquina de estados.
- Comunicação assíncrona via RabbitMQ.
- Observabilidade com OpenTelemetry, Jaeger, Prometheus e Grafana.
- Testes de carga com k6 para explorar limites.

## Mentalidade de resolução de problemas

Desde o início, o objetivo não era apenas “escrever código”, mas sim **demonstrar como eu resolvo problemas complexos**:

1. **Entendi o negócio** antes de qualquer linha de código.
2. **Modelei o domínio** com a equipe (simulada pelo entrevistador).
3. **Planejei de forma spec‑driven**, detalhando cada especificação e antecipando riscos.
4. **Implementei com foco em resiliência**, aplicando padrões como Outbox, DLQ e idempotência.
5. **Testei sob carga** para expor gargalos reais, não apenas cenários felizes.

## O que foi executado e o que falta

Todo o trabalho foi realizado entre **07-05-2026** e **11-05-2026** (4 dias).

**Entregue:**
- Infraestrutura local completa (Docker Compose).
- Microsserviço funcional com criação de OS, autenticação, autorização e métricas.
- Testes unitários, integração e e2e passando.
- Testes de carga que comprovam que a API REST suporta alta concorrência.

**Problemas identificados:**
- Os cenários de carga `fluxo_alocacao` e `fluxo_pendencia` mostraram que o fluxo assíncrono (criação → alocação) não se completa. Isso foi investigado e documentado em issues (conexões efêmeras com RabbitMQ, ciclo de reinicialização). **A resolução desses problemas está no topo da minha lista de prioridades.**

**Próximos passos (resumo):**
- Corrigir os fluxos assíncronos e revalidar com k6.
- Containerizar com imagem otimizada para produção.
- Planejar deploy em nuvem (AWS, GCP, Azure).
- Implementar front‑end Vue + Vuetify.
- Expandir monitoramento e testes de falhas controladas.

## Por que isso é relevante para a Track Land?

Este projeto não é apenas um exercício técnico. Ele prova que eu consigo:

- **Mergulhar no domínio da empresa** e propor soluções alinhadas ao negócio.
- **Arquitetar sistemas distribuídos** com as tecnologias exigidas na vaga (NestJS, RabbitMQ, PostgreSQL, Redis, AWS).
- **Lidar com incertezas e bugs reais**, documentando o processo e sugerindo correções embasadas.
- **Comunicar decisões técnicas** de forma clara, tanto para desenvolvedores quanto para stakeholders.

A página de avaliação crítica detalha os pontos fortes e as áreas de melhoria, sempre com honestidade e base em evidências.

**⏮️ Anterior:** [Home](Home) | **Próximo ⏭️:** [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias)
