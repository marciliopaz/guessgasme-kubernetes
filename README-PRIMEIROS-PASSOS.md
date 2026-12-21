# Guess Game - Kubernetes: primeiros arquivos

Este pacote cria a primeira versão dos manifests Kubernetes para o projeto
`marciliopaz/atividade1guessgame`.

## Antes de aplicar

1. Substitua `SEU_USUARIO_DOCKERHUB` nos dois arquivos:
   - `kubernetes/backend/backend-deployment.yaml`
   - `kubernetes/frontend/frontend-deployment.yaml`
2. A senha `secretpass` foi mantida igual à configuração Docker Compose atual,
   apenas para facilitar a migração inicial. Troque-a antes de publicar um
   ambiente real e mantenha o mesmo valor nos dois campos do Secret.
3. Confirme que o cluster k3d possui uma StorageClass padrão. O PVC do Postgres
   depende dela.
4. Confirme que o Metrics Server está instalado para o HPA funcionar.

## Ajuste do NGINX

O arquivo `frontend/nginx.kubernetes.conf` substitui o upstream antigo
`backend1`/`backend2` por `backend-service`. No Kubernetes, o Service distribui
as requisições entre os Pods do Deployment backend. Copie esse arquivo para
`frontend/nginx.conf` antes de reconstruir a imagem frontend, ou ajuste o
Dockerfile para copiar `nginx.kubernetes.conf`.

O `proxy_pass http://backend/;` remove o prefixo `/api/`, encaminhando as
requisições para as rotas Flask existentes `/create` e `/guess/<game_id>`.

## Aplicação (depois de publicar as imagens)

A partir da raiz do repositório:

```bash
kubectl apply -f kubernetes/00-namespace.yaml
kubectl apply -f kubernetes/01-configmap.yaml
kubectl apply -f kubernetes/02-secret.yaml
kubectl apply -f kubernetes/database/
kubectl apply -f kubernetes/backend/
kubectl apply -f kubernetes/frontend/
```

Acompanhar os Pods:

```bash
kubectl get pods -n guess-game -w
```

Acessar o frontend sem depender de NodePort ou de configuração de portas do k3d:

```bash
kubectl port-forward -n guess-game svc/frontend-service 3000:3000
```

Abra `http://localhost:3000`.

## Verificações

```bash
kubectl get all -n guess-game
kubectl get pvc -n guess-game
kubectl get hpa -n guess-game
kubectl top pods -n guess-game
```

O HPA só exibirá métricas de CPU quando o Metrics Server estiver funcionando
e os Pods do backend tiverem `resources.requests.cpu` definidos.

## Importante

Estes arquivos são a base inicial. Não aplique ainda antes de publicar as imagens
e verificar o cluster. O Postgres usa StatefulSet e volumeClaimTemplates para
persistência; não remova o PVC se quiser preservar os dados.
