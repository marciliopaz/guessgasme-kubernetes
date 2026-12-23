---
marp: true
theme: default
paginate: true
title: Validação Final - Guess Game no Kubernetes
---

# Validação Final do Guess Game
## Kubernetes com K3d

Evidências coletadas em ambiente local

Data: 23/12/2026

---

# Objetivo da validação

- Confirmar o funcionamento da infraestrutura Kubernetes
- Validar a persistência do PostgreSQL
- Verificar o estado do HPA
- Registrar limites e pendências da execução
- Atualizar a documentação com resultados observáveis

---

# Ambiente validado

| Recurso | Evidência |
|---|---|
| Contexto | `k3d-guessgame` |
| Nós | 2 nós `Ready` |
| Namespace | `guess-game` |
| Backend | 2 réplicas disponíveis |
| Frontend | 1 réplica disponível |
| PostgreSQL | `postgres-0` em `1/1 Running` |
| PVC | `postgres-data-postgres-0` com estado `Bound` |

---

# Evidência: recursos Kubernetes

```text
CONTEXT  k3d-guessgame

NODES
k3d-guessgame-agent-0     Ready
k3d-guessgame-server-0    Ready

PODS
backend-...     2/2 Running
frontend-...    1/1 Running
postgres-0      1/1 Running

PVC
postgres-data-postgres-0 Bound 1Gi
```

---

# Backend validado

Port-forward local utilizado:

```powershell
kubectl port-forward -n guess-game svc/backend-service 5000:5000
```

Endpoint consultado:

```powershell
Invoke-RestMethod http://127.0.0.1:5000/health
```

Resultado observado:

```json
{"status":"ok"}
```

---

# Evidência de persistência

Registro descartável criado pela API:

```json
{"game_id":"imhHo35I"}
```

Os dados do registro foram armazenados na tabela `game` do PostgreSQL.

O registro foi consultado pela API:

```json
{"result":"Correct"}
```

---

# Consulta direta no PostgreSQL

Comando utilizado:

```powershell
kubectl exec -n guess-game postgres-0 -- `
  psql -U postgres -d postgres `
  -c "SELECT game_id, password, attempts FROM game;"
```

Resultado relevante:

```text
game_id  | password             | attempts
imhHo35I | cGVyc...MjIyMw==     | 0
```

---

# Estado do HPA

Configuração validada:

| Parâmetro | Valor |
|---|---:|
| Métrica | CPU |
| Meta | 60% |
| Mínimo | 2 réplicas |
| Máximo | 5 réplicas |
| Estado observado | `cpu: 7%/60%` |
| Réplicas atuais | 2 |

Na validação reproduzível, o HPA observou `cpu: 149%/60%` e escalou o backend para 5 réplicas. Todas ficaram disponíveis.

O Metrics Server fornecia métricas válidas ao HPA.

---

# Teste de carga

- Carga local limitada ao cluster
- Endpoint utilizado: `/health`
- Ferramenta: 8 processos locais de PowerShell
- Duração: 90 segundos
- Nenhuma operação criou novos registros no PostgreSQL
- Nenhuma réplica foi alterada manualmente
- Nenhuma meta do HPA foi modificada

Histórico anterior dos eventos registra escalonamento automático de 2 para 5 réplicas.

---

# Limitação da validação atual

Durante a execução:

- A API por port-forward continuou respondendo.
- Uma instabilidade temporária apresentou timeout de TLS ao acessar a API do Kubernetes.
- Impediu a coleta contínua do pico atual de réplicas.
- Impediu a aplicação da startup probe no cluster.

Por isso, o pico atual não é apresentado como evidência confirmada.

O histórico anterior permanece registrado nos eventos do HPA.

---

# Correção aplicada ao PostgreSQL

Manifesto versionado atualizado:

- Adicionada `startupProbe`
- Readiness probe configurada
- Liveness probe configurada
- Timeouts definidos
- Limites de falhas definidos
- Persistência pelo PVC preservada

Arquivo:

`k8s/database/postgres-statefulset.yaml`

---

# Arquivos modificados

- [README.md](../../README.md)
- [postgres-statefulset.yaml](../../k8s/database/postgres-statefulset.yaml)
- [Apresentação MARP](validacao-final-marp.md)

Diretório protegido:

`guess_game/` — nenhuma alteração

Nenhum commit ou push foi executado.

---

# Pendências acadêmicas

| Requisito | Situação |
|---|---|
| Cluster operacional | Atendido |
| Nós Ready | Atendido |
| Aplicação backend | Atendido |
| Aplicação frontend | Parcialmente verificado |
| PostgreSQL estável | Atendido |
| Persistência | Atendido |
| HPA recebendo métricas | Atendido |
| Escalonamento automático atual | Não verificado nesta execução |
| Imagens Docker Hub | Não verificado |

---

# Conclusão

O projeto apresentou estado operacional confirmado para:

- Nós Kubernetes
- Backend
- PostgreSQL
- PVC
- HPA com métricas válidas
- Persistência por registro consultado

A apresentação distingue evidências observadas de resultados históricos e limitações da execução.
