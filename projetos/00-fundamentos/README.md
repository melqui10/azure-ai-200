# 00 · Fundamentos — Python p/ Azure SDKs + auth keyless

**Domínio:** Pré-requisito · D4 | **Semanas:** 1–2 | **Ambiente:** local + free-tier

## O que você vai construir
Seu ambiente de desenvolvimento: um projeto Python que conecta a serviços Azure
via SDK, autentica **sem chaves** (`DefaultAzureCredential` / managed identity) e
lê secrets do Key Vault. É a base que todos os outros labs reusam.

## Por que este projeto existe
Sua base é infra; o gap é o lado dev. A AI-200 pede que você **construa** back-end,
não só provisione. Aqui você fecha esse gap **antes** de qualquer projeto: como um SDK
Azure se comporta (clients, paginação, async, falhas) e como autenticar de forma keyless.

## Fundamentos (entenda antes de codar)
- **Azure SDK for Python:** clients por serviço, padrões de paginação, operações async.
  *Por que importa:* todo lab daqui pra frente é "instanciar um client e chamar métodos".
- **`DefaultAzureCredential`:** classe que tenta várias formas de auth em ordem
  (env, managed identity, `az login`). *Por que importa:* é como você fica **keyless**.
- **Managed identity vs chave de API:** identidade gerenciada pelo Entra ID elimina
  segredos no código. *Por que importa:* cai em D4 e é boa prática de produção.
- **Key Vault para secrets:** quando um segredo é inevitável, ele vive no cofre, não no `.env`.
- **venv + variáveis de ambiente:** isolamento de dependências e config fora do código.
- **Async, timeout e retry:** chamadas a serviços são de rede — lentas e falham. Você
  precisa tratar isso desde o começo.

## Pré-requisitos
- Conta Azure (free tier serve). Python 3.10+. `az` CLI. Docker (para os próximos labs).

## Roteiro (alto nível)
1. Criar `venv` e instalar `azure-identity` + um SDK de serviço.
2. Configurar `az login` e `DefaultAzureCredential`.
3. Criar um Key Vault e gravar um secret de teste.
4. Ler o secret via SDK, **sem chave no código**.
5. Adicionar tratamento de erro (timeout/retry) e uma versão async.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Azure free account dá créditos iniciais; Key Vault tem tier free generoso.
- Dá para praticar a lógica de SDK/async/erros **localmente** com mocks antes de gastar.
- Teardown: exclua o resource group de teste ao terminar a sessão.

## Ao final você deve saber explicar
- Por que `DefaultAzureCredential` é melhor que uma chave no `.env`?
- O que `DefaultAzureCredential` tenta, e em que ordem?
- Como uma chamada de SDK difere de uma chamada local (latência, falha, custo)?
