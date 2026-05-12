# Especificação 3.1 – Infraestrutura de Mensageria com `@golevelup/nestjs-rabbitmq`

| Tarefa | Descrição                                                           | Status |
| ------ | ------------------------------------------------------------------- | ------ |
| 3.1.1  | Instalar e configurar `@golevelup/nestjs-rabbitmq` (versão travada) | ✅      |
| 3.1.2  | Criação automática de filas (fallback manual implementado)          | ✅      |
| 3.1.3  | Declaração idempotente de exchanges e filas                         | ✅      |
| 3.1.4  | Publisher com confirmação (publisher confirms)                      | ✅      |
| 3.1.5  | Consumidores com `ack`/`nack` manual                                | ✅      |
| 3.1.6  | Graceful shutdown para mensageria                                   | ✅      |
| 3.1.7  | Teste de integração de topologia e mensageria                       | ✅      |

---

# Especificação 3.2 – Publicador de Eventos Resiliente (Outbox)

| Tarefa | Descrição                                            | Status |
| ------ | ---------------------------------------------------- | ------ |
| 3.2.1  | Interface `IOutboxRepository` com consulta segura    | ✅      |
| 3.2.2  | Consulta com `SKIP LOCKED` via `QueryBuilder`        | ✅      |
| 3.2.3  | `OutboxPublisherService` com loop de processamento   | ✅      |
| 3.2.4  | Tratamento de duplicação (at‑least‑once) documentado | ✅      |
| 3.2.5  | Cron para o worker (cada 10s)                        | ✅      |
| 3.2.6  | Teste de concorrência do Outbox                      | ✅      |
| 3.2.7  | Integração com o caso de uso Criar OS                | ✅      |

---

# Especificação 3.3 – Consumo e Tratamento de Eventos do Estoque

| Tarefa | Descrição                                                           | Status    |
| ------ | ------------------------------------------------------------------- | --------- |
| 3.3.1  | Contratos de mensagens (event schemas)                              | ✅         |
| 3.3.2  | Interface `IEventHandler<T>`                                        | ✅         |
| 3.3.3  | `EstoqueReservadoHandler`                                           | ✅         |
| 3.3.4  | `EstoqueIndisponivelHandler`                                        | ✅         |
| 3.3.5  | `IdempotencyService`                                                | ✅         |
| 3.3.6  | Integrar idempotência nos handlers                                  | ✅         |
| 3.3.7  | Registrar consumidores com `@RabbitSubscribe`                       | ✅         |
| 3.3.8  | Lógica de retry usando `x-death` (filtrado por fila) e DLQ terminal | ⚠️ Parcial |
| 3.3.9  | Dashboard de monitoramento das filas DLQ                            | ✅         |
| 3.3.10 | Documentação de reprocessamento da DLQ                              | ✅         |
| 3.3.11 | Teste de integração ponta a ponta                                   | ✅         |

📌 **O que falta:** A tarefa 3.3.8 está codificada, porém os testes de carga indicam que a contagem de retry e o roteamento para DLQ podem não estar operando como esperado. É parte do bug do fluxo assíncrono (Spec 10.1).
