# Kubernetes Recreate Deployment Strategy Demo

This project demonstrates the **Recreate Deployment Strategy** in Kubernetes using an Nginx application.

---

# 📂 Project Files

```text
.
├── deployment.yml   # Deployment with Recreate strategy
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
      +---------------------------------------+
      | nginx-deployment (Recreate Strategy)  |
      | Replicas: 5                           |
      +----------------+----------------------+
                       |
      ---------------------------------------------
      |        |         |        |         |
      v        v         v        v         v
   Pod 1    Pod 2     Pod 3    Pod 4     Pod 5
```

---

# 🔄 Recreate Strategy Flow

When updating the application image:

```text
Old Pods Running
    |
    v
+------------------+
| Delete All Pods  |
+------------------+
    |
    v
+------------------+
| Create New Pods  |
+------------------+
    |
    v
Application Updated
```

### Example

Before update:

```text
Pod-v1  Pod-v1  Pod-v1  Pod-v1  Pod-v1
```

During update:

```text
Pods Deleted  ❌ ❌ ❌ ❌ ❌
```

After update:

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
  name: recreate-ns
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
    type: Recreate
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
kubectl apply -f deployment.yml -n recreate-ns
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
kubectl apply -f service.yml -n recreate-ns
```

---

# 📊 Verify Resources

Check all Kubernetes objects:

```bash
kubectl get all -n recreate-ns
```

Watch pods in real time:

```bash
kubectl get pods -n recreate-ns -w
```

---

# 🔄 Update Application Image

Update deployment image:

```bash
kubectl set image deployment/nginx-deployment nginx=satyamkumarsaya/my-nginx-app:axis -n recreate-ns
```

---

# 📈 Observe Recreate Behavior

Watch live:

```bash
kubectl get pods -n recreate-ns -w
```

Expected behavior:

```text
Old Pods Deleted
     ↓
New Pods Created
```

Because **Recreate** strategy is configured:

- Kubernetes stops all old pods first
- New pods are created after deletion
- Temporary downtime occurs

---

# 🌍 Access Application

Check NodePort:

```bash
kubectl get svc -n recreate-ns
```

Example output:

```text
nginx-service   NodePort   10.96.x.x   <none>   80:32250/TCP
```

Access app:

```text
http://localhost:32250
```

Or port forward:

```bash
kubectl port-forward -n recreate-ns svc/nginx-service 8080:80
```

Open:

```text
http://localhost:8080
```

---

# ⏪ Rollback Deployment

Check rollout history:

```bash
kubectl rollout history deployment/nginx-deployment -n recreate-ns
```

Rollback:

```bash
kubectl rollout undo deployment/nginx-deployment -n recreate-ns
```

---

# ⚖ Recreate vs RollingUpdate

| Feature | Recreate | RollingUpdate |
|---------|----------|---------------|
| Downtime | Yes | No |
| Update Style | Delete all → Create new | Update gradually |
| Rollback | Supported | Supported |
| Production Friendly | Limited | Recommended |

---

# 📚 Key Learnings

✅ Namespace isolation (`recreate-ns`)  
✅ Deployment with `Recreate` strategy  
✅ NodePort service exposure  
✅ Live rollout monitoring  
✅ Image updates with downtime behavior  
✅ Rollback support

---

# 👨‍💻 Author

**Satyam Kumar**  
DevOps | Kubernetes | Cloud Learning Journey 🚀