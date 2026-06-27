# 03 · Cosmos DB for NoSQL + vector search

**Domínio:** D2 (25–30% — o maior) | **Semana:** 10 | **Ambiente:** emulator local + Azure

## O que você vai construir
Uma base no **Azure Cosmos DB for NoSQL** que guarda documentos com seus **embeddings**,
roda **vector similarity search** para retrieval semântico, é otimizada em **RUs/indexing**
e reage a mudanças com um **change feed processor**.

## Por que este projeto existe
D2 é o maior domínio do exame e o mais distante da sua rotina atual. Vector search no banco
operacional (em vez de um serviço separado) é a tendência forte — e cai direto na prova.

## Fundamentos (entenda antes de codar)
- **Cosmos DB for NoSQL:** banco de documentos distribuído; você acessa via SDK e query.
- **Request Units (RUs):** a moeda de throughput do Cosmos. *Por que importa:* indexing e
  consistency mexem direto no custo e na latência.
- **Indexing policies:** o que é indexado muda performance e RUs. *Por que importa:* indexar
  demais custa, de menos deixa a query lenta.
- **Consistency levels:** do strong ao eventual — trade-off entre latência, custo e garantia.
- **Embeddings + vector search:** transformar texto em vetor e buscar por similaridade
  (distância). *Por que importa:* é o coração do retrieval semântico.
- **Change feed processor:** lê inserções/atualizações em ordem para reagir a mudanças
  (ex.: gerar embedding de item novo). *Por que importa:* mantém o índice vetorial atualizado.

## Pré-requisitos
- Lab 00 concluído. Python + SDK do Cosmos. Um modelo de embeddings (Azure OpenAI ou local).

## Roteiro (alto nível)
1. Conectar via SDK; criar container e rodar queries básicas.
2. Ajustar indexing policy e observar o efeito nos RUs.
3. Gerar embeddings dos documentos e gravá-los.
4. Configurar o vector index e rodar vector similarity search.
5. Implementar um change feed processor que reage a itens novos/atualizados.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Use o **Azure Cosmos DB emulator** localmente para queries, indexing e change feed sem custo.
- Cosmos tem free tier (RUs/armazenamento grátis por conta).
- Embeddings: dá para praticar com um modelo local antes de chamar Azure OpenAI.
- Teardown: exclua a conta Cosmos (ou o resource group) ao terminar.

## Ao final você deve saber explicar
- O que são RUs e como indexing/consistency afetam custo e latência?
- Como funciona vector similarity search e qual métrica de distância usar?
- Para que serve o change feed e por que ele é melhor que fazer polling?
