# 04 · Observabilidade: OpenTelemetry + KQL

**Domínio:** D4 (20–25%) | **Semana:** 7 | **Ambiente:** local + Azure Monitor

## O que você vai construir
Instrumentar a app com **OpenTelemetry SDKs** (traces, metrics, logs), fazer **distributed
tracing** entre serviços e analisar tudo com **KQL** no **Azure Monitor / Application
Insights**.

## Por que este projeto existe
É o que separa "demo" de "produção", e casa direto com a sua cabeça de operações. O D4
cobra distributed tracing com OpenTelemetry e KQL — habilidade que poucos devs têm e que
você já enxerga melhor que a média.

## Fundamentos (entenda antes de codar)
- **Observabilidade (traces, metrics, logs):** os três sinais para entender o que o sistema
  está fazendo. *Por que importa:* sem eles, debugar produção é no escuro.
- **OpenTelemetry (OTel):** padrão aberto e vendor-neutral de instrumentação.
  *Por que importa:* o exame cobra OTel especificamente, e ele evita lock-in.
- **Span e trace:** span é uma operação; trace é a árvore de spans de uma request.
  *Por que importa:* é a unidade do distributed tracing.
- **Distributed tracing:** seguir uma request por vários serviços (API → fila → função →
  banco). *Por que importa:* achar onde o tempo/erro realmente está.
- **Azure Monitor / Application Insights:** o backend que recebe a telemetria OTel.
- **KQL (Kusto Query Language):** linguagem para consultar logs e métricas. *Por que importa:*
  é como você responde "onde está a latência?" e "quantos erros na última hora?".

## Pré-requisitos
- Lab 00 concluído (idealmente já com Functions/messaging dos labs 05–06 para tracing real).
  Python + OTel SDK. Conta Azure.

## Roteiro (alto nível)
1. Instrumentar a app com OpenTelemetry (traces, metrics, logs).
2. Exportar a telemetria para o Azure Monitor / Application Insights.
3. Propagar contexto e ver um distributed trace cruzando serviços.
4. Escrever queries KQL para latência, taxa de erro e volume.
5. Montar um gráfico/alerta simples a partir das queries.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- OTel roda local; dá para inspecionar spans num **console exporter** antes do Azure.
- Application Insights tem cota free mensal de ingestão.
- Teardown: exclua o recurso Application Insights/Log Analytics (ou resource group).

## Ao final você deve saber explicar
- Traces, metrics e logs: o que cada sinal responde?
- O que é um distributed trace e como o contexto se propaga?
- Por que OpenTelemetry em vez de SDK proprietário?
- Como uma query KQL responde "onde está a latência?"
