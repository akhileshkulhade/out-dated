
# DevOps Kubernetes Setup with Jenkins, PostgreSQL, Grafana & Traefik

## Objective

Enterprise-style Kubernetes setup using Minikube:

- Jenkins (HA + dynamic agents)
- PostgreSQL (Helm + PVC + Secret)
- Grafana (Helm + Terraform dashboard)
- Traefik LoadBalancer + Ingress (no port-forward)
- DSL job inserts timestamp into database every 5 mins

## Namespace
All resources are deployed in a **single namespace: devops**.

## Access

- Jenkins: http://jenkins.local  
- Grafana: http://grafana.local  
- Traefik Dashboard: http://traefik.local

## Deployment
```bash
# Install
bash deploy.sh install

# Uninstall
bash deploy.sh uninstall


---

### 2️⃣ `deploy.sh` (Install / Uninstall Script)

```bash
#!/bin/bash

ACTION=$1

if [ "$ACTION" == "install" ]; then
    # Start Minikube
    minikube start --driver=docker --cpus=4 --memory=7000
    minikube addons enable metrics-server

    # Create Namespace
    kubectl create namespace devops

    # Helm Repos
    helm repo add bitnami https://charts.bitnami.com/bitnami
    helm repo add jenkins https://charts.jenkins.io
    helm repo add grafana https://grafana.github.io/helm-charts
    helm repo add traefik https://helm.traefik.io/traefik
    helm repo update

    # PostgreSQL
    kubectl create secret generic postgres-secret \
      -n devops \
      --from-literal=POSTGRES_USER=jenkins \
      --from-literal=POSTGRES_PASSWORD=jenkins123 \
      --from-literal=POSTGRES_DB=jobsdb

    helm install postgres bitnami/postgresql \
      -n devops \
      --set auth.existingSecret=postgres-secret \
      --set persistence.enabled=true \
      --set persistence.size=5Gi

    # Jenkins
    helm install jenkins jenkins/jenkins \
      -n devops \
      -f helm-charts/jenkins-values.yaml

    # Grafana
    helm install grafana grafana/grafana \
      -n devops \
      -f helm-charts/grafana-values.yaml

    # Traefik
    kubectl create namespace traefik
    helm install traefik traefik/traefik \
      -n traefik \
      --set service.type=LoadBalancer

    # Apply Ingress
    kubectl apply -f k8s/devops-ingress.yaml

elif [ "$ACTION" == "uninstall" ]; then
    helm uninstall jenkins -n devops
    helm uninstall postgres -n devops
    helm uninstall grafana -n devops
    helm uninstall traefik -n traefik
    kubectl delete namespace devops
    kubectl delete namespace traefik
    minikube delete
fi
