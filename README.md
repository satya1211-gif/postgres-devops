# postgres-devops

A containerized **Spring Boot** and **PostgreSQL** application deployed locally on **Minikube / Kubernetes** using custom YAML manifests.

## What's Inside
- **Application Layer:** Spring Boot backend connected to PostgreSQL
- **Database Layer:** Containerized PostgreSQL instance
- **Orchestration:** Custom Kubernetes deployment and service YAML manifests targeting Minikube

## Tech Stack
- **Backend:** Java, Spring Boot
- **Database:** PostgreSQL
- **Containerization & Orchestration:** Docker, Kubernetes, Minikube

## Quick Start (Minikube)
```bash
# 1. Start Minikube
minikube start

# 2. Apply your Kubernetes manifests
kubectl apply -f k8s/

# 3. Check pod and service status
kubectl get pods
kubectl get svc
