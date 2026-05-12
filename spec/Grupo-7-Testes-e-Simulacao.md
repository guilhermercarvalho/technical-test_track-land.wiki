# Especificação 7.1 – Testes de Integração com RabbitMQ Real

| Tarefa | Descrição                                                     | Status     |
| ------ | ------------------------------------------------------------- | ---------- |
| 7.1.1  | Configurar ambiente de testes com containers (Testcontainers) | ✅          |
| 7.1.2  | Criar mock do `ms‑estoque` com contratos documentados         | ✅          |
| 7.1.3  | Fluxo feliz (criação → alocação)                              | ✅          |
| 7.1.4  | Fluxo de indisponibilidade → pendência                        | ✅          |
| 7.1.5  | Resiliência com `x-death` e DLQ terminal                      | ✅          |
| 7.1.6  | Teste de idempotência                                         | ✅          |
| 7.1.7  | Consistência transacional do Outbox                           | ✅          |
| 7.1.8  | Teste de contrato com Pact (obrigatório)                      | ✅          |
| 7.1.9  | Automação no CI                                               | ❌ Pendente |

---

# Especificação 7.2 – Script de Simulação de Carga

| Tarefa | Descrição                                | Status                                    |
| ------ | ---------------------------------------- | ----------------------------------------- |
| 7.2.1  | Script k6 (ordem-servico-fluxo.js)       | ✅                                         |
| 7.2.2  | Geração de dados aleatórios válidos      | ✅                                         |
| 7.2.3  | Parâmetro de indisponibilidade           | ✅                                         |
| 7.2.4  | Simular decisão do cliente               | ✅                                         |
| 7.2.5  | Script de análise de resultados          | ✅                                         |
| 7.2.6  | Instruções no README                     | ✅                                         |
| 7.2.7  | Teste de carga com k6 (100+ requisições) | ⚠️ Parcial (problemas no fluxo assíncrono) |

📌 **O que falta:** A automação na CI (7.1.9) está planejada; o teste de carga expõe bug que precisa ser corrigido.
