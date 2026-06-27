# 08 · Segurança: Key Vault + App Configuration

**Domínio:** D4 (20–25%) | **Semana:** 6 | **Ambiente:** Azure (free-tier)

## O que você vai construir
Tirar segredos e configuração do código: **secrets com rotation e retrieval** no **Azure
Key Vault** e **configuração centralizada** (com **feature flags**) no **Azure App
Configuration** — consumidos pela app de forma keyless.

## Por que este projeto existe
É praticamente sua casa, e atravessa todos os outros labs (01–07 já consomem secrets daqui).
O D4 cobra separar **secrets**, **config** e **código** — higiene de produção que poucos
devs dominam e que joga em cima da sua força de segurança.

## Fundamentos (entenda antes de codar)
- **Azure Key Vault:** cofre para **secrets**, chaves e certificados, com controle de acesso
  via RBAC/managed identity. *Por que importa:* segredo nunca em código nem em `.env`.
- **Secret rotation:** trocar o segredo periodicamente sem quebrar a app (versões + referência).
  *Por que importa:* reduz a janela de exposição de uma credencial vazada.
- **Retrieval keyless:** ler o secret com `DefaultAzureCredential`, sem credencial para ler
  o cofre. *Por que importa:* fecha o ciclo de "zero segredo no código".
- **Azure App Configuration:** store central de **configuração** (não-secreta) e **feature
  flags**. *Por que importa:* mudar comportamento sem redeploy.
- **Key Vault vs App Configuration:** secret vai no Key Vault; config vai no App
  Configuration (que pode **referenciar** secrets do Key Vault). *Por que importa:* a
  separação certa é o que o exame pede.

## Pré-requisitos
- Lab 00 concluído (auth keyless já em pé). Python + SDKs. Conta Azure.

## Roteiro (alto nível)
1. Criar Key Vault; gravar secrets e gerar uma nova versão (rotation).
2. Ler secrets via SDK keyless e tratar a troca de versão.
3. Criar App Configuration; centralizar settings da app.
4. Adicionar uma feature flag e alternar comportamento sem redeploy.
5. Referenciar um secret do Key Vault a partir do App Configuration.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Key Vault e App Configuration têm tiers free/baratos; o custo aqui é mínimo.
- A app que consome pode rodar localmente com `az login` (keyless).
- Teardown: exclua o Key Vault e o App Configuration (ou o resource group).

## Ao final você deve saber explicar
- Key Vault vs App Configuration: o que vai em cada um?
- Como funciona secret rotation sem downtime?
- O que ganha ao ler secrets keyless em vez de com uma chave de acesso?
