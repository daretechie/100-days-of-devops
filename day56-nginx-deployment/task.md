# Day 56 – Nginx Deployment with NodePort Service (Nautilus DevOps)

## 🔧 Task

The Nautilus developers are building a static website. It should be **highly available** and **scalable**, so we’ll deploy Nginx with multiple replicas and expose it via a NodePort service.

**Requirements:**

- Deployment:
  - Name: `nginx-deployment`
  - Image: `nginx:latest`
  - Container Name: `nginx-container`
  - Replicas: 3
- Service:
  - Name: `nginx-service`
  - Type: `NodePort`
  - NodePort: `30011`

---

## 🖥️ Target Environment

- Kubernetes cluster accessible via `kubectl` on jump_host.

---

## 📌 Notes

- Deployment ensures **replica management** (self-healing + scaling).
- NodePort service exposes the app externally on port `30011` across cluster nodes.
