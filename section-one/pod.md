# Kubernetes Pods - Summary

## What is a Pod?
A **Pod** is the smallest deployable unit in Kubernetes. It contains one or more containers that share the same network and storage.

---

## Pod Features
- Smallest Kubernetes object
- Runs one or more containers
- Has its own IP address
- Containers share localhost and volumes
- Ephemeral (can be recreated if deleted)

---

## Pod YAML Structure

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
    - name: my-container
      image: nginx
```

---

## Main YAML Fields

| Field | Description |
|--------|-------------|
| apiVersion | Kubernetes API version |
| kind | Resource type (Pod) |
| metadata | Name, labels, annotations |
| spec | Desired state of the Pod |
| containers | List of containers |
| image | Docker image |
| ports | Container ports |
| resources | CPU and Memory limits/requests |

---

## Common Commands

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- sh
kubectl delete pod <pod-name>
```

---

## Pod Lifecycle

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

## Common Pod Status

- Pending
- ContainerCreating
- Running
- CrashLoopBackOff
- ImagePullBackOff
- Error
- Completed

---

## Common Errors

### ImagePullBackOff
- Wrong image name
- Private repository
- No internet access

### CrashLoopBackOff
- Application crashes repeatedly
- Check logs

```bash
kubectl logs <pod-name>
```

### Pending
- Insufficient CPU/Memory
- Scheduler issue

---

## Best Practices

- One application per Pod
- Use labels for grouping
- Define resource requests and limits
- Use Deployments instead of standalone Pods in production
- Keep Pod YAML simple and version-controlled

---

## Interview Questions

**Q1. What is a Pod?**
> Smallest deployable unit in Kubernetes.

**Q2. Can a Pod contain multiple containers?**
> Yes, containers share network and storage.

**Q3. Does each Pod get its own IP?**
> Yes.

**Q4. How do you view Pod logs?**

```bash
kubectl logs <pod-name>
```

**Q5. How do you enter a running Pod?**

```bash
kubectl exec -it <pod-name> -- sh
```

---

## Key Takeaways

- Pod = Smallest Kubernetes object
- Pods run containers
- Each Pod has its own IP
- Pods are temporary (ephemeral)
- Pods are managed by Deployments in production
- Use `kubectl` commands to create, inspect, debug, and delete Pods