# 01 · Containers + Azure Container Registry

**Domínio:** D1 (20–25%) | **Semanas:** 3–4 | **Ambiente:** Docker local + Azure

## O que você vai construir
Empacotar o app Python do lab 00 numa imagem Docker, publicá-la com versionamento no
**Azure Container Registry (ACR)**, fazer build na nuvem com **ACR Tasks** e dar deploy
do container no **Azure App Service** com env vars e secrets.

## Por que este projeto existe
Containers são a unidade de deploy de praticamente tudo em produção. O D1 cobre o ciclo
"imagem → registry → run". Domine isto e os labs seguintes só trocam o que roda dentro do
container. É território adjacente à sua força de infra.

## Fundamentos (entenda antes de codar)
- **Imagem vs container:** imagem é o pacote imutável; container é a instância em execução.
  *Por que importa:* versionar a imagem é o que torna deploy reproduzível.
- **Dockerfile:** receita de build em camadas. *Por que importa:* camadas bem ordenadas =
  builds rápidos e imagens pequenas.
- **Azure Container Registry (ACR):** seu registry privado — push, pull, tags, versões.
- **ACR Tasks:** build e run de imagens **na nuvem**, sem Docker local (e com triggers).
- **App Service para containers:** PaaS que roda sua imagem; injeta env vars e secrets.
- **Tags e versionamento:** `:latest` é armadilha; tags imutáveis (ex.: git sha) garantem
  rastreabilidade.

## Pré-requisitos
- Lab 00 concluído. Docker instalado. `az` CLI. Conta Azure.

## Roteiro (alto nível)
1. Escrever o `Dockerfile` do app Python; build e run local.
2. Criar um ACR; fazer push da imagem com tag versionada.
3. Refazer o build com **ACR Tasks** (build na nuvem).
4. Deploy do container no App Service.
5. Injetar configuração via app settings + secrets (do Key Vault, ligando ao lab 08).

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Build e run **locais** com Docker custam zero — valide a imagem antes de subir.
- ACR tem tier Basic barato; App Service tem tier free/básico.
- Teardown: exclua o App Service e o ACR (ou o resource group) ao terminar.

## Ao final você deve saber explicar
- Por que evitar `:latest` e versionar imagens?
- Quando usar ACR Tasks em vez de build local?
- App Service para containers vs Container Apps vs AKS — o que muda?
