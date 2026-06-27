# 07 · Messaging e eventos assíncronos

**Domínio:** D3 (20–25%) | **Semana:** 9 | **Ambiente:** emulators/local + Azure

## O que você vai construir
Um pipeline assíncrono de back-end com **Azure Service Bus** (queues, topics, subscriptions
e **dead-letter** handling) e **Azure Event Grid** (filters, custom events e retries),
amarrando com as Functions do lab 06.

## Por que este projeto existe
Soluções de IA escalam desacoplando o trabalho pesado da request do usuário. O D3 cobra
exatamente isso: enfileirar e processar no back-end (Service Bus) e reagir a eventos
(Event Grid). Saber quando usar cada um é o ponto.

## Fundamentos (entenda antes de codar)
- **Mensagem vs evento:** mensagem é um comando/dado para ser **processado** (Service Bus);
  evento é uma **notificação** de que algo aconteceu (Event Grid). *Por que importa:* é a
  decisão arquitetural central do domínio.
- **Service Bus queue:** fila ponto-a-ponto para trabalho de back-end confiável.
- **Topics + subscriptions:** publish/subscribe com filtros por subscription (fan-out).
- **Dead-letter queue (DLQ):** para onde vão mensagens que falharam ou expiraram.
  *Por que importa:* sem DLQ, mensagem ruim trava ou some — DLQ é resiliência.
- **Event Grid:** roteamento de eventos com **filters**, **custom events** e **retries**.
  *Por que importa:* event-driven workflows com entrega confiável.
- **Idempotência e retries:** processar a mesma mensagem duas vezes não pode quebrar o estado.

## Pré-requisitos
- Lab 00 e (idealmente) lab 06 concluídos. Python + SDKs. Conta Azure.

## Roteiro (alto nível)
1. Criar uma Service Bus queue; enviar e processar mensagens.
2. Adicionar topic + subscriptions com filtros (fan-out).
3. Forçar falhas e inspecionar/reprocessar a dead-letter queue.
4. Publicar custom events no Event Grid com filters e observar retries.
5. Ligar o consumo a uma Function (queue trigger) do lab 06.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Comece a lógica de produtor/consumidor **localmente** (ex.: emulador/cliente) antes do Azure.
- Service Bus tem tier Basic barato; Event Grid cobra por operação (volume baixo = centavos).
- Teardown: exclua o namespace do Service Bus e os tópicos do Event Grid (ou resource group).

## Ao final você deve saber explicar
- Service Bus vs Event Grid: mensagem vs evento, quando cada um?
- Para que serve a dead-letter queue e como reprocessar dela?
- Por que idempotência é obrigatória quando há retries?
