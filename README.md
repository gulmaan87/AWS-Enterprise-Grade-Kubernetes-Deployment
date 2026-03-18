# 🚀 Enterprise-Grade Kubernetes Platform on AWS (GitOps)

## Overview
This project demonstrates a **production-ready Kubernetes platform** built on **AWS EKS**, following real-world **platform engineering** practices such as GitOps, progressive delivery, observability, and reliability-first design.

The goal of this project is not to deploy a single application, but to **design and operate a Kubernetes platform** the way modern engineering teams do in production.

---

## 🧩 Architecture Overview

Developer
|
| git commit
v
GitHub (GitOps Repository)
|
v
Argo CD
|
| sync
v
Kubernetes (AWS EKS)
├─ Helm Charts
├─ Argo Rollouts (Blue-Green)
├─ Prometheus
├─ Grafana
├─ Autoscaling & Self-Healing
└─ Secure, Declarative Workloads


### Design Principles
- Git as the **single source of truth**
- Declarative infrastructure & deployments
- Safe releases with instant rollback
- Metrics-driven visibility and confidence
- Cost-aware, reproducible clusters

---

## ✨ Key Features

- **GitOps-based deployments** using Argo CD  
- **Helm-based application packaging**
- **Blue-Green deployments** using Argo Rollouts
- **Manual promotion & instant rollback**
- **Full observability** with Prometheus & Grafana
- **Autoscaling and self-healing workloads**
- **Production-grade monitoring & metrics**

---

## 🔄 GitOps Deployment Flow

1. Developer pushes code or configuration to GitHub  
2. Argo CD detects changes and syncs desired state  
3. Helm renders Kubernetes manifests  
4. Argo Rollouts manages Blue-Green deployment  
5. Traffic switches only after manual approval  

This removes manual `kubectl` and enforces **consistent, auditable deployments**.

---

## 🔵 Progressive Delivery (Blue-Green)

The application uses **Blue-Green deployment strategy**:

- **Active service** handles production traffic
- **Preview service** runs the new version
- Traffic is promoted manually
- Rollback is instant and safe

### Argo CD Rollout View

<img width="1919" height="855" alt="Screenshot 2026-02-07 174907" src="https://github.com/user-attachments/assets/e2dcf3f6-ed1a-4a57-b9d8-4371da98b005" />

---

## 📊 Observability & Monitoring

The platform is fully observable using **Prometheus and Grafana**, providing deep visibility into:

- Node-level CPU, memory, disk, and network usage
- Kubernetes cluster health
- Deployment and pod status
- Resource utilization and capacity

### Node Metrics (Node Exporter)
<img width="1919" height="857" alt="Screenshot 2026-02-07 174220" src="https://github.com/user-attachments/assets/350ea29f-b0f8-422b-b8c4-25d1468a4c66" />


### Kubernetes Cluster Health
<img width="1919" height="859" alt="Screenshot 2026-02-07 174407" src="https://github.com/user-attachments/assets/9749c3f5-066b-4093-96cc-2d877409b21a" />


### Cluster Network & Resource Usage

<img width="1919" height="849" alt="Screenshot 2026-02-07 174438" src="https://github.com/user-attachments/assets/c805e3f7-846f-416d-8fa0-4d7bf5d03610" />

---

## 🔍 Prometheus Target Health

All platform components are actively scraped and healthy, ensuring reliable metrics collection.

<img width="1919" height="961" alt="Screenshot 2026-02-07 175337" src="https://github.com/user-attachments/assets/4dd3ecdd-9650-4d8d-9e4f-0c0cc526fb02" />


This confirms:
- Prometheus is correctly configured
- All services expose metrics
- Dashboards reflect real cluster state

---

## ⚙️ Autoscaling & Self-Healing

- Pods automatically restart on failure
- Resource requests and limits enforce stability
- Cluster capacity and usage are continuously monitored
- Kubernetes ensures high availability by design

---

## 🔐 Security & Best Practices

- No secrets committed to Git
- Declarative configuration only
- Namespace isolation
- Resource quotas and health probes
- Infrastructure treated as **ephemeral and reproducible**

---

## 🛠️ Tech Stack

- **Cloud:** AWS (EKS, EC2, IAM)
- **Container Orchestration:** Kubernetes
- **GitOps:** Argo CD
- **Progressive Delivery:** Argo Rollouts
- **Packaging:** Helm
- **Observability:** Prometheus, Grafana
- **Version Control:** GitHub

---

## ▶️ How to Run (High-Level)

1. Provision EKS cluster (eksctl / IaC)
2. Install Argo CD
3. Apply GitOps manifests
4. Push changes to GitHub
5. Argo CD automatically syncs the cluster

> The cluster is intentionally **reproducible and disposable** to control cost.

---

## ♻️ Rollback Strategy

- Manual promotion controls production traffic
- Instant rollback using Argo Rollouts
- No redeployment required

---

## 🎯 Why This Project Matters

This project focuses on **platform engineering**, not just application deployment.

It demonstrates:
- How real Kubernetes platforms are built
- How teams deploy safely at scale
- How observability supports release confidence
- How GitOps replaces manual operations

---


## 📎 Screenshots Included

- Argo CD application graph with Blue-Green rollout
- Node-level metrics (Node Exporter)
- Kubernetes cluster health dashboards
- Prometheus target health

---

## ✅ Status
This project represents a **production-style Kubernetes platform** aligned with modern DevOps and Platform Engineering practices.
