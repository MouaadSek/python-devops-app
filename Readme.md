# python-devops-app

> A production-grade Python Flask application demonstrating a complete DevSecOps workflow — containerised with Docker, deployed on Kubernetes, and shipped through a CI/CD pipeline that builds images securely with Kaniko and pushes them to a private container registry.

[![Python](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/flask-latest-lightgrey.svg)](https://flask.palletsprojects.com/)
[![Docker](https://img.shields.io/badge/docker-ready-blue.svg)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/kubernetes-deployed-326CE5.svg)](https://kubernetes.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

---

## Table of Contents

- [Project Description](#project-description)
- [Architecture Overview](#architecture-overview)
- [Component Breakdown](#component-breakdown)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How to Run Locally](#how-to-run-locally)
- [How to Deploy to Kubernetes](#how-to-deploy-to-kubernetes)
- [CI/CD Pipeline](#cicd-pipeline)
- [DevSecOps Features](#devsecops-features)
- [Running Quality Checks Locally](#running-quality-checks-locally)
- [License](#license)

---

## Project Description

`python-devops-app` is a minimal but realistic Flask application designed as a DevSecOps reference project. The application itself is intentionally simple — a single HTTP endpoint that confirms the full stack is operational — so the focus stays on the infrastructure, pipeline, and operational practices around it.

The project covers:

- **Containerisation** — reproducible Docker image built from a minimal base (`python:3.11-slim`)
- **Kubernetes deployment** — Deployment, PersistentVolumeClaim, and NodePort Service defined as code
- **Secure CI/CD** — images built inside the cluster using Kaniko (no Docker socket required) and pushed to a private registry
- **DevSecOps practices** — `.dockerignore` hygiene, secret management via CI variables, imagePullSecrets for private registry auth, and quality-check hooks

---

## Architecture Overview

```
Developer Workstation
        │
        │  git push
        ▼
┌───────────────────┐
│   GitLab / GitHub │  ← Source of truth
│   Repository      │
└────────┬──────────┘
         │  triggers
         ▼
┌───────────────────┐
│  CI/CD Pipeline   │
│  (GitLab CI/CD)   │
│                   │
│  ┌─────────────┐  │
│  │   Kaniko    │  │  ← Builds image inside K8s pod
│  │  Executor   │  │    (no Docker daemon needed)
│  └──────┬──────┘  │
└─────────┼─────────┘
          │  docker push
          ▼
┌───────────────────┐
│  Scaleway         │
│  Container        │  ← Private registry
│  Registry         │    rg.fr-par.scw.cloud
└────────┬──────────┘
         │  imagePull (via K8s secret)
         ▼
┌───────────────────────────────────────┐
│           Kubernetes Cluster          │
│                                       │
│  ┌────────────────────────────────┐   │
│  │  Deployment: tech-test         │   │
│  │  ┌──────────────────────────┐  │   │
│  │  │  Pod                     │  │   │
│  │  │  ┌────────────────────┐  │  │   │
│  │  │  │  Flask Container   │  │  │   │
│  │  │  │  port: 8080        │  │  │   │
│  │  │  │  /data (PVC mount) │  │  │   │
│  │  │  └────────────────────┘  │  │   │
│  │  └──────────────────────────┘  │   │
│  └────────────────────────────────┘   │
│                                       │
│  ┌────────────────────────────────┐   │
│  │  Service: NodePort             │   │
│  │  port 80 → 8080 → node:30007  │   │
│  └────────────────────────────────┘   │
│                                       │
│  ┌────────────────────────────────┐   │
│  │  PVC: tech-test-pvc  (1Gi)    │   │
│  └────────────────────────────────┘   │
└───────────────────────────────────────┘
         │
         │  http://localhost:30007
         ▼
     End User
```

---

## Component Breakdown

| Component | File | Purpose |
|-----------|------|---------|
| Flask Application | `app.py` | HTTP server, single `/` endpoint, port 8080 |
| Python Dependencies | `requirements.txt` | Application runtime dependencies |
| Container Image | `Dockerfile` | Builds a minimal `python:3.11-slim` image |
| Build Exclusions | `.dockerignore` | Prevents secrets, caches, and dev artifacts from entering the image |
| CI/CD Pipeline | `.gitlab-ci.yml` | Kaniko-based image build and push to Scaleway Registry |
| Kubernetes Manifests | `deployment.yaml` | Deployment, PVC (1 Gi), and NodePort Service (30007) |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.11 |
| Web Framework | Flask |
| Containerisation | Docker (`python:3.11-slim`) |
| Image Builder | Kaniko (rootless, daemonless) |
| Container Registry | Scaleway Container Registry |
| Orchestration | Kubernetes |
| CI/CD | GitLab CI/CD |
| Secret Management | GitLab CI/CD Variables / Kubernetes Secrets |
| Persistent Storage | Kubernetes PersistentVolumeClaim (1 Gi, ReadWriteOnce) |

---

## Project Structure

```
python-devops-app/
│
├── app.py                  # Flask application (HTTP server, port 8080)
├── requirements.txt        # Python dependencies
│
├── Dockerfile              # Container image definition
├── .dockerignore           # Files excluded from Docker build context
│
├── .gitlab-ci.yml          # CI/CD pipeline (Kaniko build → Scaleway push)
│
├── deployment.yaml         # Kubernetes manifests:
│                           #   - Deployment (1 replica)
│                           #   - PersistentVolumeClaim (1 Gi)
│                           #   - Service (NodePort 30007)
│
└── README.md               # This file
```

---

## How to Run Locally

### Prerequisites

- Python 3.11+
- Docker (optional, for container testing)

### Run with Python directly

```bash
git clone https://github.com/MouaadSek/python-devops-app.git
cd python-devops-app

pip install -r requirements.txt
python app.py
```

The application starts on `http://localhost:8080`.

```
$ curl http://localhost:8080
Hello from Kubernetes + GitLab + Scaleway!
```

### Run with Docker

```bash
# Build the image
docker build -t python-devops-app:local .

# Run the container
docker run -p 8080:8080 python-devops-app:local
```

---

## How to Deploy to Kubernetes

### 1. Create the registry pull secret

The deployment uses a private Scaleway registry. Kubernetes needs credentials to pull the image:

```bash
kubectl create secret docker-registry scw-registry-secret \
  --docker-server=rg.fr-par.scw.cloud \
  --docker-username=nologin \
  --docker-password=<your-scaleway-secret-key>
```

### 2. Apply the manifests

```bash
kubectl apply -f deployment.yaml
```

This creates three resources:
- `Deployment/tech-test` — runs the Flask container
- `PersistentVolumeClaim/tech-test-pvc` — 1 Gi volume mounted at `/data`
- `Service/tech-test-service` — NodePort exposing the app on port 30007

### 3. Verify the deployment

```bash
# Check pods are running
kubectl get pods -l app=tech-test

# Check the service
kubectl get service tech-test-service

# Describe the pod for detailed status
kubectl describe pod -l app=tech-test
```

### 4. Access the application

```bash
curl http://localhost:30007
# Hello from Kubernetes + GitLab + Scaleway!
```

### 5. Common operations

```bash
# Restart the deployment (e.g. to pull a new image)
kubectl rollout restart deployment tech-test

# View logs
kubectl logs -l app=tech-test

# Exec into the pod and inspect the volume
kubectl exec -it <pod-name> -- sh
ls /data
```

---

## CI/CD Pipeline

The pipeline is defined in `.gitlab-ci.yml` and runs on every push.

### Pipeline Diagram

```
git push
   │
   ▼
┌──────────────────────────────────────────────┐
│  Stage: build                                │
│                                              │
│  Job: build_image                            │
│  Runner: Kubernetes executor                 │
│  Image: gcr.io/kaniko-project/executor:debug │
│                                              │
│  Steps:                                      │
│  1. Write registry credentials to            │
│     /kaniko/.docker/config.json              │
│  2. kaniko --context $CI_PROJECT_DIR         │
│            --dockerfile Dockerfile           │
│            --destination $IMAGE              │
│                                              │
│  IMAGE = $SCW_REGISTRY/                      │
│          $SCW_REGISTRY_NAMESPACE/            │
│          tech-test:$CI_COMMIT_SHORT_SHA      │
└──────────────────────────────────────────────┘
   │
   ▼
Image pushed to Scaleway Container Registry
```

### Pipeline Variables

| Variable | Description | Where to set |
|----------|-------------|--------------|
| `SCW_REGISTRY` | Registry host (`rg.fr-par.scw.cloud`) | GitLab CI/CD Settings → Variables |
| `SCW_REGISTRY_NAMESPACE` | Registry namespace | GitLab CI/CD Settings → Variables |
| `SCW_REGISTRY_USER` | Registry username (`nologin` for Scaleway) | GitLab CI/CD Settings → Variables |
| `SCW_REGISTRY_PASSWORD` | Scaleway secret key | GitLab CI/CD Settings → Variables (masked) |

### Why Kaniko?

Kaniko builds container images from a `Dockerfile` entirely in userspace, inside a Kubernetes pod, without needing access to the Docker daemon or privileged mode. This is the recommended approach for building images securely in CI/CD environments.

---

## DevSecOps Features

| Practice | Implementation |
|----------|---------------|
| Rootless image builds | Kaniko executor — no Docker socket, no privileged containers |
| Minimal base image | `python:3.11-slim` reduces attack surface |
| Build context hygiene | `.dockerignore` excludes `.git`, `.env`, `__pycache__`, `.venv`, `tests/`, `.github/` |
| Secret management | Registry credentials injected via CI/CD variables (never hardcoded) |
| Private registry auth | `imagePullSecrets` in Kubernetes Deployment spec |
| Immutable image tags | Images tagged with `$CI_COMMIT_SHORT_SHA` — each commit produces a unique, traceable image |
| Least-privilege storage | PVC uses `ReadWriteOnce` access mode |
| Dependency pinning | `requirements.txt` locks application dependencies |

---

## Running Quality Checks Locally

### Linting

```bash
pip install flake8
flake8 app.py
```

### Security scanning (SAST)

```bash
pip install bandit
bandit -r app.py
```

### Dependency vulnerability check (SCA)

```bash
pip install safety
safety check -r requirements.txt
```

### Container image scan

```bash
# Using Trivy
trivy image python-devops-app:local
```

### Full local check sequence

```bash
pip install flake8 bandit safety
flake8 app.py && bandit -r app.py && safety check -r requirements.txt
```

---

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

---

> Built by [MouaadSek](https://github.com/MouaadSek)
