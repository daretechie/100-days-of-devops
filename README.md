# Enterprise Infrastructure Standard (EIS)
> **Production-Grade Reference Architecture for Linux, Docker, & Kubernetes**

![Status](https://img.shields.io/badge/status-production--ready-success)
![Standards](https://img.shields.io/badge/standards-PCI--DSS%20%7C%20SOC2-blue)
![IaC](https://img.shields.io/badge/IaC-Terraform%20%7C%20Ansible-purple)

---

## 🏛️ The "EIS" Framework

In high-reliability engineering, we don't guess. We follow standards.

This repository serves as the **Golden Path** library for my consulting engagements. It contains **60+ modular blueprints** for bootstrapping enterprise linux environments, hardening security, and deploying containerized applications at scale.

Each module is designed to be:
*   **Idempotent:** Safe to run multiple times.
*   **Auditable:** Generates logs for compliance.
*   **Atomic:** Does one thing perfectly.

---

## 📚 Standard Operating Procedures (Modules)

Instead of ad-hoc scripts, these patterns are grouped by **architectural domain**.

### 🔐 Domain 1: Identity & Security Hardening (IAM)
*Standard patterns for securing bare-metal and VM instances.*

| Blueprint ID | Capability | Compliance Control |
| :--- | :--- | :--- |
| `sec-001` | **[Disable Root Login](day03-disable-root-ssh-login)** | SOC2 CC6.1 |
| `sec-002` | **[SELinux Policy Management](day05-install-disable-selinux)** | NIST SP 800-53 |
| `iam-003` | **[Ephemeral User Management](day02-create-temp-user-expiry)** | GDPR (Data Min. Access) |
| `sec-004` | **[Non-Interactive User Setup](day01-create-user-noninteractive)** | CIS Linux Benchmark |
| `ssh-005` | **[Key-Based Auth (Passwordless)](day07-passwordless-ssh-thor-to-appservers)** | PCI DSS 8.1.5 |

### ☸️ Domain 2: Containerization & Orchestration
*OCI-compliant Docker and Kubernetes manifests.*

| Blueprint ID | Capability | Tech Stack |
| :--- | :--- | :--- |
| `k8s-001` | **[Rolling Update Strategy](day51-rolling-update-nginx)** | Kubernetes / Nginx |
| `k8s-002` | **[Sidecar Logging Pattern](day55-sidecar-logging)** | Fluentd / K8s |
| `cnt-003` | **[Python App Containerization](day47-dockerize-python-app)** | Docker / Python |
| `cnt-004` | **[Multi-Stage Builds](day41-build-custom-image)** | Dockerfile Best Practices |

### 🔄 Domain 3: GitOps & Version Control
*Branching strategies and automation hooks.*

| Blueprint ID | Capability | Pattern |
| :--- | :--- | :--- |
| `git-001` | **[Post-Update Hooks](day34-git-postupdate-hook)** | CI/CD Trigger |
| `git-002` | **[Rebase Conflict Resolution](day33-fix-git-rebase-conflict)** | Trunk-Based Dev |
| `git-003` | **[Cherry-Pick Hotfixes](day28-cherry-pick-commit)** | Release Engineering |

### 🌐 Domain 4: Web Server Reliability
*Traffic management and load balancing standards.*

| Blueprint ID | Capability | Tech Stack |
| :--- | :--- | :--- |
| `web-001` | **[Nginx Load Balancer](day16-nginx-loadbalancer)** | Nginx Upstreams |
| `web-002` | **[SSL/TLS Termination](day15-nginx-ssl-setup)** | OpenSSL / Certbot |
| `web-003` | **[Apache Hardening](day13-secure-apache-port)** | ModSecurity / Apache |

---

## 🛠️ Usage Guide

These modules are designed to be consumed by **Ansible Playbooks** or **Terraform `local-exec`** provisioners.

```bash
# Example: Injecting the Security Hardening module into a new EC2 instance
git clone https://github.com/daretechie/enterprise-infrastructure-standard.git
cd enterprise-infrastructure-standard
./day03-disable-root-ssh-login/disable-root-ssh.sh
```

---

## 🤝 Consulting & Adoption
This library is maintained by **Dare Adelekun** (Senior Solutions Architect). 
It is updated weekly to reflect the latest CVE patches and Linux kernel best practices.
