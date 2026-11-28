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

project-01/ ├── src/ # Microservice source code │ ├── product-catalog/ # Go │ ├── ad/ # Java │ ├── recommendation/ # Python │ └── ... # Other services ├── kubernetes/ # K8s manifests │ ├── accounting/ │ ├── ad/ │ ├── cart/ │ ├── checkout/ │ ├── currency/ │ ├── email/ │ ├── flagd/ │ ├── fraud-detection/ │ ├── frontend/ │ ├── frontend-proxy/ │ ├── grafana/ │ ├── image-provider/ │ ├── jaeger/ │ ├── kafka/ │ ├── load-generator/ │ ├── payment/ │ ├── productcatalog/ │ ├── quote/ │ ├── recommendation/ │ ├── shipping/ │ └── valkey/ ├── Terraform EKS + VPC/ # Terraform infrastructure │ ├── modules/ │ │ ├── EKS/ │ │ └── vpc/ │ ├── backend/ │ └── .terraform/ ├── docs/ │ └── screenshots/ # Architecture & setup screenshots └── .github/workflows/ └── ci.yaml # GitHub Actions CI pipelines
  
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












