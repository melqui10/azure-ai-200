# Projetos de estudo — AI-200

Pacotes de estudo guiados para a certificação **AI-200 — Developing AI Cloud
Solutions on Azure** (credencial *Azure AI Cloud Developer Associate*, sucessora
da AZ-204). Cada pasta é autoguiada: abra o Claude **dentro da pasta** e ele lê o
`CLAUDE.md` para te guiar no **modo professor** (explica antes de fazer; você
escreve o código; ele revisa).

Plano completo (mercado, domínios, cronograma): `../ai-200-plano.html`.
Novo por aqui ou voltou sem lembrar do fluxo? Comece pelo `../COMECE-AQUI.md`.

## Como usar
1. `cd` na pasta do projeto (ex.: `07-cosmos-vector/`).
2. Abra o Claude ali.
3. Leia o `README.md` (fundamentos + roteiro), siga o `CHECKLIST.md`.
4. Quando iniciar o build, peça o passo-a-passo detalhado — ele é gerado on-demand.

## Convenções
- Idioma: pt-BR. Termos técnicos ficam no original (ex.: vector search, RAG, dead-letter,
  triggers, bindings, change feed) — não traduzir.
- Ambiente: free/local por padrão (Docker, emulators, índice local); Azure real só quando
  inevitável, com custo + teardown.
- Linguagem dos labs: Python (base do perfil avaliado).

## Mapa dos projetos

| Pasta | Projeto | Domínio | Semana(s) | Stack |
|---|---|---|---|---|
| `00-fundamentos` | Python p/ Azure SDKs + auth keyless | Pré-req · D4 | 1–2 | Python, Azure SDKs, DefaultAzureCredential |
| `01-containers-acr` | Imagens, ACR, ACR Tasks, App Service | D1 | 3–4 | Docker, Azure Container Registry, App Service |
| `02-orquestracao-containers` | Container Apps + KEDA + AKS | D1 | 4–5 | Container Apps, KEDA, AKS, kubectl |
| `03-seguranca` | Key Vault + App Configuration | D4 | 6 | Key Vault, App Configuration, managed identity |
| `04-observabilidade` | OpenTelemetry + KQL | D4 | 7 | OpenTelemetry, Azure Monitor, KQL |
| `05-functions-serverless` | Serverless API com Azure Functions | D3 | 8 | Azure Functions, triggers/bindings |
| `06-mensageria-eventos` | Service Bus + Event Grid | D3 | 9 | Service Bus, Event Grid, dead-letter |
| `07-cosmos-vector` | Cosmos DB for NoSQL + vector search | D2 | 10 | Cosmos DB NoSQL, vector search, change feed |
| `08-postgresql-rag` | PostgreSQL + pgvector + RAG patterns | D2 | 11 | PostgreSQL, pgvector, RAG, Python SDK |
| `09-redis-cache` | Azure Managed Redis: caching + vector | D2 | 11 | Azure Managed Redis, caching, vector index |
| `10-capstone` | Back-end de IA end-to-end | Todos | 12 | Containers, vector DB, messaging, Key Vault, OTel |

## Domínios oficiais (pesos)
- **D1 — Develop containerized solutions on Azure** (20–25%)
- **D2 — Develop AI solutions by using Azure data management services** (25–30%) ← maior
- **D3 — Connect to and consume Azure services** (20–25%)
- **D4 — Secure, monitor, and troubleshoot Azure solutions** (20–25%)

## Ordem de execução recomendada
A numeração das pastas já segue o cronograma do plano: fecha o gap de dev, ataca containers
(adjacente à sua força) e segurança/observabilidade (sua casa) para tração rápida, e
só então o domínio mais pesado e novo (D2 — data services + vector search).

```
00-fundamentos → 01-containers-acr → 02-orquestracao-containers
→ 03-seguranca → 04-observabilidade → 05-functions-serverless → 06-mensageria-eventos
→ 07-cosmos-vector → 08-postgresql-rag → 09-redis-cache → 10-capstone
```
