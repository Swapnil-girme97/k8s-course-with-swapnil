# Kubernetes (K8s) Summary

## What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform that automates the deployment, scaling, networking, and management of containerized applications.

---

# Why Kubernetes?

- Automates application deployment
- Auto-healing of failed containers
- Horizontal scaling
- Load balancing
- Service discovery
- Rolling updates & rollbacks
- High availability
- Efficient resource utilization

---

# Kubernetes Architecture

```
                 Kubernetes Cluster
        +-------------------------------+
        |                               |
        |      Control Plane            |
        |-------------------------------|
        | API Server                    |
        | Scheduler                     |
        | Controller Manager            |
        | etcd                          |
        +---------------+---------------+
                        |
        -----------------------------------------
        |                                       |
+--------------------+              +--------------------+
|    Worker Node 1   |              |    Worker Node 2   |
|--------------------|              |--------------------|
| kubelet            |              | kubelet            |
| kube-proxy         |              | kube-proxy         |
| Container Runtime  |              | Container Runtime  |
| Pods               |              | Pods               |
+--------------------+              +--------------------+
```

---

# Control Plane Components

## API Server
- Entry point of the cluster
- Receives kubectl requests
- Communicates with all components

## Scheduler
- Assigns Pods to worker nodes
- Considers CPU, Memory, Labels, Taints

## Controller Manager
- Maintains desired state
- Recreates failed Pods

## etcd
- Distributed key-value database
- Stores cluster configuration and state

---

# Worker Node Components

## kubelet
- Runs on every worker node
- Creates and monitors Pods

## kube-proxy
- Manages networking
- Routes traffic to Pods

## Container Runtime
- Runs containers
- Examples:
  - containerd
  - CRI-O
  - Docker (older setups)

---

# Kubernetes Objects

- Pod
- ReplicaSet
- Deployment
- Service
- ConfigMap
- Secret
- Namespace
- PersistentVolume
- PersistentVolumeClaim
- StatefulSet
- DaemonSet
- Job
- CronJob
- Ingress

---

# Kubernetes Workflow

```
Developer
      │
      ▼
kubectl apply -f deployment.yaml
      │
      ▼
API Server
      │
      ▼
Scheduler
      │
      ▼
Worker Node
      │
      ▼
Pod Created
      │
      ▼
Application Running
```

---

# Common kubectl Commands

## Cluster

```bash
kubectl cluster-info
kubectl get nodes
kubectl version
```

## Pods

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl delete pod <pod-name>
kubectl exec -it <pod-name> -- sh
```

## Deployments

```bash
kubectl get deployments
kubectl describe deployment <deployment-name>
kubectl rollout status deployment <deployment-name>
kubectl rollout undo deployment <deployment-name>
```

## Services

```bash
kubectl get svc
kubectl describe svc <service-name>
```

---

# Pod Lifecycle

```
Pending
   ↓
ContainerCreating
   ↓
Running
   ↓
Succeeded / Failed
```

---

# Service Types

- ClusterIP
- NodePort
- LoadBalancer
- ExternalName

---

# Scaling

```bash
kubectl scale deployment nginx --replicas=3
```

---

# Rolling Update

```bash
kubectl set image deployment/nginx nginx=nginx:latest
```

---

# Rollback

```bash
kubectl rollout undo deployment/nginx
```

---

# Common Errors

## ImagePullBackOff
- Wrong image
- Private repository
- Network issue

## CrashLoopBackOff
- Application crash
- Configuration error

## Pending
- Insufficient resources
- Scheduler issue

---

# Best Practices

- Use Deployments instead of standalone Pods.
- Set CPU and memory requests/limits.
- Store configuration in ConfigMaps.
- Store sensitive data in Secrets.
- Use labels and selectors consistently.
- Monitor applications with Prometheus and Grafana.
- Use rolling updates for zero downtime.
- Keep YAML files in Git for version control.

---

# Interview Questions

### What is Kubernetes?
A container orchestration platform for deploying, managing, and scaling containerized applications.

### What is a Pod?
The smallest deployable unit in Kubernetes.

### What is etcd?
The distributed database that stores the cluster state.

### What is kubelet?
An agent running on each worker node that manages Pods.

### What is kube-proxy?
A network component that routes traffic to Pods.

### Difference between Pod and Deployment?
- Pod: Runs one or more containers.
- Deployment: Manages Pods, scaling, updates, and self-healing.

### Difference between ReplicaSet and Deployment?
- ReplicaSet ensures the desired number of Pods.
- Deployment manages ReplicaSets and supports rolling updates and rollbacks.

### What is a Namespace?
A logical partition used to organize and isolate Kubernetes resources.

---

# Key Takeaways

- Kubernetes automates container orchestration.
- Control Plane manages the cluster.
- Worker Nodes run application Pods.
- Pods are the smallest deployable units.
- Deployments manage Pods in production.
- Services provide stable networking.
- Kubernetes supports self-healing, scaling, and rolling updates.
- `kubectl` is the primary command-line tool for managing clusters.