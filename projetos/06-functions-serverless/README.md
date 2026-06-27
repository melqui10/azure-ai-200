# 06 · Serverless APIs com Azure Functions

**Domínio:** D3 (20–25%) | **Semana:** 8 | **Ambiente:** Functions Core Tools (local) + Azure

## O que você vai construir
Um **function app** em Python com **triggers** e **bindings** (HTTP, timer, queue, blob)
que expõe uma **serverless API** e processa trabalho de back-end sob demanda — depois,
deploy do function app no Azure.

## Por que este projeto existe
Serverless é a cola do back-end de IA: inferência sob demanda, sem servidor para gerir,
escalando do zero. O D3 cobra triggers/bindings e o deploy de function apps — base para
ligar tudo (filas, eventos, HTTP) nos próximos labs.

## Fundamentos (entenda antes de codar)
- **Azure Functions:** compute serverless orientado a eventos; você escreve só a função.
- **Trigger:** o evento que **dispara** a função (HTTP request, timer, mensagem na fila,
  blob novo). *Por que importa:* define quando seu código roda.
- **Binding:** conexão declarativa de **entrada/saída** com outros serviços, sem código de
  plumbing. *Por que importa:* menos boilerplate para ler/gravar em Storage, Queue, etc.
- **Serverless API:** expor endpoints via HTTP trigger. *Por que importa:* o jeito mais
  leve de publicar uma API de inferência.
- **Hosting plans (Consumption vs Premium):** scale-to-zero vs cold start/always-ready.
  *Por que importa:* trade-off entre custo e latência inicial.
- **`local.settings.json` e app settings:** config local vs na nuvem (e secrets via Key Vault).

## Pré-requisitos
- Lab 00 concluído. Azure Functions Core Tools. Python. Conta Azure.

## Roteiro (alto nível)
1. Criar o function app local com um HTTP trigger (a serverless API).
2. Adicionar bindings de entrada/saída (ex.: queue/blob).
3. Adicionar um timer trigger para trabalho agendado.
4. Configurar app settings e secrets (do Key Vault).
5. Deploy do function app no Azure e teste do endpoint.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- **Functions Core Tools** roda tudo localmente — desenvolva e teste sem custo.
- Plano Consumption tem free grant mensal generoso.
- Teardown: exclua o function app e o storage associado (ou o resource group).

## Ao final você deve saber explicar
- Diferença entre trigger e binding, com um exemplo de cada?
- Quando usar Consumption vs Premium plan?
- Como uma serverless API escala do zero e o que é cold start?
