# Especificação 2.1 – Entidades e Objetos de Valor do Domínio

**Objetivo:** Modelar a raiz de agregado `OrdemServico` com eventos de domínio.

| Tarefa | Descrição                                                 | Status |
| ------ | --------------------------------------------------------- | ------ |
| 2.1.1  | Refinar enum `StatusOS`                                   | ✅      |
| 2.1.2  | Criar value object `PerfilMonitoramentoId`                | ✅      |
| 2.1.3  | Criar value objects `ClienteId` e `VeiculoId`             | ✅      |
| 2.1.4  | Hierarquia de exceções de domínio                         | ✅      |
| 2.1.5  | Classe base de evento de domínio (`DomainEvent`)          | ✅      |
| 2.1.6  | Evento `OrdemServicoCriada`                               | ✅      |
| 2.1.7  | Evento `OrdemServicoCancelada`                            | ✅      |
| 2.1.8  | Entidade `OrdemServico` com métodos e `clearDomainEvents` | ✅      |
| 2.1.9  | Testes unitários para entidade e value objects            | ✅      |
| 2.1.10 | Ajuste do repositório para chamar `clearDomainEvents`     | ✅      |

---

# Especificação 2.2 – Caso de Uso: Criar Ordem de Serviço

**Objetivo:** Implementar o fluxo de criação da OS com validação de existência e persistência via Outbox.

| Tarefa | Descrição                                                | Status |
| ------ | -------------------------------------------------------- | ------ |
| 2.2.1  | DTO `CriarOrdemServicoDto`                               | ✅      |
| 2.2.2  | Portas (interfaces) para serviços externos               | ✅      |
| 2.2.3  | `CriarOrdemServicoUseCase` com verificação de existência | ✅      |
| 2.2.4  | Implementações stub dos serviços de domínio              | ✅      |
| 2.2.5  | `IOutboxRepository` concreto                             | ✅      |
| 2.2.6  | Teste de integração do use‑case (banco real)             | ✅      |
| 2.2.7  | Teste de validação de existência (recursos inexistentes) | ✅      |
| 2.2.8  | Registrar providers no módulo                            | ✅      |

📌 **O que falta:** Nada; o Grupo 2 está 100% concluído.
