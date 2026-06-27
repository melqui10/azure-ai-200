# Checklist de conclusão — 02 Orchestration

## Funciona
- [ ] Imagem do ACR rodando no Container Apps
- [ ] Segunda revision criada e tráfego dividido entre versões
- [ ] Scaling com KEDA configurado e testado (gerou escala por evento)
- [ ] Cluster AKS com `Deployment` + `Service` aplicados via manifest
- [ ] Um problema diagnosticado por logs/events/conectividade

## Portfólio (GitHub)
- [ ] README com diagrama dos dois caminhos (Container Apps e AKS)
- [ ] Manifests YAML versionados e comentados
- [ ] Nota comparando custo/operação dos orquestradores

## Sei explicar (autoavaliação)
- [ ] App Service × Container Apps × AKS: critério de escolha?
- [ ] Como o KEDA escala e o que é scale-to-zero?
- [ ] Sua sequência de troubleshooting quando um pod/container não sobe?

## Encerramento
- [ ] Teardown concluído (AKS e Container Apps environment excluídos — checar nós!)
