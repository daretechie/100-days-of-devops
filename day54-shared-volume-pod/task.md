# Day 54 – Multi-Container Pod with Shared Volume (Nautilus DevOps)

## 🔧 Task

The Nautilus DevOps team is testing a scenario where multiple containers inside the same pod share data using a Kubernetes volume.

**Requirements:**

- Pod Name: `volume-share-devops`
- Containers:
  1. **volume-container-devops-1**
     - Image: `fedora:latest`
     - Command: sleep (to keep running)
     - Mount Path: `/tmp/blog`
  2. **volume-container-devops-2**
     - Image: `fedora:latest`
     - Command: sleep (to keep running)
     - Mount Path: `/tmp/demo`
- Shared Volume:
  - Name: `volume-share`
  - Type: `emptyDir`

**Verification:**

- Exec into `volume-container-devops-1` and create a file `/tmp/blog/blog.txt`.
- File should also be visible at `/tmp/demo/blog.txt` inside `volume-container-devops-2`.

---

## 🖥️ Target Environment

- Kubernetes cluster accessible via `kubectl` on jump_host.

---

## 📌 Notes

This task demonstrates how Kubernetes `emptyDir` volumes can be shared between containers within the same pod.
