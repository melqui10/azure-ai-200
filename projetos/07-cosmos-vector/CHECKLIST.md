# Checklist de conclusão — 07 Cosmos DB + vector search

## Funciona
- [ ] Conexão via SDK; container criado e queries rodando
- [ ] Indexing policy ajustada e efeito nos RUs observado
- [ ] Embeddings gerados e gravados nos documentos
- [ ] Vector similarity search retornando os itens mais próximos
- [ ] Change feed processor reagindo a itens novos/atualizados

## Portfólio (GitHub)
- [ ] README com o problema e diagrama (ingest → embedding → vector search)
- [ ] Nota sobre RUs/indexing e a métrica de distância escolhida
- [ ] Uma linha de impacto mensurável (ex.: RUs/query, latência do retrieval)

## Sei explicar (autoavaliação)
- [ ] O que são RUs e como indexing/consistency mexem em custo e latência?
- [ ] Como funciona vector similarity search e que métrica você usou?
- [ ] Por que change feed em vez de polling?

## Encerramento
- [ ] Teardown concluído (conta Cosmos/resource group excluída)
