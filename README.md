# 🚀 Ultimate DevOps Project — OpenTelemetry Astronomy Shop on AWS EKS

An end-to-end cloud-native DevOps implementation of the **OpenTelemetry Demo (Astronomy Shop)** — a microservice-based distributed e-commerce application deployed on **AWS EKS** using **Terraform**, **GitHub Actions CI/CD**, **ArgoCD (GitOps)**, and full **OpenTelemetry observability**.

> 🎓 This project was inspired by and forked from [iam-veeramalla/ultimate-devops-project-demo](https://github.com/iam-veeramalla/ultimate-devops-project-demo), which itself is a fork of the official [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo). 

---

## 🏗️ Architecture

The application follows a **microservices architecture** with the following key components:
![Architecture Diagram](./docs/architecture.png.png)

Internet → Frontend Proxy (Kong) → Frontend → {Checkout, Cart, Currency, Product Catalog, Recommendation, Shipping, Email, Fraud Detection, Ad, Image Provider, Kafka, Accounting, Payment, Quote, Flagd, Chatbot, Agent, MCP, Load Generator}


Each microservice communicates via **HTTP** or **gRPC**, with **Kafka** handling asynchronous messaging and **OpenTelemetry** providing end-to-end observability.

## 📖 About This Project

This project demonstrates a **real-world microservices architecture** with complete observability, automated infrastructure provisioning, CI/CD pipelines, and GitOps-based deployment. It showcases mastery of modern DevOps practices, cloud infrastructure, and observability tooling.

### 🎯 Objectives

- Containerize and deploy a polyglot microservices-based e-commerce application
- Automate infrastructure provisioning using IaC (Terraform)
- Implement CI/CD pipelines with GitHub Actions
- Deploy and manage applications using GitOps (ArgoCD)
- Enable distributed tracing, metrics, and logging with OpenTelemetry
- Expose the application via a custom domain using AWS Route53 & ALB

---
### Containerization & Local Development
- Containerized all microservices using Docker
- Created multi-service `docker-compose.yml` for local development and testing
- Built and ran the complete application locally using Docker Compose
- Verified all services and inter-service communication locally

## 🛠️ Tech Stack

| Category | Tools & Technologies |
|---|---|
| **Cloud Provider** | AWS (EKS, EC2, VPC, IAM, Route53, ALB) |
| **Containerization** | Docker, Docker Hub |
| **Orchestration** | Kubernetes (EKS) |
| **Infrastructure as Code** | Terraform (modular approach) |
| **CI/CD** | GitHub Actions |
| **GitOps** | ArgoCD |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Jaeger |
| **Ingress / Load Balancing** | AWS Load Balancer Controller, ALB Ingress |
| **DNS** | AWS Route53 (custom domain) |
| **Microservices Languages** | Go, Java, Python, TypeScript, .NET, PHP, Ruby, Kotlin, Rust, C++, Elixir, Java, JavaScript |

## 📂 Project Structure

```text
project-01/
│
├── 📁 src/                        # Source code for all microservices
│   ├── product-catalog/           # Go — Product Catalog Service
│   ├── ad/                        # Java — Ad Service
│   ├── recommendation/            # Python — Recommendation Service
│   └── ...                        # Other services (checkout, cart, currency, etc.)
│
├── 📁 kubernetes/                 # Kubernetes manifests per service
│   ├── accounting/                # deploy.yaml + svc.yaml
│   ├── ad/
│   ├── cart/
│   ├── checkout/
│   ├── currency/
│   ├── email/
│   ├── flagd/
│   ├── fraud-detection/
│   ├── frontend/
│   ├── frontend-proxy/            # deploy.yaml + svc.yaml + ingress.yaml
│   ├── grafana/
│   ├── image-provider/
│   ├── jaeger/
│   ├── kafka/
│   ├── load-generator/
│   ├── payment/
│   ├── productcatalog/
│   ├── quote/
│   ├── recommendation/
│   ├── shipping/
│   └── valkey/
│
├── 📁 Terraform EKS + VPC/        # Infrastructure as Code (Terraform)
│   ├── modules/
│   │   ├── EKS/                   # main.tf / outputs.tf / variables.tf
│   │   └── vpc/                   # main.tf / outputs.tf / variables.tf
│   ├── backend/                   # S3 remote state backend config
│   ├── main.tf                    # Root module entry point
│   ├── outputs.tf
│   ├── variables.tf
│   └── terraform.tfstate          # State file (local or S3-backed)
│
├── 📁 .github/workflows/
│   └── ci.yaml                    # GitHub Actions CI pipeline
│
├── 📁 docs/screenshots/           # Architecture diagrams & screenshots
│   ├── grafana/
│   └── jaeger/
│
├── 📄 docker-compose.yml          # Local dev environment
├── 📄 Makefile                    # Common commands
├── 📄 README.md                   # Project documentation
├── 📄 LICENSE                     # Apache 2.0
└── 📄 .env                        # Environment variables
```

## 🚦 What I Built

### 1. AWS Infrastructure Setup
- Created **IAM user** with least-privilege permissions for EKS, EC2, VPC, ALB, and Route53
- Provisioned an **EC2 instance** as the build/deployment server

### 2. Toolchain Installation
- Installed and configured **Docker**, **Kubernetes (kubectl)**, and **Terraform** on the EC2 instance

### 3. Microservices Selection & Containerization
Selected and containerized **3 core microservices**:

| Microservice | Language | Docker Image |
|---|---|---|
| **Product Catalog** | Go (Golang) | `arijit094/product-catalog` |
| **Ad Service** | Java | `arijit094/ad` |
| **Recommendation** | Python | `arijit094/recommendation` |

Images pushed to **Docker Hub Registry**

### 4. Infrastructure as Code (Terraform)
Built modular Terraform code to provision:
- **VPC** with public and private subnets
- **EKS Cluster** with managed node groups
- **IAM Roles & Policies** for cluster and node access
- **AWS Load Balancer Controller** for ALB provisioning

### 5. Kubernetes Deployment
- Created **ServiceAccounts**, **Deployments**, and **Services** for each microservice
- Configured **Ingress Controller** (ALB) with **Ingress resources**
- Mapped a **custom domain** via **AWS Route53** for public access
- Application accessible via browser using the custom domain

### 6. CI/CD Pipeline (GitHub Actions)
Implemented an automated CI pipeline for the **Product Catalog Service**:

Code Push → PR → Build → Unit Tests → Code Quality (golangci-lint) → Docker Build & Push → Update K8s Manifest → Auto Commit & Push


### 7. GitOps Deployment (ArgoCD)
- Installed and configured **ArgoCD** on the EKS cluster
- Connected ArgoCD to the GitHub repository
- Applications auto-synchronize on manifest changes

---

## 🔧 CI Pipeline Details

### GitHub Actions — Product Catalog Service

```yaml
jobs:
  build          → Compile Go binary
  unit-tests     → Run Go test suite
  code-quality   → golangci-lint static analysis
  docker         → Build & push Docker image to registry
  updatek8s      → Update image tag in k8s deploy.yaml & auto-push
The pipeline ensures every merge to main triggers a build, test, quality check, containerization, and Kubernetes manifest update — enabling seamless deployment.












