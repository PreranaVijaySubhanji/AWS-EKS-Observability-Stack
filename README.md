# 🚀 AWS EKS Observability Stack

**Real-Time Kubernetes Monitoring, Centralized Logging and Observability on AWS EKS**

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-blue)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-orange)
![Grafana](https://img.shields.io/badge/Visualization-Grafana-orange)
![Loki](https://img.shields.io/badge/Logging-Loki-blue)

---

## 👩‍💻 Author

**Prerana Vijay Subhanji**

DevOps | AWS | Kubernetes | Terraform | Docker | Jenkins | Observability

---

## 📌 1. Project Overview

This project implements a Kubernetes observability platform on Amazon Elastic Kubernetes Service (AWS EKS) using Prometheus, Grafana, Loki and Alertmanager.

The objective is to monitor Kubernetes infrastructure, collect application and cluster metrics, centralize container logs, visualize system performance and configure alerting for potential infrastructure and application issues.

The project demonstrates practical implementation of cloud infrastructure monitoring, Kubernetes observability, centralized logging and troubleshooting.

---

## 🛠️ 2. Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Cloud Platform | AWS | Cloud infrastructure |
| Container Orchestration | Amazon EKS | Kubernetes cluster management |
| Container Management | Kubernetes | Deploy and manage workloads |
| Package Manager | Helm | Deploy monitoring components |
| Metrics Monitoring | Prometheus | Collect infrastructure and workload metrics |
| Visualization | Grafana | Monitoring dashboards and log visualization |
| Log Aggregation | Loki | Centralized Kubernetes logging |
| Log Query Language | LogQL | Search and analyze logs |
| Alert Management | Alertmanager | Alert routing and notification management |
| Version Control | Git | Source code management |
| Code Repository | GitHub | Project hosting and documentation |

---

## 🏗️ 3. Project Architecture

The observability architecture follows this monitoring flow:

```text
                  AWS CLOUD
                      |
                Amazon EKS
                      |
             Kubernetes Cluster
                      |
          -------------------------
          |                       |
     Worker Nodes            Kubernetes Pods
          |                       |
          -------------------------
                      |
          -------------------------
          |                       |
      Prometheus                Loki
          |                       |
     Metrics Collection      Log Collection
          |                       |
          -------------------------
                      |
                   Grafana
                      |
          -------------------------
          |                       |
      Dashboards             Log Exploration
          |
     Alert Rules
          |
     Alertmanager
          |
     Notification Routing
```

---

## 🎯 4. Project Objectives

- Deploy and manage a Kubernetes cluster using AWS EKS.
- Monitor Kubernetes cluster health and worker nodes.
- Collect CPU, memory and network metrics.
- Monitor application and container performance.
- Configure Prometheus for metrics collection.
- Integrate Prometheus with Grafana.
- Deploy Loki for centralized Kubernetes log aggregation.
- Integrate Loki with Grafana using LogQL.
- Create real-time monitoring and logging dashboards.
- Configure alert rules for Kubernetes errors and failures.
- Explore infrastructure and application logs.
- Perform monitoring and troubleshooting activities.

---

## ⚙️ 5. Implementation Details

### 5.1 AWS EKS Cluster Deployment

- Created an Amazon EKS Kubernetes cluster.
- Configured worker nodes to run Kubernetes workloads.
- Connected to the EKS cluster using kubectl.
- Verified Kubernetes node status and cluster connectivity.

### 5.2 Prometheus Monitoring

- Deployed Prometheus using Helm.
- Configured Prometheus to collect Kubernetes metrics.
- Monitored cluster and worker-node information.
- Used Prometheus queries to inspect monitoring data.

### 5.3 Grafana Dashboard Configuration

- Deployed Grafana on the EKS cluster.
- Configured Prometheus as a Grafana data source.
- Created dashboards for Kubernetes monitoring.
- Visualized infrastructure metrics and monitoring information.

### 5.4 Loki Centralized Logging

- Deployed Loki for Kubernetes log aggregation.
- Integrated Loki with Grafana.
- Used LogQL to query and explore Kubernetes logs.
- Investigated error and warning messages.
- Created dashboards for Kubernetes log volume and log analysis.

### 5.5 Alerting and Monitoring

- Created a Grafana alert rule for Kubernetes error-log detection.
- Defined alert conditions for error, failed and exception log patterns.
- Organized alert rules using Grafana folders and labels.
- Worked on Alertmanager integration and notification configuration.

*Alert delivery and notification routing are still under validation.*

---

## 📊 6. Grafana Dashboards and Screenshots

Project screenshots are maintained in the `screenshots/` directory.

### Kubernetes Log Volume Dashboard

Visualizes Kubernetes log volume across namespaces.

![Kubernetes Log Volume Dashboard](screenshots/Kubernetes%20Log%20Volume%20by%20Namespace.png)

### Kubernetes Monitoring Dashboard

Provides a visual overview of Kubernetes monitoring information.

![Kubernetes Dashboard](screenshots/kubernetes-dashboard.png)

### Loki Logging

Demonstrates centralized logging and log exploration using Loki.

![Loki Dashboard](screenshots/Loki.png)

---

## 📂 7. Repository Structure

```text
AWS-EKS-Observability-Stack/
│
├── alertmanager/
│
├── docs/
│
├── grafana/
│
├── kubernetes/
│
├── loki/
│
├── prometheus/
│
├── screenshots/
│   ├── Kubernetes Log Volume by Namespace.png
│   ├── kubernetes-dashboard.png
│   └── Loki.png
│
└── README.md
```

---

## 🚀 8. Tools and Prerequisites

The following tools are used in the project:

- AWS Account
- Amazon EKS
- AWS CLI
- kubectl
- Helm
- Git
- GitHub
- Prometheus
- Grafana
- Loki

---

## 🔍 9. Monitoring and Troubleshooting

The project includes practical monitoring and troubleshooting activities such as:

- Checking Kubernetes node and pod health.
- Investigating pod status and container issues.
- Monitoring infrastructure metrics through Prometheus.
- Exploring Kubernetes logs through Grafana and Loki.
- Identifying error and exception messages using LogQL.
- Creating Grafana alert conditions.
- Validating monitoring data and dashboard functionality.

---

## 📈 10. Expected Project Outcome

The project demonstrates a centralized observability platform for Kubernetes workloads running on AWS EKS.

It provides:

- Kubernetes infrastructure monitoring.
- Metrics collection using Prometheus.
- Dashboard visualization using Grafana.
- Centralized log aggregation using Loki.
- Log analysis using LogQL.
- Grafana alert-rule configuration.
- Infrastructure monitoring and troubleshooting.

---

## 🔗 11. Project Repository

**GitHub:**  
https://github.com/PreranaVijaySubhanji/AWS-EKS-Observability-Stack

---

## 👩‍💻 12. Author

**Prerana Vijay Subhanji**

Cloud & DevOps Engineer

**Technologies:** AWS | Kubernetes | Terraform | Docker | Jenkins | Prometheus | Grafana | Loki

GitHub: https://github.com/PreranaVijaySubhanji