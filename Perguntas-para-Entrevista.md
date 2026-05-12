## 5 Perguntas para uma entrevista simulada sobre o projeto

1. **Diagnóstico de falha assíncrona:**
   *“Seus testes de carga com k6 mostraram que as ordens de serviço nunca saem do status CRIADA. Como você investigaria essa falha? Descreva passo a passo o que faria para identificar se o problema está na publicação (outbox), no consumo ou no mock do estoque.”*

2. **Trade‑offs de arquitetura:**
   *“Por que você optou pelo padrão Outbox transacional em vez de simplesmente publicar o evento diretamente após salvar a OS? Quais são os prós e contras dessa escolha para o cenário da Track Land?”*

3. **Observabilidade em produção:**
   *“Se um cliente reclamar que sua OS está travada em PENDENTE_ESTOQUE há horas, como você usaria as ferramentas que configurou (Jaeger, Grafana, logs) para rastrear o problema sem acesso direto ao banco de dados?”*

4. **Lidando com o front‑end ausente:**
   *“A vaga requisita Vue e Vuetify. Se você tivesse duas semanas para entregar uma interface para o cliente contratar um plano e cancelar uma OS pendente, como estruturaria o projeto Vue, a comunicação com a API e o tratamento de estados assíncronos?”*

5. **Estratégia de deploy e escalabilidade:**
   *“Seus testes de carga simulam alta demanda. Como você escalaria o microsserviço na AWS (ECS) para manter a latência baixa e ao mesmo tempo garantir a consistência do Outbox com múltiplas instâncias?”*

**⏮️ Anterior:** [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias)
