# Checklist de conclusão — 06 Messaging e eventos

## Funciona
- [ ] Service Bus queue enviando e processando mensagens
- [ ] Topic + subscriptions com filtros (fan-out) funcionando
- [ ] Dead-letter queue inspecionada e mensagem reprocessada
- [ ] Event Grid com custom events, filters e retries observados
- [ ] Consumo ligado a uma Function (queue trigger) do lab 05

## Portfólio (GitHub)
- [ ] README com o problema e diagrama do fluxo assíncrono
- [ ] Decisão Service Bus vs Event Grid justificada
- [ ] Uma linha de impacto mensurável (ex.: throughput, mensagens em DLQ tratadas)

## Sei explicar (autoavaliação)
- [ ] Mensagem vs evento: quando Service Bus, quando Event Grid?
- [ ] Para que serve a DLQ e como reprocessar dela?
- [ ] Por que idempotência é obrigatória com retries?

## Encerramento
- [ ] Teardown concluído (namespace Service Bus e tópicos Event Grid excluídos)
