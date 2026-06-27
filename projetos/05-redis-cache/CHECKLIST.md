# Checklist de conclusão — 05 Azure Managed Redis

## Funciona
- [ ] Redis no ar (container local ou Azure) e conexão via SDK
- [ ] Cache-aside para respostas de modelo com TTL funcionando
- [ ] Invalidation removendo/atualizando cache quando a fonte muda
- [ ] Vector index criado no Redis e similarity search retornando resultados
- [ ] Comparação de latência/custo com e sem cache registrada

## Portfólio (GitHub)
- [ ] README com o problema e diagrama (request → cache → fonte)
- [ ] Política de TTL e estratégia de invalidation documentadas
- [ ] Uma linha de impacto mensurável (ex.: hit rate, latência/custo evitado)

## Sei explicar (autoavaliação)
- [ ] O que é cache-aside e quando aplicar?
- [ ] Como escolher TTL e fazer invalidation sem servir dado velho?
- [ ] Vector index no Redis vs no Cosmos/Postgres: quando cada um?

## Encerramento
- [ ] Teardown concluído (container removido / instância Managed Redis excluída)
