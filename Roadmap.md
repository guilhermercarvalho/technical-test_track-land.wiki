## Roadmap (Spec‑Driven)

As tarefas abaixo estão organizadas como especificações atômicas, seguindo o mesmo formato usado no desenvolvimento inicial.

### Spec 10.1 – Estabilizar o fluxo assíncrono (CRIADA → ALOCADA/PENDENTE)

| ID     | Tarefa                                                 | Critério de aceitação                                    |
| ------ | ------------------------------------------------------ | -------------------------------------------------------- |
| 10.1.1 | Diagnosticar falha no OutboxPublisherService           | Logs mostram que mensagens são lidas e publicadas        |
| 10.1.2 | Verificar se o mock do estoque está consumindo         | Logs do `EstoqueMockService` aparecem no terminal        |
| 10.1.3 | Garantir que `EstoqueEventConsumer` processa respostas | OS transita para ALOCADA/PENDENTE após evento            |
| 10.1.4 | Reexecutar cenários k6 e validar métricas              | `fluxo_alocacao` e `fluxo_pendencia` passam com 0 falhas |

### Spec 10.2 – Containerização otimizada para produção

| ID     | Tarefa                                               | Critério de aceitação                                       |
| ------ | ---------------------------------------------------- | ----------------------------------------------------------- |
| 10.2.1 | Criar Dockerfile multi‑estágio (build + produção)    | Imagem <180MB, sem `curl`, com healthcheck nativo (Node.js) |
| 10.2.2 | Adicionar ao `docker-compose.yml` um serviço do mock | Mock do estoque sobe junto com a aplicação                  |
| 10.2.3 | Configurar CI/CD (GitHub Actions) para build e push  | Pipeline publica imagem no GHCR automaticamente             |

### Spec 10.3 – Deploy na AWS (ECS Fargate)

| ID     | Tarefa                                                          | Critério de aceitação                 |
| ------ | --------------------------------------------------------------- | ------------------------------------- |
| 10.3.1 | Criar `task-definition.json` com secrets do AWS Secrets Manager | Task executa sem erros                |
| 10.3.2 | Configurar ALB, target group e health‑check                     | Aplicação responde via ALB            |
| 10.3.3 | Teste de carga na nuvem e observação de limites                 | Identificados gargalos de CPU/memória |

### Spec 10.4 – Front‑end (Vue 3 + Vuetify 3)

| ID     | Tarefa                                            | Critério de aceitação                               |
| ------ | ------------------------------------------------- | --------------------------------------------------- |
| 10.4.1 | Criar projeto Vue com login, Pinia e interceptors | Login funcional, token persistido                   |
| 10.4.2 | Tela de contratação de plano (formulário + POST)  | OS criada com sucesso, feedback visual              |
| 10.4.3 | Tela de listagem e decisão de pendências          | Cancelar/Aguardar atualiza status, sem memory leaks |
| 10.4.4 | Testes unitários (Vitest) e build de produção     | Aplicação servida por Nginx no Docker               |

### Spec 10.5 – Documentação e demonstração

| ID     | Tarefa                                              | Critério de aceitação           |
| ------ | --------------------------------------------------- | ------------------------------- |
| 10.5.1 | Escrever Wiki completa (você está aqui)             | Páginas atualizadas e revisadas |
| 10.5.2 | Gravar vídeo de 5 min mostrando o sistema sob carga | Link no README                  |
