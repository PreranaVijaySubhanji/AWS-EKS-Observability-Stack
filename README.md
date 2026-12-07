# 🚀 AWS EKS Observability Stack

![AWS](https://img.shields.io/badge/AWS-EKS-orange?style=flat-square&logo=amazon-aws)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=flat-square&logo=kubernetes)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=flat-square&logo=prometheus)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat-square&logo=grafana)
![Loki](https://img.shields.io/badge/Loki-Logging-F5A623?style=flat-square&logo=grafana)
![Alertmanager](https://img.shields.io/badge/Alertmanager-Alerting-E6522C?style=flat-square)
![Helm](https://img.shields.io/badge/Helm-Kubernetes-0F1689?style=flat-square&logo=helm)

## 📌 Project Overview

This project implements a complete Observability Stack on Amazon Elastic Kubernetes Service (AWS EKS) using Prometheus, Grafana, Loki and Alertmanager.

The objective is to monitor Kubernetes infrastructure, collect application metrics, centralize application logs, visualize system performance and configure automated alerts.

## 🛠️ Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Cloud | AWS | Cloud infrastructure |
| Container Orchestration | Kubernetes (EKS) | Container management |
| Package Manager | Helm | Deploy monitoring components |
| Metrics Monitoring | Prometheus | Metrics collection |
| Visualization | Grafana | Monitoring dashboards |
| Log Aggregation | Loki | Centralized logging |
| Alert Management | Alertmanager | Alert routing and notifications |

## 🏗️ Architecture

```mermaid
flowchart TD
    A[AWS EKS Cluster] --> B[Prometheus]
    A --> C[Application Logs]
    B --> D[Grafana]
    C --> E[Loki]
    E --> D
    B --> F[Alertmanager]
    F --> G[Email Notifications]
    D --> H[Monitoring Dashboards]
```

## 🎯 Project Objectives

- Monitor Kubernetes cluster health.
- Collect CPU, memory and network metrics.
- Monitor application and container performance.
- Build real-time Grafana dashboards.
- Centralize application logs using Loki.
- Configure automated alerts using Alertmanager.
- Troubleshoot infrastructure and application issues.

## 📂 Repository Structure

```text
AWS-EKS-Observability-Stack/
│
├── prometheus/
├── grafana/
├── loki/
├── alertmanager/
├── kubernetes/
├── screenshots/
├── docs/
└── README.md
```

## 🚀 Implementation Roadmap

- [ ] Create AWS EKS environment.
- [ ] Configure Prometheus.
- [ ] Deploy Grafana.
- [ ] Configure Loki.
- [ ] Configure Alertmanager.
- [ ] Integrate monitoring components.
- [ ] Create monitoring dashboards.
- [ ] Configure alert notifications.
- [ ] Perform monitoring and troubleshooting tests.

## 📊 Expected Outcome

A centralized observability platform providing infrastructure monitoring, application logging, performance visualization and automated alert management for Kubernetes workloads running on AWS EKS.

## 👩‍💻 Author

Prerana Vijay Subhanji

DevOps | AWS | Kubernetes | Terraform | Docker | Jenkins | Observability