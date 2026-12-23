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
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-configmap.yaml
│   ├── 02-secret.yaml
│   ├── kustomization.yaml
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
git clone https://github.com/marciliopaz/guessgasme-kubernetes.git
```

Entre no diretório:

```bash
cd guessgasme-kubernetes
```

Confira os arquivos:

```bash
ls -la
ls -la k8s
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

Selecione explicitamente o contexto antes de implantar:

```bash
kubectl config use-context k3d-guessgame
```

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

Na raiz do projeto, todos os manifestos podem ser aplicados por Kustomize:

```bash
kubectl apply -k k8s/
```

O diretório `k8s/` contém todos os objetos da aplicação.

Após aplicar os manifestos, aguarde os workloads:

```bash
kubectl rollout status statefulset/postgres -n guess-game --timeout=180s
kubectl rollout status deployment/backend -n guess-game --timeout=180s
kubectl rollout status deployment/frontend -n guess-game --timeout=180s
kubectl wait pod -n guess-game --for=condition=Ready --timeout=180s --all
```

A implantação completa também pode ser aplicada usando os arquivos individuais, na seguinte ordem:

### 6.1. Namespace

```bash
kubectl apply -f k8s/00-namespace.yaml
```

O projeto será implantado no namespace:

```text
guess-game
```

### 6.2. ConfigMap e Secret

```bash
kubectl apply -f k8s/01-configmap.yaml
kubectl apply -f k8s/02-secret.yaml
```

O ConfigMap centraliza as configurações de conexão com o PostgreSQL.

O Secret disponibiliza as credenciais do banco de dados aos containers.

**Observação de segurança:** o Secret fornecido utiliza a senha demonstrativa `secretpass`, adequada apenas para este ambiente acadêmico. Em ambientes reais, utilize uma senha forte e não versionada no repositório.

### 6.3. Banco de dados PostgreSQL

Implante os serviços:

```bash
kubectl apply -f k8s/database/postgres-service.yaml
```

Implante o StatefulSet:

```bash
kubectl apply -f k8s/database/postgres-statefulset.yaml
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
kubectl apply -f k8s/backend/backend-deployment.yaml
```

Implante o Service:

```bash
kubectl apply -f k8s/backend/backend-service.yaml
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
kubectl apply -f k8s/backend/backend-hpa.yaml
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
kubectl apply -f k8s/frontend/frontend-deployment.yaml
```

Implante o Service:

```bash
kubectl apply -f k8s/frontend/frontend-service.yaml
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

### Validação realizada

Na validação final, o contexto era `k3d-guessgame`, o `postgres-0` estava `1/1 Running` sem reinicializações recentes e o PVC `postgres-data-postgres-0` estava `Bound` com 1 GiB.

Foi criado um registro descartável pela API para confirmar a persistência:

```bash
curl -X POST http://localhost:5000/create \
  -H "Content-Type: application/json" \
  -d '{"password":"persist-check-20261223"}'
```

O registro criado recebeu o identificador `imhHo35I`. Uma consulta somente de leitura no PostgreSQL confirmou o registro na tabela `game`, e o endpoint `/guess/imhHo35I` respondeu `{"result":"Correct"}`.

O teste comprova que o registro criado após a recriação do Pod permanece armazenado no banco associado ao PVC. Não foi removido nem recriado o PVC.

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

Após aplicar os manifestos, aguarde as métricas:

```bash
kubectl get hpa -n guess-game
kubectl top pods -n guess-game
```

O campo `TARGETS` do HPA deve apresentar uma utilização de CPU válida, no formato `valor%/60%`. Enquanto o Metrics Server não estiver pronto, aguarde novamente a coleta das métricas.

Na validação reproduzível realizada via `kubectl apply -k k8s/`, o HPA recebeu métricas válidas e o número de réplicas do backend chegou a 5. Neste estado, a métrica observada foi `cpu: 149%/60%`. Todas as réplicas disponíveis ficaram `Running` e `Ready`.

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

## 12.1 Troubleshooting

### PostgreSQL falha nas probes de saúde

**Sintoma:** o Pod `postgres-0` pode reiniciar ou permanecer indisponível mesmo com o container PostgreSQL em inicialização.

**Diagnóstico:** a validação de saúde não exige que o usuário da conexão seja o usuário da aplicação. Para confirmar o banco e o servidor local, o manifesto utiliza `pg_isready -U postgres -d postgres`.

**Correção aplicada no manifesto versionado:**

- Probe de inicialização (`startupProbe`) com tolerância adequada ao tempo de inicialização.
- Readiness probe e liveness probe com timeout e limite de falhas definidos.
- Volume persistente mantido pelo PVC `postgres-data-postgres-0`.

**Validação:** na verificação final, `postgres-0` estava `1/1 Running`, com reinícios zero, e o PVC estava `Bound`.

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

