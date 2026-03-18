# CI/CD Pipeline with GitLab, Kaniko, Scaleway Registry, and Kubernetes

## Overview

This project implements a complete end-to-end CI/CD pipeline that automatically builds, pushes, and deploys a containerized application using GitLab CI/CD, Kaniko, Scaleway Container Registry, and Kubernetes.

The objective was to demonstrate a production-style DevOps workflow, including containerization, automated builds, private registry authentication, and Kubernetes deployment.

---

## Architecture

Workflow:

Developer → GitLab Repository → GitLab CI/CD Pipeline → Kaniko Build → Scaleway Container Registry → Kubernetes Deployment → Running Application

Components used:

* GitLab (self-hosted)
* GitLab Runner (Kubernetes executor)
* Kaniko (Docker image builder)
* Scaleway Container Registry (private registry)
* Kubernetes cluster
* Docker container image
* Python Flask application

---

## Project Structure

```
tech-test/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── .gitlab-ci.yml
├── deployment.yaml
└── README.md
```

---

## Application Description

This project uses a simple Python Flask application.

The application exposes an HTTP endpoint on port 8080.

When accessed, it returns:

```
Hello from Kubernetes + GitLab + Scaleway!
```

This application is used to validate the CI/CD and Kubernetes deployment workflow.

---

## Containerization

The application is containerized using Docker.

Dockerfile configuration:

* Base image: python:3.11-slim
* Installs dependencies using pip
* Copies application files
* Exposes port 8080
* Runs the application

This ensures consistent execution across environments.

---

## CI/CD Pipeline

The CI/CD pipeline is implemented using GitLab CI/CD.

Pipeline steps:

1. Pull source code from GitLab repository
2. Build Docker image using Kaniko
3. Authenticate with Scaleway Container Registry
4. Push image to private registry

Kaniko was used because it allows building container images securely inside Kubernetes without requiring Docker daemon access.

Pipeline configuration file:

```
.gitlab-ci.yml
```

---

## Container Registry

Images are stored in Scaleway Container Registry.

Image format:

```
rg.fr-par.scw.cloud/technical-tests-e/tech-test:<commit-sha>
```

Each commit generates a new image version.

This allows version tracking and rollback capability.

---

## Required GitLab CI/CD Variables

The following variables must be configured in GitLab:

```
SCW_REGISTRY=rg.fr-par.scw.cloud
SCW_REGISTRY_NAMESPACE=technical-tests-e
SCW_REGISTRY_USER=nologin
SCW_REGISTRY_PASSWORD=<secret-key>
```

These variables allow authentication and image push to the private registry.

---

## Kubernetes Deployment

Deployment is defined in:

```
deployment.yaml
```

Resources created:

* Kubernetes Deployment
* Kubernetes Service (NodePort)

Kubernetes pulls the container image directly from Scaleway Registry.

---

## Kubernetes Registry Secret

Since the registry is private, Kubernetes needs authentication.

Secret creation command:

```
kubectl create secret docker-registry scw-registry-secret \
--docker-server=rg.fr-par.scw.cloud \
--docker-username=nologin \
--docker-password=<secret-key>
```

This allows Kubernetes to pull private images securely.

---

## Deployment Commands

Deploy application:

```
kubectl apply -f deployment.yaml
```

Check pods:

```
kubectl get pods
```

Check services:

```
kubectl get services
```

Restart deployment if needed:

```
kubectl rollout restart deployment tech-test
```

---

## Verification

Verify pod is running:

```
kubectl describe pod -l app=tech-test
```

Expected result:

* Image pulled successfully
* Container started
* Pod status: Running

Application accessible via:

```
http://localhost:30007
```

---

---

## Kubernetes Volume Configuration

The Kubernetes deployment includes a volume mounted inside the container.

Purpose:

- Demonstrate Kubernetes volume management
- Provide writable storage inside the container
- Simulate persistent storage use cases

Configuration details:

- Volume type: emptyDir
- Mount path inside container: /data

This volume allows the container to read and write files during runtime.

Volume configuration is defined in:

deployment.yaml

Verification was performed using:

kubectl exec -it <pod-name> -- sh
ls /data

This confirms the volume is successfully mounted and accessible.


## Issues Encountered and Solutions

Issue 1: Git push rejected
Cause: main branch was protected
Solution: created new branch and used Merge Request

Issue 2: Kaniko syntax errors
Cause: incorrect YAML formatting
Solution: corrected command syntax

Issue 3: Registry authentication failure
Cause: missing CI/CD variables
Solution: added registry variables in GitLab

Issue 4: ImagePullBackOff in Kubernetes
Cause: Kubernetes could not authenticate with registry
Solution: created docker-registry secret

---

## Final Result

Successful automated CI/CD pipeline:

* Code pushed to GitLab
* Image built automatically
* Image pushed to private registry
* Kubernetes pulls image successfully
* Application deployed and running

Verified using kubectl and browser access.

---

## Technologies Used

* Git
* GitLab
* GitLab CI/CD
* Docker
* Kaniko
* Kubernetes
* Scaleway Container Registry
* Python Flask

---

## Skills Demonstrated

* CI/CD pipeline implementation
* Container image creation
* Kubernetes deployment
* Private registry authentication
* CI/CD troubleshooting and debugging
* DevOps workflow automation

---

## Conclusion

This project demonstrates a complete real-world DevOps pipeline using modern tools and best practices.

It validates the ability to automate container build, registry storage, and Kubernetes deployment using GitLab CI/CD and Kaniko.
