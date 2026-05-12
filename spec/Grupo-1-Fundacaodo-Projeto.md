# Especificação 1.1 – Estrutura Base do Microsserviço

**Objetivo:** Criar o esqueleto do projeto com health‑checks, graceful shutdown e configurações.

| Tarefa | Descrição                                                  | Status |
| ------ | ---------------------------------------------------------- | ------ |
| 1.1.1  | Inicializar projeto NestJS                                 | ✅      |
| 1.1.2  | Configurar TypeScript, ESLint, Prettier                    | ✅      |
| 1.1.3  | Criar estrutura de pastas Clean Architecture               | ✅      |
| 1.1.4  | Criar `OrdemServicoModule` vazio                           | ✅      |
| 1.1.5  | Configurar variáveis de ambiente (`@nestjs/config`)        | ✅      |
| 1.1.6  | Health‑checks com `@nestjs/terminus` (RabbitMQ, Redis, DB) | ✅      |
| 1.1.7  | Graceful shutdown (`enableShutdownHooks`)                  | ✅      |
| 1.1.8  | Scripts de build e inicialização                           | ✅      |

---

# Especificação 1.2 – Módulo de Banco de Dados e Padrão Outbox

**Objetivo:** Configurar TypeORM com PostgreSQL, criar entidades e repositório transacional.

| Tarefa | Descrição                                              | Status |
| ------ | ------------------------------------------------------ | ------ |
| 1.2.1  | Instalar TypeORM e driver PostgreSQL                   | ✅      |
| 1.2.2  | Definir entidade `OrdemServico`                        | ✅      |
| 1.2.3  | Criar enum `StatusOS`                                  | ✅      |
| 1.2.4  | Criar entidade `OutboxMessage`                         | ✅      |
| 1.2.5  | Gerar migrations iniciais                              | ✅      |
| 1.2.6  | Interface `IOrdemServicoRepository`                    | ✅      |
| 1.2.7  | Repositório transacional com Outbox e `READ COMMITTED` | ✅      |
| 1.2.8  | Injeção do repositório no módulo                       | ✅      |
| 1.2.9  | Teste de integração básico (transação + Outbox)        | ✅      |

📌 **O que falta:** Nada; o Grupo 1 está 100% concluído.
