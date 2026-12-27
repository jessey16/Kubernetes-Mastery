# Kubernetes Mastery Application Architecture

## Application Architecture
USER -> React + Vite (Frontend) -> Python + FastAPI (Backend) -> PostgreSQL

## Current State
- Namespace: kubernetes-mastery
- Database endpoint: postgresql:5432
- Resources: deployment/postgresql, pod/postgresql-*, service/postgresql, secret/postgresql-secret, pvc/postgresql-pvc -> pv/postgresql-pv
- Frontend-to-backend and backend-to-PostgreSQL connections are not wired up yet.

## Evolution
Local Development -> Docker -> Self-Managed Kubernetes -> Helm / Kustomize -> GitHub Actions -> Amazon ECR -> Argo CD -> Amazon EKS -> Amazon RDS PostgreSQL