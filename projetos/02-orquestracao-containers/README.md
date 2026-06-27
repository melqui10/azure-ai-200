# 02 · Orchestration: Container Apps + AKS

**Domínio:** D1 (20–25%) | **Semanas:** 4–5 | **Ambiente:** Azure (com fallback local)

## O que você vai construir
Rodar a imagem do lab 01 em dois orquestradores: **Azure Container Apps** (com revisions
e **event-driven scaling via KEDA**) e **Azure Kubernetes Service (AKS)** via **manifest
files**. E praticar **troubleshooting** por logs, events e conectividade.

## Por que este projeto existe
Hospedar um container é fácil; operá-lo sob carga, com escala e versões, é o que o D1
realmente cobra. Aqui você aprende a decidir entre App Service, Container Apps e AKS — e
a diagnosticar quando algo não sobe.

## Fundamentos (entenda antes de codar)
- **Azure Container Apps:** serverless containers gerenciados; abstrai o Kubernetes.
  *Por que importa:* é o caminho mais comum para microserviços e workloads de IA hoje.
- **Revisions:** versões imutáveis do app; permitem rollout e split de tráfego.
- **KEDA (Kubernetes Event-driven Autoscaling):** escala por evento (fila, HTTP, métrica),
  inclusive **scale-to-zero**. *Por que importa:* escala dirigida por demanda real.
- **AKS:** Kubernetes gerenciado para controle total. *Por que importa:* cai no exame via
  deploy por manifests.
- **Manifest files:** `Deployment`, `Service` — o estado desejado declarado em YAML.
- **Troubleshooting:** logs, events e teste de conectividade end-to-end são o kit de diagnóstico.

## Pré-requisitos
- Lab 01 concluído (imagem no ACR). `az` CLI, `kubectl`. Conta Azure.

## Roteiro (alto nível)
1. Deploy da imagem do ACR no Container Apps; configurar o environment.
2. Criar uma nova revision e dividir tráfego entre versões.
3. Configurar scaling com KEDA (ex.: por requisições ou por mensagens de fila).
4. Subir um cluster AKS pequeno e aplicar manifests (`Deployment` + `Service`).
5. Quebrar algo de propósito e diagnosticar por logs/events/conectividade.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/local
- Pratique manifests e troubleshooting **localmente** com `kind`/`minikube` antes do AKS.
- Container Apps tem free grant mensal; AKS cobra os nós — suba o **menor** cluster e
  destrua no mesmo dia.
- Teardown: exclua o cluster AKS e o Container Apps environment (ou o resource group).

## Ao final você deve saber explicar
- App Service × Container Apps × AKS: quando cada um?
- Como o KEDA decide escalar, e o que é scale-to-zero?
- Qual sua sequência de diagnóstico quando um container não sobe?
