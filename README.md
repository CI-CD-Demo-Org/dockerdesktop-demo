# Docker Desktop Kubernetes Lab (`dockerdesktop-demo`)

Starter template repository for **Part 1** of the **SE-860: Advanced Software Engineering** Kubernetes Orchestration & Visual Lifecycle Lab using **Docker Desktop Kubernetes (KinD mode)**, the **Kubernetes Web Dashboard**, and **VS Code (PowerShell)**.

## Repository Structure

```text
dockerdesktop-demo/
├── README.md                        # Quick-start guide
├── K8s-Class-Tutorial.md            # Full Dashboard-first lab walkthrough
├── demo.yaml                        # Starter Deployment (2 replicas) + ClusterIP Service
└── manifests/                       # Declarative Kubernetes lab manifests
    ├── 01-namespace.yaml            # Isolated k8s-class-demo namespace
    ├── 02-configmap-v1.yaml         # App configuration v1.0 (Blue banner)
    ├── 03-deployment-v1.yaml        # Deployment v1.0 (2 replicas, Downward API, probes, limits)
    ├── 04-service-loadbalancer.yaml # LoadBalancer Service on http://localhost:8081
    ├── 05-configmap-v2.yaml         # App configuration v2.0 (Green banner)
    ├── 06-deployment-v2.yaml        # Deployment v2.0 (3 replicas, triggers RollingUpdate)
    └── 07-broken-pod.yaml           # Intentionally broken image Pod for Event debugging
```

## Prerequisites

1. **Docker Desktop** installed with **Kubernetes enabled** (*Settings -> Kubernetes*).
2. **VS Code** with **PowerShell** as the integrated terminal.
3. `kubectl` configured for the `docker-desktop` context.

## Getting Started

1. Click **Use this template -> Create a new repository** (or clone this repository directly):
   ```powershell
   git clone https://github.com/CI-CD-Demo-Org/dockerdesktop-demo.git
   cd dockerdesktop-demo
   ```
2. Open the folder in **VS Code** and verify your local cluster:
   ```powershell
   kubectl config use-context docker-desktop
   docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
   kubectl get nodes -o wide
   ```
3. Before applying `manifests/02-configmap-v1.yaml` and `manifests/05-configmap-v2.yaml`, personalize `APP_MESSAGE` in both files with your **Full Name and Registration/Roll Number** as required by the assignment instructions.
4. Follow [K8s-Class-Tutorial.md](./K8s-Class-Tutorial.md) and your Assignment 3 lab guide to complete scaling, self-healing, `metrics-server`, LoadBalancer verification, zero-downtime rolling updates, instant rollbacks, and Liveness Probe recovery.
