# Especificação 5.1 – Controladores REST

| Tarefa | Descrição                                            | Status |
| ------ | ---------------------------------------------------- | ------ |
| 5.1.1  | Criar `OrdemServicoController`                       | ✅      |
| 5.1.2  | `POST /ordens-servico` (clienteId extraído do token) | ✅      |
| 5.1.3  | `PATCH /ordens-servico/:id/decisao`                  | ✅      |
| 5.1.4  | `ValidationPipe` global                              | ✅      |
| 5.1.5  | `DomainExceptionFilter`                              | ✅      |
| 5.1.6  | Documentação Swagger (códigos de erro)               | ✅      |
| 5.1.7  | Testes e2e – cenário de criação                      | ✅      |
| 5.1.8  | Testes e2e – cenário de decisão e erro               | ✅      |
| 5.1.9  | Testes e2e – validação de entrada                    | ✅      |

---

# Especificação 5.2 – Segurança da API

| Tarefa | Descrição                                     | Status |
| ------ | --------------------------------------------- | ------ |
| 5.2.1  | Configurar `Helmet`                           | ✅      |
| 5.2.2  | Configurar CORS restritivo                    | ✅      |
| 5.2.3  | Rate limiting com Redis (`@nestjs/throttler`) | ✅      |
| 5.2.4  | Autenticação JWT (`AuthGuard`)                | ✅      |
| 5.2.5  | Criar endpoint de login (`POST /auth/login`)  | ✅      |
| 5.2.6  | Extrair `clienteId` do token, ignorar corpo   | ✅      |
| 5.2.7  | Testes e2e de segurança (401, 403, 429)       | ✅      |

📌 **Grupo 5 está 100% concluído.**
