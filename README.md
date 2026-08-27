# Kubernetes Task Manager Lab 🚀

Este repositório contém a infraestrutura como código (YAML) e os scripts necessários para fazer o deploy de uma aplicação web Fullstack (Task Manager) e um banco de dados PostgreSQL em um cluster Kubernetes local utilizando o **k3d**.

## 📌 Arquitetura do Projeto

- **Aplicação:** Next.js (Node.js) exposta via `NodePort` (Porta 30000).
- **Banco de Dados:** PostgreSQL 15, rodando internamente no cluster sem exposição externa (ClusterIP).
- **Gerenciamento de Configuração:** Uso de `ConfigMap` e `Secret` para injeção de variáveis de ambiente.
- **Cluster:** Cluster local leve rodando com `k3d` (Kubernetes in Docker).

## 📂 Estrutura de Diretórios

```
.
├── k8s/
│   ├── app/
│   │   ├── app-configmap.yaml
│   │   ├── app-deployment.yaml
│   │   └── app-service.yaml
│   └── db/
│       ├── postgres-deployment.yaml
│       ├── postgres-secret.yaml
│       └── postgres-service.yaml
└── task-manager/        # Código-fonte da aplicação
```

## 🛠️ Pré-requisitos

Para rodar este laboratório, você precisará ter instalado na sua máquina:
- [Docker](https://docs.docker.com/get-docker/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [k3d](https://k3d.io/)

## 🚀 Passo a Passo para Execução

### 1. Criar o Cluster Kubernetes
Crie um cluster local chamado `task-manager-cluster` e mapeie a porta 30000 para acessar a aplicação:
```powershell
k3d cluster create task-manager-cluster -p "30000:30000@loadbalancer"
```

### 2. Construir a Imagem da Aplicação Localmente
Navegue até a pasta da aplicação e faça o build da imagem Docker:
```powershell
cd task-manager
docker build -t task-manager:local .
```

### 3. Importar a Imagem para o Cluster k3d
Para que o Kubernetes consiga puxar a imagem local sem precisar de um Registry externo:
```powershell
k3d image import task-manager:local -c task-manager-cluster
```

### 4. Fazer o Deploy dos Manifestos (YAML)
Volte para a raiz do projeto e aplique todos os arquivos da pasta `k8s/`:
```powershell
cd ..
kubectl apply -R -f k8s/
```

### 5. Verificar os Recursos
Verifique se os pods e serviços estão rodando corretamente:
```powershell
kubectl get pods
kubectl get svc
```

### 6. Escalar a Aplicação
Demonstre escalabilidade alterando o número de réplicas do Deployment:
```powershell
kubectl scale deployment task-manager --replicas=5
kubectl get pods -l app=task-manager
```

## 🧹 Limpeza (Tear Down)
Para remover todos os recursos criados e parar o cluster:
```powershell
# Deletar os recursos do Kubernetes
kubectl delete -R -f k8s/

# Parar o cluster
k3d cluster stop task-manager-cluster

# Deletar o cluster
k3d cluster delete task-manager-cluster
```
