## Kubernetes Learning Projects

Este repositório contém três projetos de aprendizado com Kubernetes, cada um focando em diferentes conceitos e práticas:

## 1. K8S-TEST1

Descrição: Projeto inicial de Kubernetes, usando apenas manifests básicos (Deployment, Service, Namespace).

Objetivo: Praticar deploy de múltiplos pods, services e namespace sem ferramentas adicionais.

## Destaques:

- Deployments e Services simples

- Comunicação básica entre pods

- Estrutura de namespace para organização

## 2. K8S-TEST2-HPA-PROBES-LIMITS

Descrição: Projeto intermediário, adicionando práticas essenciais de produção para pods.

Objetivo: Aprender a tornar os pods mais resilientes e escaláveis.

## Destaques:

- HPA (Horizontal Pod Autoscaler): Ajuste automático do número de pods baseado em métricas de CPU.

- Liveness e Readiness Probes: Monitoramento do estado dos pods para reinícios automáticos e controle de tráfego.

- Resource Limits e Requests: Garantir que pods não ultrapassem os recursos disponíveis no cluster.

## 3. K8S-HELM

Descrição: Projeto usando Helm Charts para gerenciar deploys de forma mais estruturada.

Objetivo: Aprender a usar Helm para templates, reutilização e parametrização de manifests.

## Destaques:

- Uso de templates para múltiplos ambientes/devices

- Variáveis parametrizadas (values.yaml)

- Facilidade de upgrade e manutenção de deploys

Estrutura geral dos projetos

Manifests e charts estão prontos para teste em cluster local (minikube, k3s ou kind).

Todos os projetos são focados em aprendizado e simulação de práticas reais de microserviços e devops com Kubernetes.

## Como testar

Clone o repositório desejado.

## Para projetos sem Helm:

kubectl apply -f <diretório-dos-manifests>


## Para o projeto Helm:

helm install <nome-release> ./<chart-directory>


## Verifique os pods e services:

kubectl get pods -n <namespace>
kubectl get svc -n <namespace>

## Aprendizados

- Isolamento de serviços com namespaces

- Comunicação entre pods via Services

- Resiliência com probes e HPA

- Gestão de deploys com Helm