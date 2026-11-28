# 🚀 Ultimate DevOps Project — OpenTelemetry Astronomy Shop on AWS EKS

An end-to-end cloud-native DevOps implementation of the **OpenTelemetry Demo (Astronomy Shop)** — a microservice-based distributed e-commerce application deployed on **AWS EKS** using **Terraform**, **GitHub Actions CI/CD**, **ArgoCD (GitOps)**, and full **OpenTelemetry observability**.

> 🎓 This project was inspired by and forked from [iam-veeramalla/ultimate-devops-project-demo](https://github.com/iam-veeramalla/ultimate-devops-project-demo), which itself is a fork of the official [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo). 

---

## Architecture

![Architecture Diagram](./docs/architecture.png.png)

# 🚀 Ultimate DevOps Project — OpenTelemetry Astronomy Shop on AWS EKS

An end-to-end cloud-native DevOps implementation of the **OpenTelemetry Demo (Astronomy Shop)** — a microservice-based distributed e-commerce application deployed on **AWS EKS** using **Terraform**, **GitHub Actions CI/CD**, **ArgoCD (GitOps)**, and full **OpenTelemetry observability**.

> 🎓 This project was inspired by and forked from [iam-veeramalla/ultimate-devops-project-demo](https://github.com/iam-veeramalla/ultimate-devops-project-demo), which itself is a fork of the official [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo).

---
### Containerization & Local Development
- Containerized all microservices using Docker
- Created multi-service `docker-compose.yml` for local development and testing
- Built and ran the complete application locally using Docker Compose
- Verified all services and inter-service communication locally

### Kubernetes
- Wrote production-ready Kubernetes manifests:
  - Deployments (with resource requests/limits and high availability)
  - Services
  - Ingress resources
  - PersistentVolumes and PersistentVolumeClaims
  - StorageClass
- Installed and configured AWS Load Balancer Controller
- Deployed the entire application on EKS
- Verified all pods, services, and networking

### Networking & Domain
- Configured custom domain
- Set up Route53 records pointing to the EKS Ingress
- Configured Ingress with the custom domain

### GitOps & CI/CD
- Installed and configured ArgoCD
- Converted the project into a full GitOps model
- Deployed the entire application using ArgoCD
- Implemented a CI pipeline using GitHub Actions for microservices
- Built a complete end-to-end CI/CD pipeline (GitHub Actions → ArgoCD)

### Observability
- Fully instrumented the application with **OpenTelemetry**
- Deployed and configured:
  - OpenTelemetry Collector
  - Prometheus
  - Grafana
  - Jaeger
- Created dashboards and verified distributed tracing, metrics, and logs
  
## Tech Stack

| Category                   | Technologies                                      |
|----------------------------|---------------------------------------------------|
| **Cloud Provider**         | AWS (EKS, EC2, IAM, VPC, Route53, S3, DynamoDB)   |
| **Infrastructure as Code** | Terraform                                         |
| **Containerization**       | Docker, Docker Compose                            |
| **Orchestration**          | Kubernetes (EKS)                                  |
| **Ingress**                | AWS Load Balancer Controller                      |
| **GitOps**                 | ArgoCD                                            |
| **CI/CD**                  | GitHub Actions                                    |
| **Observability**          | OpenTelemetry, Prometheus, Grafana, Jaeger        |

## End-to-End Flow Diagram


  Developer → GitHub → GitHub Actions (CI) → ArgoCD (GitOps) → EKS Cluster 
  
                            ↓
                            
                 Terraform (Infrastructure)
                 
                            ↓
                            
           VPC + EKS + IAM + Route53 + Ingress
           
                            ↓
                            
          Microservices + Observability Stack
       (OpenTelemetry → Prometheus + Grafana + Jaeger)



## Deployment Guide

This section explains how to deploy the complete project from scratch.

### 1. Prerequisites

Make sure you have the following tools installed:

- AWS CLI (configured with appropriate credentials)
- Terraform >= 1.5
- kubectl
- Docker & Docker Compose
- Helm
- Git

### 2. Clone the Repository


git clone https://github.com/Arijit094/cloud-native-devops-project.git
cd cloud-native-devops-project

### 3. Local Development (Docker Compose)
Spin up the local containerized environment to test changes locally:

  # Build and start services in detached mode
  docker compose up -d --build
  # To stop and remove local containers:
  docker compose down
  
### 4. Infrastructure Provisioning with Terraform
Navigate to the Terraform directory to provision the required cloud infrastructure:

  cd terraform
  # Initialize directory and plugins
  terraform init
  
  # Review execution plan
  terraform plan
  
  # Apply infrastructure changes
  terraform apply
  
  - Once provisioning is complete, update your local kubeconfig to connect to your EKS cluster:
aws eks update-kubeconfig --region <your-region> --name <your-cluster-name>












