# Guess Game — Kubernetes com K3d

Projeto acadêmico de implantação do jogo Guess Game em Kubernetes, utilizando K3d como ambiente de execução.

A solução contempla frontend React servido por NGINX, backend Python com Flask, banco de dados PostgreSQL, persistência de dados e escalabilidade automática do backend com Horizontal Pod Autoscaler (HPA).

## 1. Arquitetura

```text
                  Navegador
                      |
                      | localhost:3000
                      |
               frontend-service
                      |
               Frontend React
                    NGINX
                      |
                 /api/*
                      |
               backend-service
                      |
              Backend Flask
                2 a 5 pods
                      |
                postgres-service
                      |
                PostgreSQL
                      |
                PersistentVolume
```

### Componentes

| Componente | Tecnologia | Configuração |
|---|---|---|
| Cluster | K3d / K3s | 1 server + 1 agent |
| Frontend | React + NGINX | 1 réplica |
| Backend | Python + Flask | 2 a 5 réplicas |
| Banco de dados | PostgreSQL 16 | StatefulSet |
| Persistência | PVC | 1 GiB |
| Escalabilidade | Kubernetes HPA | CPU 60% |

### Imagens Docker utilizadas

As imagens já estão publicadas no Docker Hub. Portanto, não é necessário construir as imagens localmente para executar o projeto.

- Backend: `msousap/guessgame-backend:1.0.0`
- Frontend: `msousap/guessgame-frontend:1.0.0`
- Banco de dados: `postgres:16`

## 2. Estrutura do projeto

```text
guessgasme-kubernetes/
│
├── backend/
│   └── Dockerfile
│
├── frontend/
│   ├── Dockerfile.kubernetes
│   └── nginx.kubernetes.conf
│
├── guess_game/
│   └── Código original do jogo
│
├── kubernetes/
│   ├── 00-namespace.yaml
│   ├── 01-configmap.yaml
│   ├── 02-secret.yaml
│   │
│   ├── database/
│   │   ├── postgres-service.yaml
│   │   └── postgres-statefulset.yaml
│   │
│   ├── backend/
│   │   ├── backend-deployment.yaml
│   │   ├── backend-service.yaml
│   │   └── backend-hpa.yaml
│   │
│   └── frontend/
│       ├── frontend-deployment.yaml
│       └── frontend-service.yaml
│
├── docker-compose.yml
└── README.md
```

## 3. Pré-requisitos

O ambiente de execução deve possuir:

- Docker Engine instalado e em execução.
- kubectl instalado.
- K3d instalado.
- Conexão com a internet.
- Permissão para executar comandos Docker e Kubernetes.

O K3d utiliza containers Docker para executar os nós do cluster Kubernetes.

### Verificar as ferramentas

Execute no terminal Linux:

```bash
docker --version
kubectl version --client
k3d version
```

Verifique também se o Docker está funcionando:

```bash
docker info
```

Documentação oficial:

- Docker: https://docs.docker.com/engine/install/
- Kubernetes kubectl: https://kubernetes.io/docs/tasks/tools/
- K3d: https://k3d.io/

## 4. Clonar o repositório

Clone o repositório do projeto:

```bash
git clone <URL_DO_REPOSITORIO>
```

Entre no diretório:

```bash
cd guessgasme-kubernetes
```

Confira os arquivos:

```bash
ls -la
ls -la kubernetes
```

## 5. Criar o cluster Kubernetes com K3d

Crie um cluster com um nó server e um nó agent:

```bash
k3d cluster create guessgame \
  --servers 1 \
  --agents 1 \
  --wait
```

O K3d configurará automaticamente o contexto Kubernetes.

Verifique o contexto:

```bash
kubectl config current-context
```

O contexto esperado é:

```text
k3d-guessgame
```

Confira os nós:

```bash
kubectl get nodes
```

Os nós devem apresentar o status `Ready`.

## 6. Implantar a aplicação

Execute os comandos abaixo na raiz do projeto, respeitando a ordem de implantação.

