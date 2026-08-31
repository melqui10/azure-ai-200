# Checklist de conclusão — 08 PostgreSQL + pgvector + RAG

## Funciona
- [ ] Postgres com pgvector no ar (container local ou Azure)
- [ ] Schema modelado; embeddings + metadados inseridos
- [ ] Vector similarity search com metadata filter retornando trechos relevantes
- [ ] Índice vetorial (HNSW/IVFFlat) criado e ganho medido
- [ ] Loop de RAG (retrieve → prompt → resposta) funcionando com connection pooling

## Portfólio (GitHub)
- [ ] README com o problema e diagrama do pipeline de RAG
- [ ] Schema SQL e estratégia de indexing documentados
- [ ] Uma linha de impacto mensurável (ex.: latência da busca antes/depois do índice)

## Sei explicar (autoavaliação)
- [ ] Como o pgvector calcula similaridade e quais operadores de distância existem?
- [ ] HNSW vs IVFFlat: o trade-off?
- [ ] O que o metadata filter resolve em RAG multi-tenant?
- [ ] Por que connection pooling importa aqui?

## Encerramento
- [ ] Teardown concluído (container removido / servidor PostgreSQL excluído)
