## Arquitetura do `ms-ordem-servico`

### Estrutura de camadas (Clean Architecture)

- `domain/` – Entidade `OrdemServico`, value objects, eventos de domínio, interfaces de repositório.
- `application/` – Casos de uso (criar, alocar, marcar pendente, responder decisão), DTOs e portas para serviços externos.
- `infrastructure/` – Implementações concretas: TypeORM (PostgreSQL), RabbitMQ (`@golevelup/nestjs-rabbitmq`), controllers REST, filtro de exceções.

### Fluxo principal (criação de OS)

1. Cliente faz `POST /ordens-servico` (autenticado).
2. `CriarOrdemServicoUseCase` valida existência de cliente/veículo/perfil (via stubs).
3. Persiste a OS e uma linha na tabela `outbox_message` na mesma transação.
4. `OutboxPublisherService` (rodando a cada 10s) lê registros pendentes usando `SELECT ... SKIP LOCKED` e publica na exchange `ordem-servico.exchange`.
5. Mock do serviço de estoque (ou o real) consome o evento `OrdemServicoCriada` e responde com `EstoqueReservado` ou `EstoqueIndisponivel`.
6. O consumidor `EstoqueEventConsumer` processa a resposta, atualizando o status da OS (ALOCADA ou PENDENTE_ESTOQUE).

### Máquina de estados da Ordem de Serviço

```
CRIADA ──alocar()──► ALOCADA
  │
  └─marcarPendenteEstoque()─► PENDENTE_ESTOQUE ──alocar()──► ALOCADA
                                   │
                                   └─cancelar()─► CANCELADA (terminal)
```

### Observabilidade

- **Tracing**: OpenTelemetry configurado manualmente para HTTP, TypeORM e mensageria (spans `PRODUCER`/`CONSUMER`). Contexto trafega via header `traceparent`.
- **Logs**: Pino com `trace_id` e `span_id` injetados automaticamente via `AsyncLocalStorage`.
- **Métricas**: Contadores por perfil/status, gauge de pendentes ativas, histograma de tempo de alocação. Exportadas via `/metrics` (Prometheus).
- **Alertas**: Configurados no Grafana – mais de 5 mensagens na DLQ ou OS pendente >30 min.

### Segurança

- JWT (passport, `AuthGuard`), `clienteId` extraído do token (ignora corpo).
- Rate limiting global com Redis, Helmet, CORS restritivo.
- Endpoints documentados no Swagger (`/api`).

### Especificações

- [Grupo 1 - Fundação do Projeto](spec/Grupo-1-Fundacaodo-Projeto)
- [Grupo 2 - Domínio e Casos de Uso](spec/Grupo-2-Dominio-e-Casos-de-Uso-Core)
- [Grupo 3 - Mensageria com RabbitMQ](spec/Grupo-3-Mensageria-com-RabbitMQ)
- [Grupo 4 - Ciclo de Vida Completo da O.S.](spec/Grupo-4-Ciclo-de-Vida-Completo-da-OS)
- [Grupo 5 - API e Contratos](spec/Grupo-5-API-e-Contratos)
- [Grupo 6 - Observabilidade](spec/Grupo-6-Observabilidade)
- [Grupo 7 - Testes e Simulacao](spec/Grupo-7-Testes-e-Simulacao)
- [Grupo 8 - Infraestrutura e Deploy](spec/Grupo-8-Infraestrutura-e-Deploy)
- [Grupo 9 - Aplicacao Frontend](spec/Grupo-9-Aplicacao-Frontend)


**⏮️ Anterior:** [Motivação da Proposta](Motivacao-da-Proposta) | **Próximo ⏭️:** [Perguntas para Entrevista](Perguntas-para-Entrevista)
