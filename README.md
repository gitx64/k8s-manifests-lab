# Kubernetes Learning & Lab Manifests

This repository is a hands-on Kubernetes learning project containing declarative YAML manifests and notes for setting up a multi-node local cluster with [kind](https://kind.sigs.k8s.io/) (Kubernetes in Docker) and practicing core Kubernetes workloads, scheduling, controllers, and services.

## Repository Structure

Only tracked/non-ignored files are included below (see [`.gitignore`](.gitignore) for excluded local files and directories):

```text
.
├── .gitignore
├── README.md
├── deployments.md                              # Future homelab deployment ideas & challenges
└── manifests/
    ├── cluster-setup.yaml                      # Multi-node kind cluster configuration
    ├── namespace.yaml                          # Custom namespace definition (kubespace)
    ├── controllers/
    │   ├── cronjob.yaml                        # CronJob manifest stub (batch/v1)
    │   └── daemonset.yaml                      # Prometheus Node Exporter DaemonSet
    ├── pod-deployment/
    │   ├── affinity.yaml                       # Pod with nodeAffinity rule
    │   ├── deployment.yaml                     # Nginx Deployment (3 replicas)
    │   ├── multi-container-pod.yaml            # Pod with initContainers + ClusterIP Services
    │   ├── namespace-deployment.yaml           # Nginx Deployment scoped to kubespace namespace
    │   ├── nginx-pod-create.yaml               # Standalone Nginx Pod
    │   ├── replicaset.yaml                     # Nginx ReplicaSet (apps/v1)
    │   ├── replication-controller.yaml         # Nginx ReplicationController (v1)
    │   └── toleration.yaml                     # Pod with GPU taint toleration
    └── services/
        ├── clusterIp.yaml                      # ClusterIP Service for env=demo workloads
        └── nodeport.yaml                       # NodePort Service exposing port 30001
```

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

## 1. Multi-Node Cluster Setup & Contexts

[`manifests/cluster-setup.yaml`](manifests/cluster-setup.yaml) defines a 3-node `kind` cluster (`kind.x-k8s.io/v1alpha4`):
- **1 control-plane node** with `extraPortMappings` forwarding container port `30001` to host port `30001` (matching [`manifests/services/nodeport.yaml`](manifests/services/nodeport.yaml)).
- **2 worker nodes**.

Create the cluster:

```bash
kind create cluster --name kube-lab --config manifests/cluster-setup.yaml
# Optional: pin a specific Kubernetes node image from kind releases
# kind create cluster --image <kindest/node:tag> --name kube-lab --config manifests/cluster-setup.yaml
```

Inspect and switch `kubectl` contexts when working across multiple clusters:

```bash
kubectl config get-contexts
kubectl config use-context kind-kube-lab
kubectl get nodes
```

---

## 2. Namespaces

[`manifests/namespace.yaml`](manifests/namespace.yaml) creates a dedicated namespace named `kubespace`.

```bash
kubectl apply -f manifests/namespace.yaml
kubectl get namespaces
```

---

## 3. Pods, Controllers & Workload Manifests

### Standalone Pod (Imperative vs. Declarative)

- **Imperative:**

  ```bash
  kubectl run nginx-pod --image=nginx:latest --port=80
  ```

- **Declarative:** [`manifests/pod-deployment/nginx-pod-create.yaml`](manifests/pod-deployment/nginx-pod-create.yaml) creates Pod `nginx-pod` (`nginx:latest`, port `80`) with labels `env: demo` and `type: frontend`.

  ```bash
  kubectl apply -f manifests/pod-deployment/nginx-pod-create.yaml
  ```

### ReplicationController, ReplicaSet & Deployments

| Manifest | Kind (`apiVersion`) | Name | Replicas | Namespace | Purpose |
| :--- | :--- | :--- | :---: | :--- | :--- |
| [`replication-controller.yaml`](manifests/pod-deployment/replication-controller.yaml) | `ReplicationController` (`v1`) | `nginx-rc` | 3 | `default` | Legacy controller managing 3 `nginx:latest` pods |
| [`replicaset.yaml`](manifests/pod-deployment/replicaset.yaml) | `ReplicaSet` (`apps/v1`) | `nginx-rs` | 3 | `default` | Set-based selector (`matchLabels: env=demo`) managing 3 `nginx:latest` pods |
| [`deployment.yaml`](manifests/pod-deployment/deployment.yaml) | `Deployment` (`apps/v1`) | `nginx-deploy` | 3 | `default` | Declarative Nginx rollout in `default` namespace |
| [`namespace-deployment.yaml`](manifests/pod-deployment/namespace-deployment.yaml) | `Deployment` (`apps/v1`) | `nginx-deploy-demo` | 3 | `kubespace` | Same Nginx Deployment scoped to the `kubespace` namespace |

Apply any of these manifests:

```bash
kubectl apply -f manifests/pod-deployment/deployment.yaml

# Ensure manifests/namespace.yaml is applied first for the namespaced deployment
kubectl apply -f manifests/pod-deployment/namespace-deployment.yaml
kubectl get deployments -n kubespace
```

### Init Containers & Multi-Document Manifest

[`manifests/pod-deployment/multi-container-pod.yaml`](manifests/pod-deployment/multi-container-pod.yaml) defines three resources in one file:
1. **`Pod` (`batch`)**: Runs `busybox:1.28` with environment variable `FIRSTNAME=Astik`, blocked at startup by two `initContainers` (`init` and `init2`) that poll DNS (`nslookup`) until `multiservice.default.svc.cluster.local` and `multidb.default.svc.cluster.local` resolve.
2. **`Service` (`multiservice`)**: `ClusterIP` on port `80` selecting `name: batch`.
3. **`Service` (`multidb`)**: `ClusterIP` on port `80` selecting `name: batch`.

```bash
kubectl apply -f manifests/pod-deployment/multi-container-pod.yaml
kubectl get pods,svc
```

### Scheduling: Node Affinity & Tolerations

- **Node Affinity** ([`manifests/pod-deployment/affinity.yaml`](manifests/pod-deployment/affinity.yaml)): Pod `redis-affinity` (`redis`, `imagePullPolicy: IfNotPresent`) requires scheduling on Linux nodes via `requiredDuringSchedulingIgnoredDuringExecution` (`kubernetes.io/os In ['linux']`).
- **Tolerations** ([`manifests/pod-deployment/toleration.yaml`](manifests/pod-deployment/toleration.yaml)): Pod `redis-toleration` (`redis`) tolerates nodes tainted with `gpu=true:NoSchedule`.

```bash
kubectl apply -f manifests/pod-deployment/affinity.yaml
kubectl apply -f manifests/pod-deployment/toleration.yaml
```

### DaemonSet & CronJob (`manifests/controllers/`)

- **DaemonSet** ([`manifests/controllers/daemonset.yaml`](manifests/controllers/daemonset.yaml)): Deploys `node-exporter` (`prom/node-exporter:latest`) across cluster nodes exposing TCP port `9100`.
- **CronJob** ([`manifests/controllers/cronjob.yaml`](manifests/controllers/cronjob.yaml)): Work-in-progress `batch/v1` `CronJob` skeleton named `cron` (has `metadata`, empty `spec` awaiting `schedule` and `jobTemplate`).

```bash
kubectl apply -f manifests/controllers/daemonset.yaml
kubectl get daemonsets
```

---

## 4. Services (`manifests/services/`)

Both Service manifests target pods matching `selector: env: demo` (such as `nginx-pod`, `nginx-rs`, or `nginx-deploy`) on port `80`:

- **ClusterIP** ([`manifests/services/clusterIp.yaml`](manifests/services/clusterIp.yaml)): Creates internal service `clusterip-svc` (`port: 80` -> `targetPort: 80`).
- **NodePort** ([`manifests/services/nodeport.yaml`](manifests/services/nodeport.yaml)): Creates `nodeport-svc` exposing `nodePort: 30001` (`port: 80` -> `targetPort: 80`). Because [`manifests/cluster-setup.yaml`](manifests/cluster-setup.yaml) maps container port `30001` to host port `30001`, the service is reachable from the host at `http://localhost:30001`.

```bash
kubectl apply -f manifests/services/clusterIp.yaml
kubectl apply -f manifests/services/nodeport.yaml
kubectl get svc
```

---

## 5. Planned Ideas & Homelab Notes

See [`deployments.md`](deployments.md) for upcoming exploration notes, including:
- MetalLB network load balancing in `kind`
- Ingress controllers (Nginx, Traefik) and `cert-manager` for TLS certificates
- Self-hosted homelab workloads (Nginx, Grafana, Prometheus, dashboards, automation tools)
- Storage, backup, and restore considerations
