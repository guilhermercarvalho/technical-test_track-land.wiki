# Especificação 4.1 – Casos de Uso: Alocar e Marcar Pendente

| Tarefa | Descrição                                         | Status    |
| ------ | ------------------------------------------------- | --------- |
| 4.1.0  | Documentar máquina de estados                     | ✅         |
| 4.1.1  | DTOs de entrada para os use‑cases                 | ✅         |
| 4.1.2  | `AlocarOrdemServicoUseCase`                       | ✅         |
| 4.1.3  | `MarcarPendenteEstoqueUseCase`                    | ✅         |
| 4.1.4  | Integrar use‑cases nos handlers do Grupo 3        | ✅         |
| 4.1.5  | Re‑verificação de estoque (CronJob a cada 10 min) | ⚠️ Parcial |
| 4.1.6  | Testes de integração do fluxo completo            | ✅         |

📌 **Observação sobre 4.1.5:** O CronJob (`EstoqueReverificacaoJob`) está implementado, mas utiliza `@Cron('*/10 * * * *')`, executando a cada **1 minuto** em vez dos 10 minutos planejados. Isso pode ser intencional para testes, porém deve ser ajustado antes da produção.

---

# Especificação 4.2 – Decisão do Cliente e Cancelamento

| Tarefa | Descrição                                     | Status     |
| ------ | --------------------------------------------- | ---------- |
| 4.2.1  | DTO `ResponderPendenciaDto`                   | ✅          |
| 4.2.2  | `ResponderPendenciaEstoqueUseCase`            | ✅          |
| 4.2.3  | Endpoint `PATCH /ordens-servico/:id/decisao`  | ✅          |
| 4.2.4  | Tratamento do cancelamento no lado do Estoque | ✅          |
| 4.2.5  | Porta `IClienteNotifier` (mock)               | ❌ Pendente |
| 4.2.6  | Teste de integração do ciclo completo         | ✅          |
| 4.2.7  | Documentação OpenAPI do endpoint de decisão   | ✅          |

📌 **O que falta:** A interface `IClienteNotifier` não foi implementada; o sistema atualmente não emite nenhuma notificação ao cliente após a pendência de estoque.
