# Portainer CE on Kubernetes

This directory contains the Kubernetes manifests to deploy **Portainer Community Edition (`portainer/portainer-ce:lts`)** in an isolated `portainer` namespace so you can inspect and manage all cluster workloads (including the `media` namespace pods, logs, exec shells, Deployments, Services, and PVCs) from a web UI.

---

## Resources Included

| File | Resource(s) | Purpose |
| :--- | :--- | :--- |
| `00-namespace.yaml` | `Namespace` (`portainer`) | Isolates Portainer from application stacks (`media`). |
| `01-rbac.yaml` | `ServiceAccount`, `ClusterRoleBinding` | Grants Portainer `cluster-admin` permissions to manage the local Kubernetes cluster. |
| `02-storage.yaml` | `PersistentVolumeClaim` (`portainer-data`) | `10Gi` `ReadWriteOnce` volume for Portainer's BoltDB database and settings (`/data`). |
| `portainer.yaml` | `Deployment`, `Service` (`NodePort`) | Runs Portainer CE with `Recreate` strategy, health probes, and NodePort access. |
| `kustomization.yaml` | `Kustomization` | Bundles all manifests for single-command `kubectl apply -k .` deployment. |

---

## Service Ports

| Purpose | Container Port | Service Type | NodePort | URL |
| :--- | :--- | :--- | :--- | :--- |
| **Web UI (HTTPS - Recommended)** | `9443` | `NodePort` | `30779` | `https://<YOUR_NODE_IP>:30779` |
| **Web UI (HTTP)** | `9000` | `NodePort` | `30777` | `http://<YOUR_NODE_IP>:30777` |
| **Edge Agent Tunnel** | `8000` | `NodePort` | `30776` | *Optional remote edge agents* |

---

## Deployment Instructions

### 1. Deploy Portainer
```bash
kubectl apply -k k8s/stacks/portainer
```

### 2. Verify Pod & Service Status
```bash
kubectl get pods,svc,pvc -n portainer
```
Wait until `portainer-...` shows `1/1` `READY` and `Running`.

### 3. First-Time Login (Within 5 Minutes)
Open `https://<YOUR_NODE_IP>:30779` (accept the self-signed certificate warning) and create your admin account.

> [!NOTE]
> For security, Portainer locks out initial setup if no admin account is created within 5 minutes of first boot. If you miss the window, simply restart the pod:
> ```bash
> kubectl rollout restart deployment/portainer -n portainer
> ```

### 4. Manage Your `media` Stack Pods
After logging in, click **Get Started** -> select the **`local`** Kubernetes environment. From the left sidebar:
- **Namespaces**: Inspect `media` (and optionally enable/configure resource quotas or ingress settings).
- **Applications**: View Deployments (`radarr`, `sonarr`, `jellyfin`, `emby`, `dashy`, etc.), stream live Pod logs, open interactive container shells (`exec`), or restart/scale workloads.
- **Volumes**: Monitor `pvc-media-data` and per-app config PVCs.

---

## Tear Down
```bash
kubectl delete -k k8s/stacks/portainer
```

