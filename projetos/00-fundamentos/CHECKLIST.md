# Checklist de conclusão — 00 Fundamentos

## Funciona
- [ ] `venv` criado e SDKs instalados (`azure-identity`, `azure-keyvault-secrets`)
- [ ] `az login` + `DefaultAzureCredential` autenticam sem chave no código
- [ ] Key Vault criado e um secret gravado
- [ ] App lê o secret via SDK, sem credencial hardcoded
- [ ] Chamada tem tratamento de erro (timeout/retry) e há uma versão async

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança (keyless) e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] Por que keyless é melhor que chave no `.env`?
- [ ] O que `DefaultAzureCredential` tenta, e em que ordem?
- [ ] Quando usar Key Vault vs App Configuration?

## Encerramento
- [ ] Teardown concluído (resource group de teste excluído)