### 6.1. Namespace

```bash
kubectl apply -f kubernetes/00-namespace.yaml
```

O projeto será implantado no namespace:

```text
guess-game
```

### 6.2. ConfigMap e Secret

```bash
kubectl apply -f kubernetes/01-configmap.yaml
kubectl apply -f kubernetes/02-secret.yaml
```

O ConfigMap centraliza as configurações de conexão com o PostgreSQL.

O Secret disponibiliza as credenciais do banco de dados aos containers.

**Observação de segurança:** o Secret fornecido utiliza a senha demonstrativa `secretpass`, adequada apenas para este ambiente acadêmico. Em ambientes reais, utilize uma senha forte e não versionada no repositório.

### 6.3. Banco de dados PostgreSQL

Implante os serviços:

```bash
kubectl apply -f kubernetes/database/postgres-service.yaml
```

Implante o StatefulSet:

```bash
kubectl apply -f kubernetes/database/postgres-statefulset.yaml
```

Aguarde a inicialização:

```bash
kubectl rollout status statefulset/postgres \
  -n guess-game \
  --timeout=180s
```

Verifique o pod e o volume persistente:

```bash
kubectl get pods,pvc -n guess-game
```

O PostgreSQL deverá estar em execução e seu PVC deverá apresentar status `Bound`.

### 6.4. Backend Flask

Implante o Deployment:

```bash
kubectl apply -f kubernetes/backend/backend-deployment.yaml
```

Implante o Service:

```bash
kubectl apply -f kubernetes/backend/backend-service.yaml
```

Aguarde a inicialização:

```bash
kubectl rollout status deployment/backend \
  -n guess-game \
  --timeout=180s
```

Verifique:

```bash
kubectl get pods -n guess-game
```

O backend inicia inicialmente com duas réplicas.

### 6.5. Horizontal Pod Autoscaler

Implante o HPA:

```bash
kubectl apply -f kubernetes/backend/backend-hpa.yaml
```

Confira a configuração:

```bash
kubectl get hpa -n guess-game
```

Configuração utilizada:

- Réplicas mínimas: 2.
- Réplicas máximas: 5.
- Métrica monitorada: CPU.
- Meta de utilização: 60%.

O HPA utiliza as métricas de consumo de CPU disponibilizadas pelo Metrics Server. No ambiente K3d utilizado na validação, o Metrics Server estava disponível e operacional.

Confira as métricas:

```bash
kubectl top nodes
kubectl top pods -n guess-game
```

### 6.6. Frontend React com NGINX

Implante o Deployment:

```bash
kubectl apply -f kubernetes/frontend/frontend-deployment.yaml
```

Implante o Service:

```bash
kubectl apply -f kubernetes/frontend/frontend-service.yaml
```

Aguarde a inicialização:

```bash
kubectl rollout status deployment/frontend \
  -n guess-game \
  --timeout=180s
```

## 7. Verificar a implantação completa

Execute:

```bash
kubectl get all -n guess-game
```

Verifique também o armazenamento:

```bash
kubectl get pvc -n guess-game
```

Verifique o HPA:

```bash
kubectl get hpa -n guess-game
```

O estado esperado após a implantação é:

| Recurso | Estado esperado |
|---|---|
| Backend | 2 pods Running |
| Frontend | 1 pod Running |
| PostgreSQL | 1 pod Running |
| PVC PostgreSQL | Bound |
| HPA | Ativo, mínimo 2 e máximo 5 |
| Services | Criados |

A primeira inicialização pode levar alguns minutos devido ao download das imagens.

## 8. Acessar a aplicação

O frontend utiliza um Service do tipo ClusterIP.

Para acessar a aplicação localmente, utilize o port-forward:

```bash
kubectl port-forward \
  -n guess-game \
  svc/frontend-service \
  3000:3000
```

Abra o navegador:

```text
http://localhost:3000
```

Mantenha o terminal do port-forward aberto enquanto estiver utilizando a aplicação.

