# Checklist de conclusão — 01 Containers + ACR

## Funciona
- [ ] `Dockerfile` escrito; imagem builda e roda local
- [ ] ACR criado; imagem com tag versionada (não `:latest`)
- [ ] Build refeito com ACR Tasks (`az acr build`)
- [ ] Container em execução no App Service respondendo
- [ ] Config injetada via app settings; secret vindo do Key Vault

## Portfólio (GitHub)
- [ ] README com o problema e diagrama (imagem → ACR → App Service)
- [ ] Dockerfile comentado e estratégia de tags documentada
- [ ] Uma linha de impacto mensurável (ex.: tamanho da imagem, tempo de build)

## Sei explicar (autoavaliação)
- [ ] Por que versionar imagens em vez de `:latest`?
- [ ] Quando ACR Tasks ganha de build local?
- [ ] Como secrets chegam ao container sem ir para a imagem?

## Encerramento
- [ ] Teardown concluído (App Service e ACR/resource group excluídos)
