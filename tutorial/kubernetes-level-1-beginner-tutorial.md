# Kubernetes from Scratch: A Complete Hands-On Tutorial Using `level-1-beginner`

This tutorial teaches core Kubernetes concepts from the ground up using a real, working homelab deployment—the 15-service **Media Stack** in [`k8s/stacks/media-stack/level-1-beginner/`](../k8s/stacks/media-stack/level-1-beginner/)—as your live reference.

Instead of toy `nginx` examples, every concept below is explained directly through the actual YAML manifests you will deploy: namespaces, ConfigMaps, Secrets, PersistentVolumes, Deployments, Services, CoreDNS, security hardening, health probes, Kustomize, and day-2 debugging.

---

## Table of Contents

1. [Architecture Overview: What You Are Building](#1-architecture-overview-what-you-are-building)
2. [Anatomy of a Kubernetes Manifest](#2-anatomy-of-a-kubernetes-manifest)
3. [Namespaces: Isolating Your Stack (`00-namespace.yaml`)](#3-namespaces-isolating-your-stack-00-namespaceyaml)
4. [Configuration & Secrets (`01-configmap-and-secrets.yaml`)](#4-configuration--secrets-01-configmap-and-secretsyaml)
5. [Storage: PVs, PVCs, Access Modes & Volumes (`02-storage.yaml`)](#5-storage-pvs-pvcs-access-modes--volumes-02-storageyaml)
6. [Workloads: Pods, ReplicaSets & Deployments](#6-workloads-pods-replicasets--deployments)
7. [Networking: Services, NodePorts & CoreDNS](#7-networking-services-nodeports--coredns)
8. [Hardening & Reliability: SecurityContext, Probes & Resources (`dashy.yaml` & `profilarr.yaml`)](#8-hardening--reliability-securitycontext-probes--resources-dashyyaml--profilarryaml)
9. [Packaging & Deploying with Kustomize (`kustomization.yaml`)](#9-packaging--deploying-with-kustomize-kustomizationyaml)
10. [Hands-On Deployment Walkthrough](#10-hands-on-deployment-walkthrough)
11. [Day-2 Operations & Essential `kubectl` Cheat Sheet](#11-day-2-operations--essential-kubectl-cheat-sheet)
12. [Troubleshooting Playbook & Real-World Gotchas](#12-troubleshooting-playbook--real-world-gotchas)
13. [Service Reference Matrix](#13-service-reference-matrix)
14. [Next Steps: Moving Beyond Level 1](#14-next-steps-moving-beyond-level-1)

---

## 1. Architecture Overview: What You Are Building

In Kubernetes, you do **not** cram 15 applications into one giant container or one giant Pod. The `level-1-beginner` stack follows the foundational rule:

> **1 Application = 1 Deployment = 1 Pod (+ 1 Service if it accepts network traffic)**

Each application gets:
- Its own **Pod** (isolated network namespace, filesystem, and restart lifecycle).
- Its own dedicated **ReadWriteOnce (`RWO`) PVC** for its `/config` directory (SQLite databases and app settings).
- Shared access to a single **ReadWriteMany (`RWX`) PVC** (`pvc-media-data`) for `/data` (downloads, movies, and TV shows) when it needs to read or write media files.
- A **Service** (`NodePort` for browser-accessible UIs, `ClusterIP` for internal-only proxies, or **no Service** for background workers).

```mermaid
flowchart TB
    User["User Browser<br/>http://&lt;NODE_IP&gt;:&lt;NODE_PORT&gt;"]

    subgraph NS["Namespace: media"]
        subgraph UI["External Access (NodePort Services)"]
            Dashy["dashy :30400 -> 8080"]
            Emby["emby :30896 -> 8096"]
            Jellyfin["jellyfin :30996 -> 8096"]
            Jellyseerr["jellyseerr :30505 -> 5055"]
            Stremio["stremio-server :31470 -> 11470"]
            Sonarr["sonarr :30898 -> 8989"]
            Radarr["radarr :30787 -> 7878"]
            Prowlarr["prowlarr :30969 -> 9696"]
            Bazarr["bazarr :30676 -> 6767"]
            Profilarr["profilarr :30686 -> 6868"]
            Qbit["qbittorrent :30880 -> 8080"]
            Sab["sabnzbd :30881 -> 8080"]
            Qui["qui :30747 -> 7476"]
        end

        subgraph Internal["Internal-Only & Background Workloads"]
            Flare["flaresolverr (ClusterIP :8191)"]
            Unpackerr["unpackerr (Worker - No Service)"]
        end

        subgraph Config["Configuration & Storage"]
            CM["ConfigMap: media-common-env<br/>ConfigMap: dashy-conf"]
            Sec["Secret: media-secrets"]
            SharedPVC["PVC: pvc-media-data (RWX 1Ti)"]
            AppPVCs["14x App Config PVCs (RWO 1Gi-10Gi)"]
        end
    end

    HostFS["Host Disk<br/>/mnt/storage/media<br/>(PV: pv-media-data)"]

    User --> UI
    Prowlarr -->|"http://flaresolverr:8191"| Flare
    Unpackerr -->|"http://sonarr:8989<br/>http://radarr:7878"| Sonarr
    Unpackerr --> Radarr
    Jellyseerr -->|"http://emby:8096"| Emby
    Jellyseerr -->|"http://jellyfin:8096"| Jellyfin
    Sonarr -->|"http://qbittorrent:8080<br/>http://sabnzbd:8080"| Qbit
    Radarr --> Sab
    SharedPVC --> HostFS
```

### Why Separate Pods Matter (The Port 8080 Example)
Notice in [`qbittorrent.yaml`](../k8s/stacks/media-stack/level-1-beginner/qbittorrent.yaml) and [`sabnzbd.yaml`](../k8s/stacks/media-stack/level-1-beginner/sabnzbd.yaml) (and [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml)): **all three containers listen on port `8080` internally**.

Because every Pod in Kubernetes gets its own IP address and network namespace, there is **zero port collision** inside the cluster:
- `dashy` listens on `<dashy-pod-ip>:8080` and is exposed externally on NodePort `30400`.
- `qbittorrent` listens on `<qbittorrent-pod-ip>:8080` and is exposed externally on NodePort `30880`.
- `sabnzbd` listens on `<sabnzbd-pod-ip>:8080` and is exposed externally on NodePort `30881`.

---

## 2. Anatomy of a Kubernetes Manifest

Every Kubernetes resource is a declarative YAML object describing **desired state**. Kubernetes controllers continuously reconcile the cluster's actual state to match what you declare.

Every manifest has four top-level fields:

| Field | Purpose | Example from `level-1-beginner` |
| :--- | :--- | :--- |
| `apiVersion` | Which Kubernetes API group & version defines this object. | `v1` (core resources: Namespace, Service, ConfigMap, Secret, PV, PVC), `apps/v1` (Deployment) |
| `kind` | The type of resource to create. | `Namespace`, `Deployment`, `Service`, `PersistentVolumeClaim` |
| `metadata` | Identity of the object: `name`, `namespace`, and `labels`. | `name: radarr`, `namespace: media` |
| `spec` | The desired state (containers, ports, volumes, replicas). *(ConfigMaps/Secrets use `data` / `stringData` instead of `spec`.)* | `replicas: 1`, `containers: [...]` |

### Multi-Document YAML Files (`---`)
A single `.yaml` file can define multiple Kubernetes resources separated by `---`. For example:
- [`radarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/radarr.yaml) contains **two** objects: a `Deployment` and a `Service`.
- [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml) contains **three** objects: a `ConfigMap`, a `Deployment`, and a `Service`.
- [`02-storage.yaml`](../k8s/stacks/media-stack/level-1-beginner/02-storage.yaml) contains **sixteen** objects: 1 `PersistentVolume` and 15 `PersistentVolumeClaim`s.

### Standard Labels
Throughout `level-1-beginner`, resources follow the official Kubernetes recommended label convention:
```yaml
labels:
  app.kubernetes.io/name: radarr
  app.kubernetes.io/part-of: media-stack
```
Labels are not just documentation—they are the glue that powers:
- `Deployment` -> `Pod` ownership (`selector.matchLabels`).
- `Service` -> `Pod` traffic routing (`spec.selector`).
- Bulk `kubectl` queries, e.g., `kubectl get all -n media -l app.kubernetes.io/part-of=media-stack`.

---

## 3. Namespaces: Isolating Your Stack (`00-namespace.yaml`)

Reference file: [`00-namespace.yaml`](../k8s/stacks/media-stack/level-1-beginner/00-namespace.yaml)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: media
  labels:
    app.kubernetes.io/part-of: media-stack
```

### What a Namespace Does
A **Namespace** is a virtual cluster inside your physical cluster. Putting the entire media stack into `namespace: media`:
1. **Prevents name collisions** with other homelab stacks (e.g., monitoring, home automation, databases).
2. **Scopes DNS names** so `http://sonarr:8989` resolves automatically for every Pod in `media`.
3. **Simplifies cleanup and inspection**: you can view everything with `kubectl get all -n media` or tear down the entire stack with `kubectl delete namespace media`.

### Namespaced vs. Cluster-Scoped Resources
Not every Kubernetes object lives inside a namespace:
- **Namespaced** (has `metadata.namespace: media`): `Deployment`, `Pod`, `Service`, `ConfigMap`, `Secret`, `PersistentVolumeClaim`.
- **Cluster-scoped** (no `namespace` field): `Namespace` (`00-namespace.yaml`) and `PersistentVolume` (`pv-media-data` in `02-storage.yaml`).

> [!NOTE]
> Because `PersistentVolume` is cluster-scoped, deleting the `media` namespace will delete `pvc-media-data`, **not** `pv-media-data` or your underlying files on disk.

---

## 4. Configuration & Secrets (`01-configmap-and-secrets.yaml`)

Reference file: [`01-configmap-and-secrets.yaml`](../k8s/stacks/media-stack/level-1-beginner/01-configmap-and-secrets.yaml)

Hardcoding timezone, user IDs, or API keys into every Deployment YAML makes maintenance painful and leaks credentials into version control. Kubernetes separates configuration into **ConfigMaps** (non-sensitive) and **Secrets** (sensitive).

### 4.1 ConfigMap for Shared Environment Variables
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: media-common-env
  namespace: media
  labels:
    app.kubernetes.io/part-of: media-stack
data:
  TZ: "America/New_York"
  TIMEZONE: "America/New_York"
  PUID: "1000"
  PGID: "1000"
```

There are **three ways** `level-1-beginner` consumes ConfigMaps—you should know all three:

#### Pattern A: Bulk-inject every key with `envFrom`
Used in [`radarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/radarr.yaml), [`sonarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/sonarr.yaml), [`qbittorrent.yaml`](../k8s/stacks/media-stack/level-1-beginner/qbittorrent.yaml), [`sabnzbd.yaml`](../k8s/stacks/media-stack/level-1-beginner/sabnzbd.yaml), [`prowlarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/prowlarr.yaml), [`bazarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/bazarr.yaml), [`jellyseerr.yaml`](../k8s/stacks/media-stack/level-1-beginner/jellyseerr.yaml), [`jellyfin.yaml`](../k8s/stacks/media-stack/level-1-beginner/jellyfin.yaml), and [`profilarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/profilarr.yaml):
```yaml
envFrom:
  - configMapRef:
      name: media-common-env
```
Every key in `media-common-env` (`TZ`, `TIMEZONE`, `PUID`, `PGID`) becomes an environment variable inside the container. This is ideal for LinuxServer.io images that all share the same convention.

#### Pattern B: Selectively inject a single key with `configMapKeyRef`
Used in [`emby.yaml`](../k8s/stacks/media-stack/level-1-beginner/emby.yaml), [`flaresolverr.yaml`](../k8s/stacks/media-stack/level-1-beginner/flaresolverr.yaml), and [`unpackerr.yaml`](../k8s/stacks/media-stack/level-1-beginner/unpackerr.yaml):
```yaml
env:
  - name: TZ
    valueFrom:
      configMapKeyRef:
        name: media-common-env
        key: TZ
```
Why? Emby uses `UID`/`GID`/`GIDLIST` instead of `PUID`/`PGID`, and FlareSolverr/Unpackerr only need `TZ`. Selective injection keeps the container's environment clean.

#### Pattern C: Mount a ConfigMap as a file inside the container
Used in [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dashy-conf
  namespace: media
data:
  conf.yml: |
    pageInfo:
      title: Homelab Media Stack
    # ... full YAML configuration file ...
```
Then an `initContainer` (`render-dashy-config`) reads the node's IP via the **Kubernetes Downward API** (`status.hostIP`), substitutes `__NODE_IP__` in `conf.yml`, and writes the rendered file to a shared `emptyDir` mounted read-only in Dashy at `/app/user-data`:
```yaml
initContainers:
  - name: render-dashy-config
    image: busybox:1.36
    env:
      - name: NODE_IP
        valueFrom:
          fieldRef:
            fieldPath: status.hostIP
    command: ["sh", "-c", 'sed "s/__NODE_IP__/${NODE_IP}/g" /template/conf.yml > /rendered/conf.yml']
    volumeMounts:
      - name: config-template
        mountPath: /template
        readOnly: true
      - name: config-rendered
        mountPath: /rendered
```
Dashy then mounts `config-rendered` at `/app/user-data` (`readOnly: true`). Its config stays **immutable and version-controlled** with zero hardcoded IPs!

---

### 4.2 Secrets for Sensitive Values
From [`01-configmap-and-secrets.yaml`](../k8s/stacks/media-stack/level-1-beginner/01-configmap-and-secrets.yaml):
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: media-secrets
  namespace: media
  labels:
    app.kubernetes.io/part-of: media-stack
type: Opaque
stringData:
  SONARR_API_KEY: "replace_with_your_sonarr_api_key"
  RADARR_API_KEY: "replace_with_your_radarr_api_key"
```

- **`type: Opaque`**: The default key-value Secret type for arbitrary user data.
- **`stringData` vs `data`**: `data` requires you to manually base64-encode every value; `stringData` lets you write plain text and Kubernetes automatically base64-encodes it when stored in etcd.

Consumed in [`unpackerr.yaml`](../k8s/stacks/media-stack/level-1-beginner/unpackerr.yaml) via `secretKeyRef`:
```yaml
- name: UN_SONARR_0_API_KEY
  valueFrom:
    secretKeyRef:
      name: media-secrets
      key: SONARR_API_KEY
- name: UN_RADARR_0_API_KEY
  valueFrom:
    secretKeyRef:
      name: media-secrets
      key: RADARR_API_KEY
```

> [!WARNING]
> **Base64 is encoding, not encryption.** Never commit real API keys in plaintext `stringData` to a public Git repository. In Level 1, edit `01-configmap-and-secrets.yaml` locally before applying (or create the secret imperatively with `kubectl create secret generic`). For GitOps workflows, use Sealed Secrets, SOPS, or External Secrets Operator.

---

## 5. Storage: PVs, PVCs, Access Modes & Volumes (`02-storage.yaml`)

Reference file: [`02-storage.yaml`](../k8s/stacks/media-stack/level-1-beginner/02-storage.yaml)

Containers are **ephemeral**—when a Pod restarts or is recreated, anything written to the container's writable layer is gone. Kubernetes solves this with two decoupled abstractions:
- **PersistentVolume (`PV`)**: A piece of actual storage in the cluster (a local host path, an NFS share, a Longhorn/Ceph block volume, etc.).
- **PersistentVolumeClaim (`PVC`)**: A request for storage by a workload ("give me 5Gi of `ReadWriteOnce` storage").

Think of a `PV` as a physical disk and a `PVC` as a voucher that binds a Pod to that disk.

### 5.1 Access Modes: `RWO` vs `RWX`
| Access Mode | Abbreviation | Meaning | Used in `level-1-beginner` For |
| :--- | :--- | :--- | :--- |
| `ReadWriteOnce` | **RWO** | Can be mounted read-write by a **single node** at a time. | Per-app `/config` directories (14 PVCs: `radarr-config`, `sonarr-config`, `emby-config`, `jellyfin-config`, etc.) containing SQLite databases. |
| `ReadWriteMany` | **RWX** | Can be mounted read-write by **multiple nodes/Pods simultaneously**. | Shared `/data` media library (`pvc-media-data`) accessed concurrently by qBittorrent, SABnzbd, Radarr, Sonarr, Bazarr, Unpackerr, Emby, and Jellyfin. |

### 5.2 Static Provisioning: The Shared Media Volume (`pv-media-data` + `pvc-media-data`)
In [`02-storage.yaml`](../k8s/stacks/media-stack/level-1-beginner/02-storage.yaml), the shared media library is **statically provisioned** using a `hostPath` PV:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-media-data
  labels:
    type: local-storage
    app.kubernetes.io/part-of: media-stack
spec:
  storageClassName: ""
  capacity:
    storage: 1Ti
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /mnt/storage/media
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-media-data
  namespace: media
  labels:
    app.kubernetes.io/part-of: media-stack
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Ti
  volumeName: pv-media-data
```

Key fields explained:
- `storageClassName: ""`: Explicitly opts out of the cluster's default dynamic provisioner so this PVC binds strictly to our manually created PV.
- `volumeName: pv-media-data`: Pins `pvc-media-data` directly to `pv-media-data`.
- `persistentVolumeReclaimPolicy: Retain`: **Crucial safety net.** Even if you delete `pvc-media-data`, Kubernetes will **not** delete your movies and TV shows in `/mnt/storage/media`.
- `hostPath.path`: Points to a real directory on the single Kubernetes node. *(Limitation: `hostPath` only works cleanly on a single-node cluster like k3s/minikube. Multi-node clusters should use NFS, SMB, or Longhorn RWX.)*

### 5.3 Dynamic Provisioning: Per-App Config PVCs
All 14 application config PVCs look like this:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: radarr-config
  namespace: media
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```
Notice there is **no matching `PersistentVolume`** in `02-storage.yaml` and **no `storageClassName` field**! When `storageClassName` is omitted, Kubernetes uses the cluster's **default `StorageClass`** (for example, `local-path` on k3s) to dynamically create a `PV` automatically when a Pod mounts the PVC.

> [!TIP]
> You can check your cluster's default StorageClass with `kubectl get storageclass`. Look for `(default)` next to the name.

### 5.4 Mounting Volumes & `subPath` (`emby.yaml`)
Most apps mount `pvc-media-data` directly at `/data` (which enables instant hardlinks/atomic moves between `/data/torrents` and `/data/media`, following TRaSH Guides best practices).

However, [`emby.yaml`](../k8s/stacks/media-stack/level-1-beginner/emby.yaml) demonstrates **`subPath`**—mounting two different subdirectories of the *same* PVC to two different paths inside the container:
```yaml
volumeMounts:
  - name: config
    mountPath: /config
  - name: media
    mountPath: /mnt/share1
    subPath: tv
  - name: media
    mountPath: /mnt/share2
    subPath: movies
volumes:
  - name: config
    persistentVolumeClaim:
      claimName: emby-config
  - name: media
    persistentVolumeClaim:
      claimName: pvc-media-data
```
This maps `/mnt/storage/media/tv` -> `/mnt/share1` and `/mnt/storage/media/movies` -> `/mnt/share2` inside Emby without creating separate PVCs.

### 5.5 Ephemeral Scratch Storage with `emptyDir` (`dashy.yaml`)
In [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml), the container runs with `readOnlyRootFilesystem: true`, so it cannot write temporary files to `/tmp`. Adding an `emptyDir` volume gives the Pod a bounded scratch directory that lives and dies with the Pod:
```yaml
volumeMounts:
  - name: tmp
    mountPath: /tmp
volumes:
  - name: tmp
    emptyDir:
      sizeLimit: 64Mi
```

---

## 6. Workloads: Pods, ReplicaSets & Deployments

You almost never create a bare `Pod` directly. Instead, you create a **`Deployment`**, which manages a **`ReplicaSet`**, which ensures the desired number of **`Pod`s** stay running. If a container crashes or a node reboots, the Deployment controller automatically recreates the Pod.

Let's dissect a canonical Deployment from [`radarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/radarr.yaml):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: radarr
  namespace: media
  labels:
    app.kubernetes.io/name: radarr
    app.kubernetes.io/part-of: media-stack
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app.kubernetes.io/name: radarr
  template:
    metadata:
      labels:
        app.kubernetes.io/name: radarr
        app.kubernetes.io/part-of: media-stack
    spec:
      containers:
        - name: radarr
          image: lscr.io/linuxserver/radarr:latest
          envFrom:
            - configMapRef:
                name: media-common-env
          ports:
            - name: http
              containerPort: 7878
          volumeMounts:
            - name: config
              mountPath: /config
            - name: data
              mountPath: /data
      volumes:
        - name: config
          persistentVolumeClaim:
            claimName: radarr-config
        - name: data
          persistentVolumeClaim:
            claimName: pvc-media-data
```

### 6.1 The `selector` <-> `template.metadata.labels` Contract
- `spec.selector.matchLabels` tells the Deployment **which Pods it owns**.
- `spec.template.metadata.labels` stamps those labels onto every Pod the Deployment creates.
- **Rule**: `template.metadata.labels` **must** contain every label listed in `selector.matchLabels`, or the Kubernetes API server rejects the manifest.

### 6.2 Update Strategy: `Recreate` vs `RollingUpdate`
Look closely at `spec.strategy.type: Recreate` across almost every Deployment in `level-1-beginner`—and notice that [`flaresolverr.yaml`](../k8s/stacks/media-stack/level-1-beginner/flaresolverr.yaml) **omits** it!

Why?
- **`RollingUpdate` (the Kubernetes default)**: Starts the **new** Pod *before* terminating the **old** Pod for zero-downtime updates. This works great for stateless apps like **FlareSolverr** (which has no PVC).
- **`Recreate`**: Terminates the **old** Pod completely *before* starting the **new** Pod.

For stateful homelab apps with **`ReadWriteOnce` PVCs and SQLite databases** (Radarr, Sonarr, Emby, qBittorrent, etc.), `RollingUpdate` causes two nasty problems:
1. **Multi-Attach deadlock**: On block-storage CSI drivers, the new Pod cannot attach the `RWO` volume while the old Pod still holds it—causing the rollout to hang forever.
2. **SQLite database corruption/locks**: Two instances writing to the same `radarr.db` simultaneously will lock or corrupt the database.

Setting `strategy.type: Recreate` guarantees only one Pod touches `/config` at a time.

### 6.3 Worker Pattern (No Service): `unpackerr.yaml`
[`unpackerr.yaml`](../k8s/stacks/media-stack/level-1-beginner/unpackerr.yaml) defines **only a Deployment—no `Service`**. Unpackerr is an outbound-only background daemon: it polls Sonarr (`http://sonarr:8989`) and Radarr (`http://radarr:7878`), extracts downloaded `.rar`/`.zip` archives in `/data`, and never listens for incoming HTTP requests. If nothing calls into a Pod, it does not need a `Service`.

### 6.4 Overriding Container Entrypoints & `enableServiceLinks` (`profilarr.yaml`)
[`profilarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/profilarr.yaml) illustrates two practical Kubernetes escape hatches you will eventually need in real clusters:

```yaml
spec:
  enableServiceLinks: false
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: profilarr
      image: santiagosayshey/profilarr:latest
      # Bypass gosu in entrypoint.sh (which hangs on this node) and launch gunicorn directly as 1000:1000
      command:
        - gunicorn
        - --bind
        - 0.0.0.0:6868
        - --timeout
        - "600"
        - "app.main:create_app()"
```

1. **`command` (overrides Docker `ENTRYPOINT`)**: Because `securityContext` already runs the container directly as UID/GID `1000:1000`, `profilarr.yaml` bypasses the image's default `entrypoint.sh` (which tries to drop privileges via `gosu`) and launches `gunicorn` directly.
2. **`enableServiceLinks: false`**: By default, Kubernetes injects legacy environment variables for *every* Service in the namespace (e.g., `SONARR_PORT=tcp://10.43.x.x:8989`, `RADARR_SERVICE_HOST=...`). In a namespace with 13 Services, this can collide with application env vars (especially apps that read `<APP>_PORT` expecting an integer!). Setting `enableServiceLinks: false` disables that legacy injection while keeping DNS resolution working normally.

---

## 7. Networking: Services, NodePorts & CoreDNS

Pod IP addresses are **ephemeral**—every time a Pod restarts, it gets a brand-new IP. A Kubernetes **`Service`** solves this by giving a stable **Virtual IP (`ClusterIP`)** and **DNS name** that automatically routes traffic to all healthy Pods matching `spec.selector`.

### 7.1 `ClusterIP` (Internal-Only Service): `flaresolverr.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: flaresolverr
  namespace: media
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: flaresolverr
  ports:
    - name: http
      port: 8191
      targetPort: 8191
```
- Only reachable from **inside** the cluster.
- Prowlarr connects to `http://flaresolverr:8191`.
- Never exposed to your LAN or browser, reducing attack surface.

### 7.2 `NodePort` (Direct LAN Access): `radarr.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: radarr
  namespace: media
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: radarr
  ports:
    - name: http
      port: 7878
      targetPort: 7878
      nodePort: 30787
```
Understanding the three port numbers:
- **`nodePort` (`30787`)**: Port opened on the Kubernetes node's IP (`30000`–`32767` range). You browse to `http://<NODE_IP>:30787`.
- **`port` (`7878`)**: Port exposed on the Service's internal `ClusterIP`. Other Pods call `http://radarr:7878`.
- **`targetPort` (`7878`)**: Port the container actually listens on inside the Pod (`containerPort`). Note that `targetPort` can also reference a **named port**, as in [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml) (`targetPort: http`).

### 7.3 Multi-Port & Multi-Protocol Services: `qbittorrent.yaml`
BitTorrent needs both TCP and UDP peer traffic alongside its HTTP WebUI. [`qbittorrent.yaml`](../k8s/stacks/media-stack/level-1-beginner/qbittorrent.yaml) exposes all three on a single Service:
```yaml
ports:
  - name: webui
    port: 8080
    targetPort: 8080
    nodePort: 30880
  - name: torrent-tcp
    port: 6881
    targetPort: 6881
    protocol: TCP
    nodePort: 30681
  - name: torrent-udp
    port: 6881
    targetPort: 6881
    protocol: UDP
    nodePort: 30682
```
*(Rule: whenever a Service defines more than one port, every port entry **must** have a unique `name`.)*

### 7.4 How Internal DNS (CoreDNS) Works
Every Service gets a DNS record managed automatically by CoreDNS:
- **Short name (same namespace)**: `<service-name>` -> e.g., `sonarr`, `radarr`, `qbittorrent`, `flaresolverr`.
- **Fully Qualified Domain Name (cross-namespace)**: `<service-name>.<namespace>.svc.cluster.local` -> e.g., `sonarr.media.svc.cluster.local`.

Look at how [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml) uses **both** external NodePort URLs and internal CoreDNS URLs on the exact same tile:
```yaml
- title: Sonarr
  url: http://__NODE_IP__:30898      # Replaced with status.hostIP at Pod start (opened by YOUR browser)
  statusCheck: true
  statusCheckUrl: http://sonarr:8989 # Checked by the Dashy Pod (internal CoreDNS)
```
Your laptop's browser cannot resolve `http://sonarr:8989`, so `url` uses the node IP and NodePort. Meanwhile, Dashy's backend status checker runs *inside* the `media` namespace, so `statusCheckUrl` uses the fast, internal ClusterIP DNS name `http://sonarr:8989`!

---

## 8. Hardening & Reliability: SecurityContext, Probes & Resources (`dashy.yaml` & `profilarr.yaml`)

While most Level 1 manifests stay minimal for readability, [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml) demonstrates **production-grade Kubernetes Pod hardening**. Study lines 153–205 of `dashy.yaml` closely—these are the exact best practices you will apply to your other services as you level up.

### 8.1 `securityContext` (Pod-Level & Container-Level)
```yaml
spec:
  automountServiceAccountToken: false
  securityContext:             # Pod-level defaults
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: dashy
      securityContext:         # Container-level restrictions
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

| Setting | What It Protects Against |
| :--- | :--- |
| `automountServiceAccountToken: false` | Prevents the Pod from receiving a Kubernetes API bearer token it does not need. |
| `runAsNonRoot: true` + `runAsUser: 1000` | Guarantees the container process never runs as UID `0` (root). |
| `fsGroup: 1000` | Ensures mounted volumes are group-owned by GID `1000` so the non-root process can read/write them. |
| `seccompProfile.type: RuntimeDefault` | Blocks dangerous Linux syscalls using the container runtime's default seccomp filter. |
| `allowPrivilegeEscalation: false` | Prevents child processes from gaining more privileges than their parent (e.g., via `setuid` binaries). |
| `readOnlyRootFilesystem: true` | Makes the container's root filesystem immutable—malware cannot drop binaries or modify app files. (Paired with `emptyDir` on `/tmp`.) |
| `capabilities.drop: [ALL]` | Strips all Linux kernel capabilities (like `NET_RAW`, `CHOWN`, `SYS_ADMIN`). |

### 8.2 Resource `requests` and `limits`
```yaml
resources:
  requests:
    cpu: "50m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```
- **`requests`**: Guaranteed minimum resources used by the **scheduler** to decide if a node has enough room to place the Pod (`50m` = 0.05 CPU cores = 5% of one core).
- **`limits`**: Hard ceiling. If a container exceeds its CPU limit, it is **throttled**; if it exceeds its memory limit, the Linux kernel kills it with **`OOMKilled`** (Exit Code `137`).

### 8.3 Health Checks: `livenessProbe` vs `readinessProbe`
```yaml
livenessProbe:
  httpGet:
    path: /
    port: http
  initialDelaySeconds: 20
  periodSeconds: 15
  timeoutSeconds: 5
readinessProbe:
  httpGet:
    path: /
    port: http
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 5
```
- **`readinessProbe`** ("Is this Pod ready to receive traffic?"): If it fails, Kubernetes removes the Pod's IP from the `Service` endpoints—it does **not** restart the container.
- **`livenessProbe`** ("Is this Pod deadlocked or broken?"): If it fails consecutively, `kubelet` **kills and restarts** the container automatically.
- `initialDelaySeconds` gives the app time to boot before probes start firing.

---

## 9. Packaging & Deploying with Kustomize (`kustomization.yaml`)

Reference file: [`kustomization.yaml`](../k8s/stacks/media-stack/level-1-beginner/kustomization.yaml)

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: media

resources:
  - 00-namespace.yaml
  - 01-configmap-and-secrets.yaml
  - 02-storage.yaml
  - dashy.yaml
  - stremio.yaml
  - qbittorrent.yaml
  - sabnzbd.yaml
  - radarr.yaml
  - sonarr.yaml
  - prowlarr.yaml
  - bazarr.yaml
  - jellyseerr.yaml
  - emby.yaml
  - jellyfin.yaml
  - unpackerr.yaml
  - profilarr.yaml
  - qui.yaml
  - flaresolverr.yaml
```

### Why Use Kustomize (Built Into `kubectl`)?
**Kustomize** is built directly into `kubectl` via the `-k` flag—no extra binary or Helm chart needed.
1. **Explicit ordering & inventory**: Only the files listed under `resources:` are applied, in a predictable manifest bundle (`00-namespace.yaml` first, then configs, then storage, then workloads).
2. **Dry-run rendering**: Run `kubectl kustomize .` to inspect the exact combined YAML before touching your cluster.
3. **Why NOT `kubectl apply -f .`?** Running `-f .` tells `kubectl` to send *every* `.yaml` file in the directory—including `kustomization.yaml` itself—to the Kubernetes API server, which fails because `kind: Kustomization` is a client-side build file, not a cluster resource. Always use **`kubectl apply -k .`**.

---

## 10. Hands-On Deployment Walkthrough

### Prerequisites
- A working Kubernetes cluster (single-node **k3s**, **kind**, **minikube**, or **microk8s**).
- `kubectl` configured and pointing to your cluster (`kubectl cluster-info` succeeds).
- A default `StorageClass` installed (`kubectl get storageclass` shows one marked `(default)`).

### Step 1: Prepare Your Host Media Directory
On your Kubernetes node, ensure the host directory referenced by `pv-media-data` exists and is owned by `1000:1000` (matching `PUID`/`PGID` in `01-configmap-and-secrets.yaml`):
```bash
sudo mkdir -p /mnt/storage/media/{torrents,usenet,movies,tv}
sudo chown -R 1000:1000 /mnt/storage/media
```
*(If your media lives at a different path, update `spec.hostPath.path` in [`02-storage.yaml`](../k8s/stacks/media-stack/level-1-beginner/02-storage.yaml).)*

### Step 2: Customize ConfigMap & Secrets
1. Open [`01-configmap-and-secrets.yaml`](../k8s/stacks/media-stack/level-1-beginner/01-configmap-and-secrets.yaml):
   - Set `TZ` and `TIMEZONE` to your local timezone (e.g., `Europe/London`, `America/New_York`).
   - Leave the placeholder API keys for now—you will generate real keys in Sonarr/Radarr after first boot and update this Secret.
2. *(Optional)* No IP edit is needed in [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml)—its `initContainer` automatically injects the node's `status.hostIP` into every `__NODE_IP__` link at startup.

### Step 3: Preview the Rendered Manifests
```bash
cd k8s/stacks/media-stack/level-1-beginner
kubectl kustomize . | less
```

### Step 4: Deploy the Entire Stack
```bash
kubectl apply -k .
```
Kubernetes will create the `media` namespace, ConfigMaps, Secret, PV, 15 PVCs, 15 Deployments, and 14 Services in one command.

### Step 5: Verify Every Layer
```bash
# 1. Verify PV and PVCs are Bound
kubectl get pv,pvc -n media

# 2. Watch Pods come up (Ctrl+C to exit)
kubectl get pods -n media -o wide -w

# 3. Verify Services and NodePorts
kubectl get svc -n media
```
Wait until all 15 Pods show `1/1` in the `READY` column and `Running` in `STATUS`.

### Step 6: Wire Up Inter-Service Connections
Open Dashy at `http://<YOUR_NODE_IP>:30400` and configure your apps using **internal Kubernetes DNS names**:
- In **Sonarr** (`:30898`) & **Radarr** (`:30787`):
  - Add qBittorrent download client -> Host: `qbittorrent`, Port: `8080`.
  - Add SABnzbd download client -> Host: `sabnzbd`, Port: `8080`.
  - Copy the API keys from **Settings -> General -> Security**, put them into `01-configmap-and-secrets.yaml`, run `kubectl apply -k .`, and restart Unpackerr:
    ```bash
    kubectl rollout restart deployment/unpackerr -n media
    ```
- In **Prowlarr** (`:30969`):
  - Add FlareSolverr proxy -> Host: `http://flaresolverr:8191`.
  - Connect Sonarr (`http://sonarr:8989`) and Radarr (`http://radarr:7878`).
- In **Jellyseerr** (`:30505`):
  - Connect Emby -> Host: `emby`, Port: `8096` (or Jellyfin -> Host: `jellyfin`, Port: `8096`).

---

## 11. Day-2 Operations & Essential `kubectl` Cheat Sheet

### Inspecting Resources
```bash
# Overview of Pods, Services, Deployments, ReplicaSets in the media namespace
kubectl get all -n media

# Full details and recent Events for a misbehaving Pod
kubectl describe pod -n media -l app.kubernetes.io/name=radarr

# Cluster events sorted chronologically (best starting point when anything goes wrong)
kubectl get events -n media --sort-by='.lastTimestamp'
```

### Logs & Interactive Debugging
```bash
# Stream live logs for a service
kubectl logs -n media -l app.kubernetes.io/name=qbittorrent -f

# View logs from the PREVIOUS crashed container instance (essential for CrashLoopBackOff)
kubectl logs -n media -l app.kubernetes.io/name=profilarr --previous

# Open a shell inside a running container
kubectl exec -it -n media deploy/radarr -- /bin/bash

# Test internal CoreDNS and HTTP reachability from inside another Pod
kubectl exec -it -n media deploy/prowlarr -- curl -I http://flaresolverr:8191
```

### Updating, Restarting & Scaling
```bash
# Re-apply after editing any YAML file
kubectl apply -k k8s/stacks/media-stack/level-1-beginner

# Force a Pod restart (e.g., after changing a ConfigMap or Secret)
kubectl rollout restart deployment/dashy -n media

# Temporarily stop a single app without deleting its YAML or PVC
kubectl scale deployment/stremio-server -n media --replicas=0

# Bring it back
kubectl scale deployment/stremio-server -n media --replicas=1
```

### Accessing a `ClusterIP`-Only Service Locally (`port-forward`)
Need to test `flaresolverr` from your laptop even though it has no `NodePort`?
```bash
kubectl port-forward -n media svc/flaresolverr 8191:8191
# Now visit http://localhost:8191 on your local machine
```

### Tearing Down the Stack
```bash
# Remove everything deployed by Kustomize (pv-media-data data on disk is Retained)
kubectl delete -k k8s/stacks/media-stack/level-1-beginner
```

---

## 12. Troubleshooting Playbook & Real-World Gotchas

### 1. Pod Stuck in `Pending`
Run `kubectl describe pod <pod-name> -n media` and check the `Events` section at the bottom:
- **`0/1 nodes are available: pod has unbound immediate PersistentVolumeClaims`**:
  - Run `kubectl get pvc -n media` to see which PVC is `Pending`.
  - If an app config PVC is `Pending`, your cluster likely has no default `StorageClass` (`kubectl get sc`).
  - If `pvc-media-data` is `Pending`, verify `pv-media-data` exists and its `storageClassName: ""`, `accessModes`, and `capacity` match `pvc-media-data`.

### 2. Pod Stuck in `CrashLoopBackOff`
The container starts and immediately exits.
1. Check logs: `kubectl logs -n media deploy/<app> --previous`.
2. Common causes in this stack:
   - **Permission denied on `/config` or `/data`**: Ensure `/mnt/storage/media` is owned by `1000:1000` (`PUID`/`PGID`).
   - **Read-only filesystem write failure**: If you add `readOnlyRootFilesystem: true` to another app, inspect which directory it tries to write to and mount an `emptyDir` there (just like `/tmp` in `dashy.yaml`).

### 3. ConfigMap or Secret Changes Didn't Take Effect
Environment variables injected via `envFrom` or `valueFrom` are **only read when a Pod starts**. Editing `01-configmap-and-secrets.yaml` and running `kubectl apply -k .` updates the ConfigMap/Secret in etcd, **not** running Pods. Always follow up with:
```bash
kubectl rollout restart deployment/<app> -n media
```
*(By contrast, ConfigMaps mounted as volumes—like `dashy-conf`—are automatically updated inside the container within ~60 seconds, though Dashy may still need a reload to re-read `conf.yml`.)*

### 4. Real-World DNS Gotcha Hidden in `level-1-beginner`!
Look closely at [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml) (line 67) versus [`stremio.yaml`](../k8s/stacks/media-stack/level-1-beginner/stremio.yaml) (line 44):
- In `stremio.yaml`, the Service is named **`stremio-server`**.
- In `dashy.yaml`, the status check URL is written as **`http://stremio:11470`**.

Because Kubernetes CoreDNS creates DNS records from **`Service.metadata.name`** (not the filename `stremio.yaml`), `http://stremio:11470` will fail DNS lookup with `ENOTFOUND`!
- **Fix**: Update `statusCheckUrl` in `dashy.yaml` to `http://stremio-server:11470` (or rename the Service to `stremio`), then re-apply.
- **Takeaway**: Whenever an internal service call fails, always verify the exact Service name with `kubectl get svc -n media`.

### 5. `Multi-Attach error for volume`
If you see `Multi-Attach error` on a Pod during an update, check that `spec.strategy.type: Recreate` is set on the Deployment. Without it, `RollingUpdate` tries to mount an `RWO` PVC onto two Pods simultaneously.

---

## 13. Service Reference Matrix

| Manifest | Deployment / Service Name | Internal Port(s) | Service Type | NodePort(s) | Storage Mounted |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`dashy.yaml`](../k8s/stacks/media-stack/level-1-beginner/dashy.yaml) | `dashy` | `8080` | `NodePort` | `30400` | `ConfigMap/dashy-conf` (`/app/user-data`), `emptyDir` (`/tmp`) |
| [`stremio.yaml`](../k8s/stacks/media-stack/level-1-beginner/stremio.yaml) | `stremio-server` | `11470`, `12470` | `NodePort` | `31470`, `31471` | `stremio-data` (`/root/.stremio-server`) |
| [`qbittorrent.yaml`](../k8s/stacks/media-stack/level-1-beginner/qbittorrent.yaml) | `qbittorrent` | `8080`, `6881` (TCP/UDP) | `NodePort` | `30880`, `30681`, `30682` | `qbittorrent-config` (`/config`), `pvc-media-data` (`/data`) |
| [`sabnzbd.yaml`](../k8s/stacks/media-stack/level-1-beginner/sabnzbd.yaml) | `sabnzbd` | `8080` | `NodePort` | `30881` | `sabnzbd-config` (`/config`), `pvc-media-data` (`/data`) |
| [`radarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/radarr.yaml) | `radarr` | `7878` | `NodePort` | `30787` | `radarr-config` (`/config`), `pvc-media-data` (`/data`) |
| [`sonarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/sonarr.yaml) | `sonarr` | `8989` | `NodePort` | `30898` | `sonarr-config` (`/config`), `pvc-media-data` (`/data`) |
| [`prowlarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/prowlarr.yaml) | `prowlarr` | `9696` | `NodePort` | `30969` | `prowlarr-config` (`/config`) |
| [`bazarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/bazarr.yaml) | `bazarr` | `6767` | `NodePort` | `30676` | `bazarr-config` (`/config`), `pvc-media-data` (`/data`) |
| [`jellyseerr.yaml`](../k8s/stacks/media-stack/level-1-beginner/jellyseerr.yaml) | `jellyseerr` | `5055` | `NodePort` | `30505` | `jellyseerr-config` (`/config`) |
| [`emby.yaml`](../k8s/stacks/media-stack/level-1-beginner/emby.yaml) | `emby` | `8096`, `8920` | `NodePort` | `30896`, `30920` | `emby-config` (`/config`), `pvc-media-data` (`subPath: tv`, `movies`) |
| [`jellyfin.yaml`](../k8s/stacks/media-stack/level-1-beginner/jellyfin.yaml) | `jellyfin` | `8096`, `8920` | `NodePort` | `30996`, `30921` | `jellyfin-config` (`/config`), `pvc-media-data` (`/data`) |
| [`profilarr.yaml`](../k8s/stacks/media-stack/level-1-beginner/profilarr.yaml) | `profilarr` | `6868` | `NodePort` | `30686` | `profilarr-config` (`/config`) |
| [`qui.yaml`](../k8s/stacks/media-stack/level-1-beginner/qui.yaml) | `qui` | `7476` | `NodePort` | `30747` | `qui-config` (`/config`) |
| [`flaresolverr.yaml`](../k8s/stacks/media-stack/level-1-beginner/flaresolverr.yaml) | `flaresolverr` | `8191` | `ClusterIP` | *Internal Only* | *Stateless (None)* |
| [`unpackerr.yaml`](../k8s/stacks/media-stack/level-1-beginner/unpackerr.yaml) | `unpackerr` | *None* | *No Service* | *N/A* | `unpackerr-config` (`/config`), `pvc-media-data` (`/data`) |

---

## 14. Next Steps: Moving Beyond Level 1

Once you are comfortable deploying, inspecting, and debugging `level-1-beginner`, you will notice a few intentional limitations:
- Memorizing 13 different `NodePort` numbers (`:30898`, `:30787`, `:30400`) gets old fast.
- `hostPath` ties your media volume to a single node.
- Most workloads still lack `resources`, `securityContext`, and health probes (unlike `dashy.yaml`).
- Images use `:latest` tags instead of pinned versions.

When you are ready to solve all of these, explore:
- [`k8s/stacks/media-stack/level-2-intermediate/`](../k8s/stacks/media-stack/level-2-intermediate/): Ingress routing (`sonarr.home.lab`), Kustomize base & overlays, dynamic RWX storage, health probes, and hardened security contexts.
- [`doc/docker-compose-to-kubernetes.md`](../doc/docker-compose-to-kubernetes.md): The full 3-level migration guide covering Level 3 production topics (Gluetun VPN sidecar kill-switch, GPU transcoding passthrough, Argo CD GitOps, and `cert-manager` TLS).

