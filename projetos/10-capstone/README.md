# 10 · Capstone — Back-end de IA end-to-end

**Domínio:** Todos (D1·D2·D3·D4) | **Semana:** 12 | **Ambiente:** local → Azure

## O que você vai construir
Um back-end de IA completo que reúne os quatro domínios: uma **serverless API
conteinerizada** que faz **retrieval com vector search**, processa de forma **assíncrona
via messaging**, guarda secrets no **Key Vault** e é totalmente **observável** com
OpenTelemetry.

Exemplo de cenário: um assistente de Q&A sobre uma base de documentos —
- usuário pergunta → **API** (container) recebe;
- a resposta cacheada? Olha o **Redis**; se não, segue;
- **vector search** (Cosmos DB ou PostgreSQL/pgvector) recupera trechos relevantes (RAG);
- ingestão de novos documentos roda **assíncrona** (Service Bus/Event Grid + Functions);
- secrets via **Key Vault**, config via **App Configuration**;
- cada request gera **traces/metrics** via OpenTelemetry, consultáveis em **KQL**.

## Por que este projeto existe
É a prova de fogo: integrar os domínios num sistema coeso é diferente de fazer cada um
isolado — e é exatamente o que distingue um candidato aprovado de um profissional que
**opera** isto. Também é o melhor item do seu portfólio.

## Pré-requisitos
- Labs 00–09 concluídos (este capstone reusa o que você construiu em cada um).

## Roteiro (alto nível)
1. Desenhar a arquitetura ponta a ponta e o fluxo de dados (diagrama primeiro).
2. Montar a serverless API conteinerizada (labs 01/02/05).
3. Plugar o retrieval com vector search + cache (labs 07/08/09).
4. Adicionar o pipeline assíncrono de ingestão (lab 06).
5. Fechar segurança (lab 03) e observabilidade (lab 04) atravessando tudo.
6. Rodar end-to-end, medir e documentar.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Suba o máximo em **containers locais + emulators** (Postgres/Redis/Cosmos emulator,
  Functions Core Tools) e só promova para Azure o que quiser demonstrar.
- Teardown: como há vários serviços, use **um único resource group** e exclua-o inteiro
  ao terminar.

## Ao final você deve saber explicar
- Como os quatro domínios se conectam num back-end de IA real?
- Onde estão os trade-offs de custo, latência e resiliência do seu design?
- Se um componente cair, como o sistema se comporta e como você descobre (observabilidade)?
- Qual a história de uma request, do HTTP ao trace?
