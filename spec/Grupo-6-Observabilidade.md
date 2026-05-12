# Especificação 6.1 – Instrumentação de Traces e Contexto no RabbitMQ

| Tarefa | Descrição                                            | Status |
| ------ | ---------------------------------------------------- | ------ |
| 6.1.1  | Instalar pacotes OTel (traces)                       | ✅      |
| 6.1.2  | Inicializar SDK com fallback manual                  | ✅      |
| 6.1.3  | Executar `startTracing` no `main.ts` antes do NestJS | ✅      |
| 6.1.4  | Criar `TracingService` para spans manuais            | ✅      |
| 6.1.5  | Span `PRODUCER` no publicador RabbitMQ               | ✅      |
| 6.1.6  | Span `CONSUMER` no consumidor RabbitMQ               | ✅      |
| 6.1.7  | Atributos de negócio nos spans                       | ✅      |
| 6.1.8  | Tratar idempotência nos spans                        | ✅      |
| 6.1.9  | Teste de tracing ponta a ponta                       | ✅      |

---

# Especificação 6.2 – Logs Estruturados com Correlation IDs

| Tarefa | Descrição                                                 | Status |
| ------ | --------------------------------------------------------- | ------ |
| 6.2.1  | Instalar pacotes de logging (Pino, instrumentação)        | ✅      |
| 6.2.2  | Configurar Pino com `@opentelemetry/instrumentation-pino` | ✅      |
| 6.2.3  | Substituir logger padrão no `main.ts`                     | ✅      |
| 6.2.4  | Injetar logger em todas as camadas                        | ✅      |
| 6.2.5  | Teste automatizado de correlação em callbacks             | ✅      |
| 6.2.6  | Teste de correlação log‑trace                             | ✅      |

---

# Especificação 6.3 – Métricas de Negócio e Alertas (Prometheus)

| Tarefa | Descrição                                                        | Status                        |
| ------ | ---------------------------------------------------------------- | ----------------------------- |
| 6.3.1  | Configurar exportador Prometheus (`@willsoto/nestjs-prometheus`) | ✅                             |
| 6.3.2  | Criar `MetricService` com `prom-client`                          | ✅                             |
| 6.3.3  | Contadores de negócio com labels                                 | ✅                             |
| 6.3.4  | Gauge `ordem_servico_pendente_estoque_ativa`                     | ✅                             |
| 6.3.5  | Histograma `ordem_servico_tempo_ate_alocacao_seconds`            | ✅                             |
| 6.3.6  | Painel Grafana provisionado                                      | ⚠️ Pendente de provisionamento |
| 6.3.7  | Alerta para OS pendente > 30 min                                 | ⚠️ Pendente de provisionamento |
| 6.3.8  | Testes de métricas (e2e)                                         | ✅                             |

📌 **Grupo 6:** Os dashboards e alertas planejados ainda não foram versionados no repositório; seu provisionamento automático está pendente.
