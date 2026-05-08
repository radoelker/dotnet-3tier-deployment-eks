# dotnet-3tier-deployment-eks

This guide provides instructions for deploying the 3-tier application using Docker Compose for local development and Kubernetes (EKS) for production deployment.

## Prerequisites

- Docker and Docker Compose installed for local deployment
- Kubernetes cluster AWS EKS (or local cluster like Minikube) for Kubernetes deployment
- kubectl configured to access your Kubernetes cluster
- AWS EBS CSI Driver installed in your Kubernetes cluster (for PostgreSQL persistent storage)
- AWS LBC (loadbalancer) and external-dns are installed in cluster
- existing AWS HostZone (here ironlabs.online)

## Local Development with Docker Compose

The application consists of three services:
- **Database**: PostgreSQL 18.3
- **API**: ASP.NET Core Web API
- **UI**: Static web application

### Quick Start

1. Clone the repository and navigate to the project directory.

2. Start the application:
   ```bash
   docker-compose up -d
   ```

3. The services will be available at:
   - API: http://localhost:5000
   - UI: http://localhost:8085
   - Database: localhost:5432 (internal only)

### Docker Compose Commands

- **Start services**: `docker-compose up -d`
- **Stop services**: `docker-compose down`
- **View logs**: `docker-compose logs -f [service_name]`
- **Rebuild and restart**: `docker-compose up --build -d`

### Service Details

- **db**: PostgreSQL database with health check
- **api**: Depends on database health check
- **ui**: Depends on API service

Data is persisted in a Docker volume named `postgres_data`.

## Kubernetes Deployment

The Kubernetes manifests are located in the `k8s/` directory and include deployments for all three tiers plus ingress configuration.

### Deployment Steps

1. Ensure you have access to a Kubernetes cluster with the AWS EBS CSI Driver installed.

2. Apply the Kubernetes manifests in order:
   ```bash
   kubectl apply -f k8s/postgres-deployment.yaml
   kubectl apply -f k8s/api-deployment.yaml
   kubectl apply -f k8s/ui-deployment.yaml
   kubectl apply -f k8s/ui-ingress.yaml
   ```

3. Verify deployments:
   ```bash
   kubectl get pods
   kubectl get services
   kubectl get ingress
   ```

### Kubernetes Resources

- **postgres-deployment.yaml**: PostgreSQL deployment with persistent volume claim (5Gi gp2 storage)
- **api-deployment.yaml**: API deployment with 3 replicas, ClusterIP service
- **ui-deployment.yaml**: UI deployment with 1 replica, ClusterIP service
- **ui-ingress.yaml**: ALB ingress configured for `rainer.ironlabs.online`

### Accessing the Application

Once deployed, the UI will be accessible via the ingress hostname: `http://rainer.ironlabs.online`

### Scaling

- API can be scaled by updating the replica count in `api-deployment.yaml`
- UI is currently set to 1 replica but can be scaled if needed

### Cleanup

To remove all resources:
```bash
kubectl delete -f k8s/
```

## Application Description

*(To be added in a future update)*