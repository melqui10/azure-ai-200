# 🚀 Comece aqui — Estudo AI-200

> **Porta de entrada do seu estudo.** Voltou e não lembra por onde estava ou como
> isto funciona? Leia este arquivo. (Ou peça ao Claude: *"me explique como usar os projetos"* —
> ele lê este arquivo e te explica.)

Certificação alvo: **AI-200 — Developing AI Cloud Solutions on Azure**
(credencial **Azure AI Cloud Developer Associate**, sucessora da AZ-204).

---

## 📦 O que foi feito (o que existe aqui)

```
AI-200/
├── COMECE-AQUI.md          ← você está aqui (como estudar)
├── ai-200-plano.html       ← o plano: mercado, 4 domínios, cronograma de 12 semanas
├── projetos/
│   ├── README.md           ← índice mestre (o mapa detalhado dos projetos)
│   ├── 00-fundamentos/            ← Python p/ Azure SDKs + auth keyless
│   ├── 01-containers-acr/         ← Docker, ACR, ACR Tasks, App Service
│   ├── 02-orquestracao-containers/← Container Apps, KEDA, AKS, troubleshooting
│   ├── 03-cosmos-vector/          ← Cosmos DB for NoSQL, vector search, change feed
│   ├── 04-postgresql-rag/         ← PostgreSQL, pgvector, RAG patterns
│   ├── 05-redis-cache/            ← Azure Managed Redis, caching, vector indexing
│   ├── 06-functions-serverless/   ← Azure Functions, triggers/bindings, serverless API
│   ├── 07-mensageria-eventos/     ← Service Bus, Event Grid, dead-letter
│   ├── 08-seguranca/              ← Key Vault, App Configuration
│   ├── 09-observabilidade/        ← OpenTelemetry, KQL, Azure Monitor
│   └── 10-capstone/              ← une tudo (back-end de IA end-to-end)
└── docs/superpowers/       ← spec e plano de implementação desta estrutura
```

Cada pasta de projeto é um **pacote de estudo autoguiado** com 4 arquivos:

| Arquivo | Para quê serve | Quando ler |
|---|---|---|
| `README.md` | Ensina **o que** e **por quê** — fundamentos, conceitos, roteiro | Você lê **primeiro** |
| `CLAUDE.md` | Instruções para o **Claude** (modo professor) — não é pra você | O Claude lê sozinho ao abrir a pasta |
| `RECURSOS.md` | Links oficiais (Microsoft Learn, SDKs) | Quando precisar da doc real |
| `CHECKLIST.md` | Definição de "pronto" + o que você deve saber explicar | Durante e ao **fim** |

---

## 🧭 Por onde começo

Siga a **ordem de execução** (que segue o cronograma, **não** a numeração):

```
00-fundamentos → 01-containers-acr → 02-orquestracao-containers
→ 08-seguranca → 09-observabilidade → 06-functions-serverless → 07-mensageria-eventos
→ 03-cosmos-vector → 04-postgresql-rag → 05-redis-cache → 10-capstone
```

Sempre comece pela **`00-fundamentos`** — ela monta o ambiente que todos os outros reusam.
A lógica da ordem: fecha o gap de dev, ataca containers (adjacente à sua força) e
segurança/observabilidade (sua casa) para ganhar tração, e só então o domínio mais
pesado e novo — data services + vector search (D2).

---

## ▶️ Como usar — passo a passo de uma sessão

1. **Escolha o projeto** pela ordem acima.
2. **Abra o Claude *dentro* da pasta** (passo crítico):
   ```
   cd projetos/00-fundamentos
   claude
   ```
   Ali o Claude lê o `CLAUDE.md` daquela pasta e já entra no contexto certo.
3. **Leia o `README.md`** você mesmo — ou peça *"me explique os fundamentos deste projeto"*.
   É aqui que você entende os conceitos antes de codar.
4. **Peça o passo-a-passo detalhado:** *"Vamos começar o roteiro. Me guie no passo 1,
   explicando antes de cada coisa."* (O detalhe é gerado na hora, de propósito, pra não envelhecer.)
5. **Trabalhe no modo professor** (veja abaixo).
6. **Feche pelo `CHECKLIST.md`:** confirme que funciona, que documentou o portfólio e —
   o mais importante p/ a prova — que você **sabe explicar** os conceitos.

---

## 👩‍🏫 O que é "modo professor"

O `CLAUDE.md` de cada pasta instrui o Claude a:
- explicar o conceito **antes** de mostrar o passo;
- ir em **passos pequenos**;
- **deixar você escrever o código** e revisar — não despejar a solução pronta;
- sempre puxar o **porquê** e os trade-offs;
- avisar **custo + teardown** antes de subir qualquer recurso Azure.

Se ele começar a fazer tudo por você, diga: *"deixa eu escrever, só me revise."*

---

## ✅ Hábitos que valem a pena

- **Free/local primeiro.** Muito lab você roda sem gastar: containers locais com Docker,
  PostgreSQL/Redis em container, Functions e Cosmos DB no emulator, embeddings com índice
  local. Só suba Azure real quando o conceito já estiver claro.
- **Teardown sempre.** Cada `CHECKLIST.md` tem um item de encerramento — destrua os
  recursos ao fim da sessão para não acumular custo.
- **Commit por etapa.** O repositório git já está pronto; vá commitando seu progresso.
  Vira histórico de portfólio.
- **Um lab alimenta o outro.** O `00` monta o ambiente; `08`/`09` (segurança e
  observabilidade) atravessam todos os demais; o `10-capstone` reúne containers + vector
  search + messaging + segurança + observabilidade. Por isso a ordem importa.

---

## ⚠️ Pendência antes de mergulhar

O guia de estudo oficial confirma a **nota de corte 700** e os **4 domínios com pesos**,
mas **não** traz duração, número de questões, custo nem idiomas disponíveis. Antes de
agendar, confirme isso na página da certificação e no Pearson VUE. Os `RECURSOS.md`
trazem os links oficiais por tópico.

---

## 📊 Acompanhe o progresso

Abra o **`ai-200-plano.html`** no navegador: ele tem um medidor de prontidão com
checkboxes por semana (salvos no navegador). É o seu painel de progresso geral.
