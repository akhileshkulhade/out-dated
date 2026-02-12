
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
