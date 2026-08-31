# Checklist de conclusão — 03 Segurança

## Funciona
- [ ] Key Vault criado; secrets gravados e uma nova versão gerada (rotation)
- [ ] App lê secrets via SDK keyless e lida com a troca de versão
- [ ] App Configuration centralizando settings da app
- [ ] Feature flag alternando comportamento sem redeploy
- [ ] App Configuration referenciando um secret do Key Vault

## Portfólio (GitHub)
- [ ] README com diagrama (app → App Config → Key Vault, keyless)
- [ ] Decisões de RBAC/managed identity documentadas
- [ ] Uma linha de impacto mensurável (ex.: zero segredos no repositório)

## Sei explicar (autoavaliação)
- [ ] Key Vault vs App Configuration: o que vai em cada um?
- [ ] Como rotacionar um secret sem downtime?
- [ ] O ganho de retrieval keyless vs chave de acesso?

## Encerramento
- [ ] Teardown concluído (Key Vault e App Configuration/resource group excluídos)
