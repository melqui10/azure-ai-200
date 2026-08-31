# 08 · PostgreSQL + pgvector + RAG

**Domínio:** D2 (25–30% — o maior) | **Semana:** 11 | **Ambiente:** Postgres em container + Azure

## O que você vai construir
Um pipeline de **RAG** sobre **Azure Database for PostgreSQL** com a extensão **pgvector**:
modelar o schema, gravar embeddings, rodar **vector similarity search** com **metadata
filter**, montar o padrão retrieve→augment→generate e otimizar **indexing** e **connection**.

## Por que este projeto existe
RAG é o padrão de IA mais pedido no mercado, e a AI-200 cobra ele no banco relacional
(pgvector), não num serviço de busca à parte. Você sai sabendo a versão "de produção" que
cai na prova.

## Fundamentos (entenda antes de codar)
- **Azure Database for PostgreSQL (Flexible Server):** Postgres gerenciado; você conecta
  via SDK/driver e modela tabelas como em qualquer Postgres.
- **pgvector:** extensão que adiciona o tipo `vector` e operadores de distância.
  *Por que importa:* permite vector similarity search dentro do SQL que você já conhece.
- **Indexing para vetores (HNSW / IVFFlat):** acelera a busca aproximada. *Por que importa:*
  sem índice a busca é linear; o índice troca um pouco de recall por muita latência a menos.
- **RAG (retrieval-augmented generation):** recuperar trechos relevantes e injetá-los no
  prompt do modelo. *Por que importa:* respostas fundamentadas na sua base, com menos alucinação.
- **Metadata filter:** combinar similaridade vetorial com filtros SQL (tenant, data, tipo).
  *Por que importa:* retrieval correto e seguro em dados multi-tenant.
- **Connection optimization:** pooling e reuso de conexão. *Por que importa:* throughput e
  latência num back-end que faz muitas queries curtas.

## Pré-requisitos
- Lab 00 concluído. Python + driver Postgres. Um modelo de embeddings.

## Roteiro (alto nível)
1. Subir Postgres com pgvector (container local) e modelar a tabela de documentos.
2. Gerar embeddings e inserir documentos + metadados.
3. Rodar vector similarity search com metadata filter.
4. Criar índice vetorial (HNSW/IVFFlat) e medir o ganho.
5. Montar o loop de RAG (retrieve → prompt → resposta) e aplicar connection pooling.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Rode **Postgres + pgvector num container** local — todo o RAG funciona sem Azure.
- Azure Database for PostgreSQL tem tier burstable barato para validar a versão gerenciada.
- Teardown: pare/remova o container; exclua o servidor PostgreSQL (ou resource group) no Azure.

## Ao final você deve saber explicar
- Como o pgvector faz vector similarity search e quais operadores de distância existem?
- HNSW vs IVFFlat: o trade-off entre recall, memória e latência?
- O que muda no RAG ao adicionar metadata filter?
- Por que connection pooling importa num back-end de IA?
