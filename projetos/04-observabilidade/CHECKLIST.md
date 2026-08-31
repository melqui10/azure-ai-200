# Checklist de conclusão — 04 Observabilidade

## Funciona
- [ ] App instrumentada com OpenTelemetry (traces, metrics, logs)
- [ ] Telemetria exportada para Azure Monitor / Application Insights
- [ ] Distributed trace cruzando ao menos dois serviços
- [ ] Queries KQL para latência, taxa de erro e volume
- [ ] Gráfico ou alerta simples montado a partir de uma query

## Portfólio (GitHub)
- [ ] README com diagrama da telemetria (app → OTel → Azure Monitor)
- [ ] As queries KQL versionadas e comentadas
- [ ] Uma linha de impacto mensurável (ex.: latência p95 identificada)

## Sei explicar (autoavaliação)
- [ ] Traces, metrics e logs: o que cada um responde?
- [ ] Como o contexto se propaga num distributed trace?
- [ ] Por que OpenTelemetry em vez de SDK proprietário?
- [ ] Como uma query KQL localiza a latência?

## Encerramento
- [ ] Teardown concluído (Application Insights/Log Analytics excluído)
