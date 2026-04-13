# Talos on Proxmox – GitOps Automation via Gitea Actions

This repository contains a fully automated pipeline that provisions a Kubernetes cluster using **Talos Linux** on **Proxmox**, and bootstraps core platform components using **Argo CD** and **Traefik**.

The entire lifecycle is managed through a Gitea CI workflow and Ansible playbooks.

---

## 🚀 What This Does

On every push (or manual trigger), this pipeline:

1. **Creates virtual machines on Proxmox**
2. **Installs and configures Talos Linux**
3. **Bootstraps a Kubernetes cluster**
4. **Installs Argo CD (GitOps engine)**
5. **Deploys Traefik (Ingress controller)**
6. **Commits generated cluster configuration back to Git**
7. **Creates a Merge Request for review**

---

## 🧱 Architecture Overview

```
Gitea CI
   ↓
Ansible
   ↓
Proxmox VMs
   ↓
Talos Linux
   ↓
Kubernetes Cluster
   ↓
Argo CD + Traefik
```

---

## ⚙️ Workflow: `.gitea/workflows/action.yml`

### Trigger

* On push to selected branches
* Manual trigger (`workflow_dispatch`)

---

## 🔧 Pipeline Steps

### 1. Setup Environment

* Configure SSH access to Proxmox (`pve.lan`)
* Install required Ansible collections:

  * `community.proxmox`
  * `community.hashi_vault`

---

### 2. Validate Playbooks

Runs:

* `ansible-lint`
* Syntax checks for all playbooks:

  * `create-vm.yml`
  * `get-talosctl.yml`
  * `configure-talos.yml`
  * `kubernetes-provision.yml`

---

### 3. Create VMs on Proxmox

Playbook: `create-vm.yml`

* Creates 4 VMs:

  * 1 control plane
  * 3 workers
* Configures:

  * CPU, memory, disk
  * Networking (static IPs)
  * Cloud-init
* Starts all VMs

---

### 4. Install Tooling

Playbook: `get-talosctl.yml`

Installs:

* `talosctl`
* `kubectl`
* `helm`
* `k9s`

Also ensures `gitea.lan` is resolvable.

---

### 5. Configure Talos Cluster

Playbook: `configure-talos.yml`

#### Steps:

* Waits for Talos API on all nodes
* Generates Talos configs **only once**
* Applies per-node configuration:

  * Static IPs
  * Hostnames
  * Disk configuration
* Bootstraps control plane
* Waits for Kubernetes API
* Retrieves `kubeconfig`

📁 Output stored in:

```
K8s/talos/cluster/
```

---

### 6. Kubernetes Provisioning

Playbook: `kubernetes-provision.yml`

#### Installs:

### Argo CD

* Installed via official manifests
* Namespace: `argocd`

### Traefik

* Installed via Helm
* Namespace: `traefik`
* Exposed as `NodePort`

---

### 7. GitOps Feedback Loop

After cluster setup:

* Creates branch: `talos-auto-update`
* Commits generated Talos configs if changed:

  ```
  K8s/talos/cluster/
  ```
* Pushes to Gitea
* Creates a Merge Request automatically

---

## 🔐 Required Secrets

In Gitea repository settings:

| Secret Name        | Description                |
| ------------------ | -------------------------- |
| `SSH_PRIVATE_KEY`  | SSH key for Proxmox access |
| `API_TOKEN_SECRET` | Proxmox API token          |
| `TOKEN_GITEA`      | Gitea API token            |

---

## 📦 Cluster Topology

| Node      | Role          | IP           |
| --------- | ------------- | ------------ |
| talos-cp1 | Control Plane | 192.168.3.50 |
| talos-w1  | Worker        | 192.168.3.51 |
| talos-w2  | Worker        | 192.168.3.52 |
| talos-w3  | Worker        | 192.168.3.53 |

Gateway: `192.168.3.1`

---

## 📁 Repository Structure

```
.
├── .gitea/workflows/
├── playbooks/
│   ├── create-vm.yml
│   ├── configure-talos.yml
│   ├── get-talosctl.yml
│   └── kubernetes-provision.yml
├── inventory/
├── K8s/
│   └── talos/cluster/   # generated configs
```

---

## ⚠️ Important Notes

* Talos configs are **generated once** and reused
* Changes to node definitions require manual cleanup or regeneration
* CI creates a **Merge Request instead of committing to main**
* Argo CD is installed but not yet managing applications (future step)

---

## 🧠 Summary

This project implements:

* **Infrastructure as Code** (Ansible + Proxmox)
* **Immutable Kubernetes OS** (Talos)
* **GitOps-ready platform** (Argo CD)
* **Automated CI/CD provisioning** (Gitea Actions)

---

## 📌 Author

piotr.bartosik
