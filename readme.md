# Kubernetes Path-Based Routing with NGINX Ingress

This project demonstrates how to deploy **multiple applications on Kubernetes** and expose them through a **single entry point** using **NGINX Ingress Controller** with **path-based routing**.

## Architecture

```text
Browser
   |
localhost:8080
   |
NGINX Ingress Controller
   |------ /app  -----> art-service -----> art-app pods
   |
   |------ /todo -----> todo-service ----> todo-app pods
```

## Features

* Deploy multiple applications in Kubernetes
* Expose applications using ClusterIP Services
* Configure NGINX Ingress for path-based routing
* Rewrite paths using annotations
* Route traffic using a single entry point

---

## Project Structure

```bash
.
├── namespace.yaml
├── art-deployment.yaml
├── todo-deployment.yaml
├── art-service.yaml
├── todo-service.yaml
├── ingress.yaml
└── README.md
```

---

## Prerequisites

Make sure the following tools are installed:

* Docker
* Kubernetes (Docker Desktop / Minikube / Kind)
* kubectl
* NGINX Ingress Controller

Check versions:

```bash
kubectl version --client
docker --version
```

---

## Step 1: Create Namespace

Create a namespace for the project:

```bash
kubectl create namespace multi-app
```

Verify:

```bash
kubectl get ns
```

---

## Step 2: Deploy Applications

### Art Application Deployment

Deploy application using Docker image:

```yaml
image: satyamkumarsaya/my-nginx-app:latest
```

Apply deployment:

```bash
kubectl apply -f art-deployment.yaml
```

---

### Todo Application Deployment

Deploy second application:

```yaml
image: satyamkumarsaya/my-nginx-app:todo
```

Apply deployment:

```bash
kubectl apply -f todo-deployment.yaml
```

---

## Step 3: Verify Pods

Check running pods:

```bash
kubectl get pods -n multi-app
```

Check labels:

```bash
kubectl get pods -n multi-app --show-labels
```

Expected:

```text
art-app pods   -> app=art-app
todo-app pods  -> app=todo-app
```

---

## Step 4: Create Services

### Art Service

Expose art application:

```bash
kubectl apply -f art-service.yaml
```

Service selector:

```yaml
selector:
  app: art-app
```

---

### Todo Service

Expose todo application:

```bash
kubectl apply -f todo-service.yaml
```

Service selector:

```yaml
selector:
  app: todo-app
```

---

## Step 5: Verify Services

Check services:

```bash
kubectl get svc -n multi-app
```

Check service details:

```bash
kubectl describe svc art-service -n multi-app
kubectl describe svc todo-service -n multi-app
```

---

## Step 6: Install NGINX Ingress Controller

Install ingress controller:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

Check ingress controller:

```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

---

## Step 7: Configure Ingress

Apply ingress configuration:

```bash
kubectl apply -f ingress.yaml
```

### Example Ingress Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-ingress
  namespace: multi-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/use-regex: "true"

spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /app(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: art-service
            port:
              number: 80

      - path: /todo(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: todo-service
            port:
              number: 80
```

---

## Step 8: Verify Ingress

Check ingress:

```bash
kubectl get ingress -n multi-app
kubectl describe ingress -n multi-app
```

---

## Step 9: Access Application Locally

Forward ingress controller port:

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

Access applications:

### Art App

```text
http://localhost:8080/app
```

### Todo App

```text
http://localhost:8080/todo
```

---

## Debugging Commands

### Check Pods

```bash
kubectl get pods -n multi-app
```

### Check Services

```bash
kubectl get svc -n multi-app
```

### Check Endpoints

```bash
kubectl get endpoints -n multi-app
```

### Check Ingress

```bash
kubectl describe ingress -n multi-app
```

### Check Ingress Logs

```bash
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller
```

---

## Common Issues

### 404 Not Found

Possible reasons:

* Incorrect ingress path
* Missing rewrite annotation
* Application does not serve sub-path

Solution:

Check ingress configuration and rewrite rules.

---

### 503 Service Temporarily Unavailable

Possible reasons:

* Service selector does not match pod labels
* Pods not running
* No endpoints attached to service

Check:

```bash
kubectl get endpoints -n multi-app
```

---

## Cleanup

Delete project resources:

```bash
kubectl delete namespace multi-app
```

Delete ingress controller:

```bash
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

---

## Tech Stack

* Kubernetes
* Docker
* NGINX Ingress Controller
* kubectl
* Docker Images

---

## Learning Outcomes

By completing this project, you will understand:

* Kubernetes Deployments
* Services and Selectors
* Pod Labels
* Ingress Controller
* Path-Based Routing
* Traffic Management in Kubernetes
* Debugging 404 / 503 issues

---

## Author

**Satyam Kumar**
DevOps & Cloud Learning Journey 🚀

