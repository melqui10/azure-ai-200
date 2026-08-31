# 09 · Azure Managed Redis para IA

**Domínio:** D2 (25–30% — o maior) | **Semana:** 11 | **Ambiente:** Redis em container + Azure

## O que você vai construir
Usar **Azure Managed Redis** para deixar um back-end de IA rápido e barato: **caching** de
respostas de modelo (com **expiration** e **invalidation**) e **vector indexing** para
similarity search de baixa latência em memória.

## Por que este projeto existe
Chamada de LLM e vector search batem em latência e custo. Redis resolve os dois: cacheia o
que repete e serve vetores em memória. É um sub-domínio explícito do D2 e o que separa um
back-end de IA "que funciona" de um "que aguenta produção".

## Fundamentos (entenda antes de codar)
- **Azure Managed Redis:** Redis gerenciado, em memória, de baixíssima latência.
- **Caching:** guardar o resultado de uma operação cara para reusar. *Por que importa:*
  corta custo de modelo e latência quando a mesma pergunta volta.
- **Expiration (TTL):** todo item de cache precisa de prazo de validade. *Por que importa:*
  evita servir resposta velha e controla memória.
- **Invalidation:** remover/atualizar cache quando a fonte muda. *Por que importa:* é a parte
  difícil — "cache stale" é bug clássico.
- **Vector indexing no Redis:** indexar embeddings para similarity search em memória.
  *Por que importa:* retrieval ultrarrápido para o caminho quente.
- **Cache-aside:** o padrão "olha o cache; se faltou, busca na fonte e popula". *Por que
  importa:* é o padrão que o exame espera que você reconheça.

## Pré-requisitos
- Lab 00 concluído. Python + cliente Redis. Embeddings (reuse os do lab 07/08).

## Roteiro (alto nível)
1. Subir Redis (container local) e conectar via SDK.
2. Implementar cache-aside para respostas de modelo, com TTL.
3. Implementar invalidation quando a fonte muda.
4. Criar um vector index no Redis e rodar similarity search.
5. Comparar latência/custo com e sem cache.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Rode **Redis num container** local — caching e vector index funcionam sem Azure.
- Azure Managed Redis cobra por hora — suba o menor tier e destrua no mesmo dia.
- Teardown: pare o container; exclua a instância Managed Redis (ou resource group).

## Ao final você deve saber explicar
- O que é cache-aside e quando ele se aplica?
- Como escolher TTL e como fazer invalidation corretamente?
- Quando usar vector index no Redis vs no Cosmos/Postgres?
