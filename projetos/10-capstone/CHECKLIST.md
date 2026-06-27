# Checklist de conclusão — 10 Capstone

## Funciona (cobertura dos domínios)
- [ ] D1 — API roda conteinerizada (Container Apps/AKS/App Service)
- [ ] D2 — retrieval com vector search (Cosmos/PostgreSQL) + cache no Redis
- [ ] D3 — ingestão assíncrona via Service Bus/Event Grid + Functions
- [ ] D4 — secrets no Key Vault, config no App Configuration, keyless
- [ ] D4 — distributed tracing com OpenTelemetry + queries KQL
- [ ] Fluxo end-to-end roda (pergunta → retrieval → resposta) e foi medido

## Portfólio (GitHub)
- [ ] README com o problema, diagrama de arquitetura e fluxo de dados
- [ ] Decisões de custo, segurança e resiliência documentadas
- [ ] Uma linha de impacto mensurável (ex.: latência p95, custo/1k requests, hit rate)
- [ ] "A história de uma request" descrita do HTTP ao trace

## Sei explicar (autoavaliação — pré-exame)
- [ ] Como os quatro domínios se conectam no seu design?
- [ ] Quais os trade-offs de custo/latência/resiliência?
- [ ] Se um componente cair, como o sistema reage e como você descobre?

## Encerramento
- [ ] Teardown concluído (resource group único excluído por inteiro)
- [ ] Logística do exame confirmada (duração, custo, idioma) e exame agendado
