# Especificação 8.1 – Dockerfile e Docker‑Compose

| Tarefa | Descrição                                      | Status     |
| ------ | ---------------------------------------------- | ---------- |
| 8.1.1  | Dockerfile multi‑estágio (build + produção)    | ❌ Pendente |
| 8.1.2  | `.dockerignore`                                | ✅          |
| 8.1.3  | `docker-compose.yml` de desenvolvimento        | ✅          |
| 8.1.4  | Configuração do Prometheus                     | ✅          |
| 8.1.5  | Provisionar datasource e dashboards no Grafana | ✅          |
| 8.1.6  | Variáveis de ambiente para Docker              | ✅          |
| 8.1.7  | Script de atalho `dev:docker`                  | ✅          |

---

# Especificação 8.2 – Pipeline CI/CD

| Tarefa | Descrição                          | Status     |
| ------ | ---------------------------------- | ---------- |
| 8.2.1  | Workflow GitHub Actions            | ❌ Pendente |
| 8.2.2  | Job de lint e testes unitários     | ❌ Pendente |
| 8.2.3  | Job de testes de integração        | ❌ Pendente |
| 8.2.4  | Build e push da imagem Docker      | ❌ Pendente |
| 8.2.5  | Cache de dependências e layers     | ❌ Pendente |
| 8.2.6  | Deploy em staging com OIDC         | ❌ Pendente |
| 8.2.7  | Documentação do pipeline no README | ❌ Pendente |

---

# Especificação 8.3 – Deploy na AWS (ECS/EC2)

| Tarefa | Descrição                                           | Status     |
| ------ | --------------------------------------------------- | ---------- |
| 8.3.1  | Template de task definition com health‑check nativo | ❌ Pendente |
| 8.3.2  | ALB e target group                                  | ❌ Pendente |
| 8.3.3  | AWS Secrets Manager para variáveis                  | ❌ Pendente |
| 8.3.4  | Auto‑scaling policy                                 | ❌ Pendente |
| 8.3.5  | Documentação do procedimento de deploy              | ❌ Pendente |

📌 **Grupo 8 possui apenas a containerização de desenvolvimento concluída; a imagem de produção e todo o CI/CD + deploy AWS estão pendentes.**