O NGINX serve o frontend React e encaminha as requisições da API para o Service do backend.

## 9. Verificar a comunicação com o backend

Consulte os logs:

```bash
kubectl logs deployment/backend -n guess-game
```

Consulte o endpoint de saúde:

```bash
kubectl port-forward \
  -n guess-game \
  svc/backend-service \
  5000:5000
```

Em outro terminal:

```bash
curl http://localhost:5000/health
```

Resposta esperada:

```json
{
  "status": "ok"
}
```

## 10. Verificar a persistência do PostgreSQL

O PostgreSQL utiliza um StatefulSet e um PersistentVolumeClaim de 1 GiB.

Confira:

```bash
kubectl get statefulset -n guess-game
kubectl get pvc -n guess-game
kubectl get pv
```

O volume é provisionado pela StorageClass `local-path` do K3d.

A persistência permite que os dados permaneçam disponíveis após a recriação do pod, desde que o PVC e o cluster sejam preservados.

**Atenção:** excluir o cluster K3d ou o PVC pode ocasionar perda dos dados armazenados nesse ambiente local.

## 11. Testar o escalonamento automático (HPA)

O HPA monitora a utilização de CPU dos pods do backend.

Para acompanhar a escalabilidade:

```bash
kubectl get hpa -n guess-game -w
```

Em outro terminal, consulte o consumo:

```bash
kubectl top pods -n guess-game
```

Quando a utilização de CPU ultrapassar a meta configurada, o Kubernetes poderá aumentar automaticamente a quantidade de réplicas do backend.

Configuração:

```text
Minimum replicas: 2
Maximum replicas: 5
Target CPU utilization: 60%
```

Durante a validação do projeto, foi observado o seguinte comportamento:

```text
Backend: 2 réplicas
        |
        | Aumento de utilização de CPU
        v
Backend: 4 réplicas
        |
        v
Backend: 5 réplicas
```

Após a remoção da carga artificial, o consumo de CPU voltou ao normal. A redução automática pode levar alguns minutos devido à janela de estabilização do Kubernetes.

O teste realizado confirmou o escalonamento de 2 para 5 réplicas no K3d.

## 12. Comandos úteis para administração

### Visualizar os recursos

```bash
kubectl get pods -n guess-game
kubectl get deployments -n guess-game
kubectl get services -n guess-game
kubectl get hpa -n guess-game
kubectl get pvc -n guess-game
```

### Consultar logs

Backend:

```bash
kubectl logs deployment/backend -n guess-game
```

Frontend:

```bash
kubectl logs deployment/frontend -n guess-game
```

PostgreSQL:

```bash
kubectl logs postgres-0 -n guess-game
```

### Descrever um pod

```bash
kubectl describe pod <NOME_DO_POD> -n guess-game
```

### Reiniciar o backend

```bash
kubectl rollout restart deployment/backend -n guess-game
```

### Acompanhar o HPA

```bash
kubectl get hpa -n guess-game -w
```

## 13. Remover o ambiente

Para remover todos os recursos da aplicação:

```bash
kubectl delete namespace guess-game
```

Para excluir o cluster K3d:

```bash
k3d cluster delete guessgame
```

**Importante:** a exclusão do namespace e do cluster pode remover os recursos de armazenamento e os dados persistidos. Execute esses comandos somente quando desejar descartar o ambiente.

## 14. Considerações finais

O projeto demonstra a implantação de uma aplicação distribuída em Kubernetes, com separação entre frontend, backend e banco de dados.

Foram implementados:

- Containerização do frontend e backend.
- Publicação das imagens no Docker Hub.
- Implantação por meio de manifestos Kubernetes.
- Comunicação interna entre os serviços.
- Persistência de dados utilizando PostgreSQL e PVC.
- Monitoramento de recursos com Metrics Server.
- Escalabilidade horizontal do backend com HPA.

A solução foi executada e validada em ambiente K3d, incluindo o funcionamento da aplicação, a persistência do PostgreSQL e o escalonamento automático do backend.

