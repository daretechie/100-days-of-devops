# Day 55 – Sidecar Logging Pattern with Shared Volume (Nautilus DevOps)

## 🔧 Task

The Nautilus DevOps team needs to implement the **Sidecar logging pattern** for a web server pod.  
Nginx will serve pages, while a sidecar container will continuously read its logs.

**Requirements:**

- Pod Name: `webserver`
- Shared Volume: `shared-logs` of type `emptyDir`
- Containers:
  1. **nginx-container**
     - Image: `nginx:latest`
     - Mount Path: `/var/log/nginx`
  2. **sidecar-container**
     - Image: `ubuntu:latest`
     - Command:
       ```sh
       sh -c "while true; do cat /var/log/nginx/access.log /var/log/nginx/error.log; sleep 30; done"
       ```
     - Mount Path: `/var/log/nginx`

---

## 🖥️ Target Environment

- Kubernetes cluster accessible via `kubectl` on jump_host.

---

## 📌 Notes

This design follows the **Separation of Concerns** principle:

- **Nginx container** only serves web pages.
- **Sidecar container** only handles log shipping/aggregation.
