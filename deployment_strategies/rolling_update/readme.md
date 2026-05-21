# Kubernetes Rolling Update Deployment Strategy Demo

This project demonstrates the **Rolling Update Deployment Strategy** in Kubernetes using an Nginx application.

---

# 📂 Project Files

```text
.
├── deployment.yml   # Deployment with RollingUpdate strategy
├── namespace.yml    # Namespace definition
├── service.yml      # Service to expose application
└── README.md
```

---

# 🏗 Architecture Overview

```text
                +------------------+
                |   User Request   |
                +--------+---------+
                         |
                         v
                +------------------+
                | nginx-service    |
                | NodePort Service |
                +--------+---------+
                         |
                         v
   +---------------------------------------------+
   | nginx-deployment (Rolling Update Strategy)  |
   | Replicas: 5                                 |
   +----------------+----------------------------+
                    |
    ---------------------------------------------
    |        |         |        |         |
    v        v         v        v         v
  Pod 1    Pod 2     Pod 3    Pod 4     Pod 5
```

---

# 🔄 Rolling Update Strategy Flow

RollingUpdate updates Pods **gradually** instead of deleting everything at once.

Your config:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

### Meaning

- **maxSurge: 1** → Kubernetes can create **1 extra Pod** during update
- **maxUnavailable: 0** → **No downtime**, all required Pods stay available

---

## Graphical Update Flow

Before update:

```text
Pod-v1  Pod-v1  Pod-v1  Pod-v1  Pod-v1
```

Step 1:

```text
Pod-v1  Pod-v1  Pod-v1  Pod-v1  Pod-v1  Pod-v2 (+1 surge)
```

Step 2:

```text
Pod-v1  Pod-v1  Pod-v1  Pod-v1  Pod-v2
```

Step 3:

```text
Pod-v1  Pod-v1  Pod-v1  Pod-v2  Pod-v2
```

Step 4:

```text
Pod-v1  Pod-v1  Pod-v2  Pod-v2  Pod-v2
```

Step 5:

```text
Pod-v1  Pod-v2  Pod-v2  Pod-v2  Pod-v2
```

Final:

```text
Pod-v2  Pod-v2  Pod-v2  Pod-v2  Pod-v2
```

---

# 📌 Namespace Configuration

File: `namespace.yml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: rolling-update-ns
```

Apply namespace:

```bash
kubectl apply -f namespace.yml
```

Verify:

```bash
kubectl get ns
```

---

# 🚀 Deployment Configuration

File: `deployment.yml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: satyamkumarsaya/my-nginx-app:latest
        ports:
        - containerPort: 80
```

Apply deployment:

```bash
kubectl apply -f deployment.yml -n rolling-update-ns
```

---

# 🌐 Service Configuration

File: `service.yml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
  type: NodePort
```

Apply service:

```bash
kubectl apply -f service.yml -n rolling-update-ns
```

---

# 📊 Verify Resources

Check all resources:

```bash
kubectl get all -n rolling-update-ns
```

Watch Pods live:

```bash
kubectl get pods -n rolling-update-ns -w
```

---

# 🔄 Update Application Image

Update deployment:

```bash
kubectl set image deployment/nginx-deployment nginx=satyamkumarsaya/my-nginx-app:axis -n rolling-update-ns
```

---

# 📈 Observe Rolling Update Behavior

Watch live:

```bash
kubectl get pods -n rolling-update-ns -w
```

Expected behavior:

```text
Create 1 New Pod
     ↓
Delete 1 Old Pod
     ↓
Repeat until all Pods updated
```

No full downtime occurs because:

- `maxUnavailable: 0`
- Old Pods stay available until new Pods are ready

---

# 🌍 Access Application

Check NodePort:

```bash
kubectl get svc -n rolling-update-ns
```

Example:

```text
nginx-service   NodePort   10.96.x.x   <none>   80:32250/TCP
```

Access:

```text
http://localhost:32250
```

Or port forward:

```bash
kubectl port-forward -n rolling-update-ns svc/nginx-service 8080:80
```

Open:

```text
http://localhost:8080
```

---

# ⏪ Rollback Deployment

Check rollout history:

```bash
kubectl rollout history deployment/nginx-deployment -n rolling-update-ns
```

Rollback:

```bash
kubectl rollout undo deployment/nginx-deployment -n rolling-update-ns
```

---

# ⚖ Rolling Update vs Recreate

| Feature | RollingUpdate | Recreate |
|---------|---------------|----------|
| Downtime | No | Yes |
| Update Style | Gradual | Delete all → Create new |
| User Impact | Minimal | Service interruption |
| Production Friendly | Recommended | Limited |

---

# 📚 Key Learnings

✅ Zero-downtime deployment  
✅ Controlled Pod replacement  
✅ `maxSurge` adds temporary Pod capacity  
✅ `maxUnavailable` controls availability  
✅ Safe production deployment strategy  
✅ Easy rollback support

---

# 👨‍💻 Author

**Satyam Kumar**  
DevOps | Kubernetes | Cloud Learning Journey 🚀