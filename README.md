# Kubernetes Learning & Lab Manifests

This repository is a hands-on Kubernetes learning project containing declarative YAML manifests and notes for setting up a multi-node local cluster with [kind](https://kind.sigs.k8s.io/) (Kubernetes in Docker) and practicing core Kubernetes workloads, scheduling, resource limits, autoscaling, cluster add-ons, and services.

## Repository Structure

Only tracked/non-ignored files are included below (see [`.gitignore`](.gitignore) for excluded local files and directories):

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── deployments.md                                      # Future homelab deployment ideas & challenges
└── manifests/
    ├── addons/
    │   └── metric-server.yaml                          # Kubernetes Metrics Server (kube-system)
    ├── cluster/
    │   ├── declarative-namespace.yaml                  # Custom namespace definition (kubespace)
    │   └── kind-cluster.yaml                           # Multi-node kind cluster configuration
    ├── pods/
    │   ├── batch-init-pod.yaml                         # Pod with initContainers + ClusterIP Services
    │   └── nginx-pod.yaml                              # Standalone Nginx Pod
    ├── resources/
    │   └── resource-limits.yaml                        # Pod with memory requests and limits
    ├── scaling/
    │   └── hpa.yaml                                    # php-apache Deployment & Service for HPA testing
    ├── scheduling/
    │   ├── nginx-preferred-affinity.yaml               # Pod with preferred nodeAffinity rule
    │   ├── redis-node-affinity-pod.yaml                # Pod with required nodeAffinity rule
    │   └── redis-toleration-pod.yaml                   # Pod with GPU taint toleration
    ├── services/
    │   ├── clusterip-service.yaml                      # ClusterIP Service for env=demo workloads
    │   └── nodeport-service.yaml                       # NodePort Service exposing port 30001
    └── workloads/
        ├── cronjob-template.yaml                       # CronJob manifest stub (batch/v1)
        ├── nginx-deployment.yaml                       # Nginx Deployment (3 replicas)
        ├── nginx-kubespace-deployment.yaml             # Nginx Deployment scoped to kubespace namespace
        ├── nginx-replicaset.yaml                       # Nginx ReplicaSet (apps/v1)
        ├── nginx-replication-controller.yaml           # Nginx ReplicationController (v1)
        └── node-exporter-daemonset.yaml                # Prometheus Node Exporter DaemonSet
```

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

## 1. Multi-Node Cluster Setup & Namespaces (`manifests/cluster/`)

[`manifests/cluster/kind-cluster.yaml`](manifests/cluster/kind-cluster.yaml) defines a 3-node `kind` cluster (`kind.x-k8s.io/v1alpha4`):
- **1 control-plane node** with `extraPortMappings` forwarding container port `30001` to host port `30001` (matching [`manifests/services/nodeport-service.yaml`](manifests/services/nodeport-service.yaml)).
- **2 worker nodes**.

Create the cluster:

```bash
kind create cluster --name kube-lab --config manifests/cluster/kind-cluster.yaml
# Optional: pin a specific Kubernetes node image from kind releases
# kind create cluster --image <kindest/node:tag> --name kube-lab --config manifests/cluster/kind-cluster.yaml
```

Inspect and switch `kubectl` contexts when working across multiple clusters:

```bash
kubectl config get-contexts
kubectl config use-context kind-kube-lab
kubectl get nodes
```

Create the dedicated `kubespace` namespace using [`manifests/cluster/declarative-namespace.yaml`](manifests/cluster/declarative-namespace.yaml):

```bash
kubectl apply -f manifests/cluster/declarative-namespace.yaml
kubectl get namespaces
```

---

## 2. Cluster Add-ons (`manifests/addons/`)

- **Metrics Server** ([`manifests/addons/metric-server.yaml`](manifests/addons/metric-server.yaml)): Installs `metrics-server` (`v0.9.1`) into `kube-system` with the required `ServiceAccount`, RBAC (`ClusterRole`, `RoleBinding`, `ClusterRoleBinding`), `Service`, `Deployment`, and `APIService` (`v1beta1.metrics.k8s.io`), configured with `--kubelet-insecure-tls` for local clusters. Needed for `kubectl top` and Horizontal Pod Autoscaling.

```bash
kubectl apply -f manifests/addons/metric-server.yaml
kubectl get deployment metrics-server -n kube-system
```

---

## 3. Pods (`manifests/pods/`)

### Standalone Pod (Imperative vs. Declarative)

- **Imperative:**

  ```bash
  kubectl run nginx-pod --image=nginx:latest --port=80
  ```

- **Declarative:** [`manifests/pods/nginx-pod.yaml`](manifests/pods/nginx-pod.yaml) creates Pod `nginx-pod` (`nginx:latest`, port `80`) with labels `env: demo` and `type: frontend`.

  ```bash
  kubectl apply -f manifests/pods/nginx-pod.yaml
  ```

### Init Containers & Multi-Document Manifest

[`manifests/pods/batch-init-pod.yaml`](manifests/pods/batch-init-pod.yaml) defines three resources in one file:
1. **`Pod` (`batch`)**: Runs `busybox:1.28` with environment variable `FIRSTNAME=Astik`, blocked at startup by two `initContainers` (`init` and `init2`) that poll DNS (`nslookup`) until `multiservice.default.svc.cluster.local` and `multidb.default.svc.cluster.local` resolve.
2. **`Service` (`multiservice`)**: `ClusterIP` on port `80` selecting `name: batch`.
3. **`Service` (`multidb`)**: `ClusterIP` on port `80` selecting `name: batch`.

```bash
kubectl apply -f manifests/pods/batch-init-pod.yaml
kubectl get pods,svc
```

---

## 4. Workloads & Controllers (`manifests/workloads/`)

| Manifest | Kind (`apiVersion`) | Name | Replicas | Namespace | Purpose |
| :--- | :--- | :--- | :---: | :--- | :--- |
| [`nginx-replication-controller.yaml`](manifests/workloads/nginx-replication-controller.yaml) | `ReplicationController` (`v1`) | `nginx-rc` | 3 | `default` | Legacy controller managing 3 `nginx:latest` pods |
| [`nginx-replicaset.yaml`](manifests/workloads/nginx-replicaset.yaml) | `ReplicaSet` (`apps/v1`) | `nginx-rs` | 3 | `default` | Set-based selector (`matchLabels: env=demo`) managing 3 `nginx:latest` pods |
| [`nginx-deployment.yaml`](manifests/workloads/nginx-deployment.yaml) | `Deployment` (`apps/v1`) | `nginx-deploy` | 3 | `default` | Declarative Nginx rollout in `default` namespace |
| [`nginx-kubespace-deployment.yaml`](manifests/workloads/nginx-kubespace-deployment.yaml) | `Deployment` (`apps/v1`) | `nginx-deploy-demo` | 3 | `kubespace` | Same Nginx Deployment scoped to the `kubespace` namespace |
| [`node-exporter-daemonset.yaml`](manifests/workloads/node-exporter-daemonset.yaml) | `DaemonSet` (`apps/v1`) | `node-exporter` | 1/node | `default` | Runs `prom/node-exporter:latest` on cluster nodes (TCP port `9100`) |
| [`cronjob-template.yaml`](manifests/workloads/cronjob-template.yaml) | `CronJob` (`batch/v1`) | `cron` | — | `default` | Work-in-progress `CronJob` skeleton (empty `spec` awaiting `schedule` and `jobTemplate`) |

Apply examples:

```bash
kubectl apply -f manifests/workloads/nginx-deployment.yaml
kubectl apply -f manifests/workloads/node-exporter-daemonset.yaml

# Ensure manifests/cluster/declarative-namespace.yaml is applied first for the namespaced deployment
kubectl apply -f manifests/workloads/nginx-kubespace-deployment.yaml
kubectl get deployments -n kubespace
```

---

## 5. Scheduling (`manifests/scheduling/`)

- **Required Node Affinity** ([`manifests/scheduling/redis-node-affinity-pod.yaml`](manifests/scheduling/redis-node-affinity-pod.yaml)): Pod `redis-affinity` (`redis`, `imagePullPolicy: IfNotPresent`) requires scheduling on Linux nodes via `requiredDuringSchedulingIgnoredDuringExecution` (`kubernetes.io/os In ['linux']`).
- **Preferred Node Affinity** ([`manifests/scheduling/nginx-preferred-affinity.yaml`](manifests/scheduling/nginx-preferred-affinity.yaml)): Pod `redis-affinity` (`redis`, `imagePullPolicy: IfNotPresent`) defines `preferredDuringSchedulingIgnoredDuringExecution` (`kubernetes.io/os In ['linux']`).
- **Tolerations** ([`manifests/scheduling/redis-toleration-pod.yaml`](manifests/scheduling/redis-toleration-pod.yaml)): Pod `redis-toleration` (`redis`) tolerates nodes tainted with `gpu=true:NoSchedule`.

```bash
kubectl apply -f manifests/scheduling/redis-node-affinity-pod.yaml
kubectl apply -f manifests/scheduling/redis-toleration-pod.yaml
```

---

## 6. Resource Management & Scaling (`manifests/resources/`, `manifests/scaling/`)

- **Memory Requests & Limits** ([`manifests/resources/resource-limits.yaml`](manifests/resources/resource-limits.yaml)): Pod `memory-demo-2` in namespace `mem-example` runs `polinux/stress` (`--vm 1 --vm-bytes 49M --vm-hang 1`) with `50Mi` memory request and `150Mi` memory limit.

  ```bash
  kubectl create namespace mem-example
  kubectl apply -f manifests/resources/resource-limits.yaml
  ```

- **Horizontal Pod Autoscaling** ([`manifests/scaling/hpa.yaml`](manifests/scaling/hpa.yaml)): Deploys the `php-apache` (`registry.k8s.io/hpa-example`) `Deployment` (CPU request `200m`, limit `500m`) and `Service` on port `80` for testing HPA alongside [`manifests/addons/metric-server.yaml`](manifests/addons/metric-server.yaml).

  ```bash
  kubectl apply -f manifests/scaling/hpa.yaml
  kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
  ```

---

## 7. Services (`manifests/services/`)

Both Service manifests target pods matching `selector: env: demo` (such as `nginx-pod`, `nginx-rs`, or `nginx-deploy`) on port `80`:

- **ClusterIP** ([`manifests/services/clusterip-service.yaml`](manifests/services/clusterip-service.yaml)): Creates internal service `clusterip-svc` (`port: 80` -> `targetPort: 80`).
- **NodePort** ([`manifests/services/nodeport-service.yaml`](manifests/services/nodeport-service.yaml)): Creates `nodeport-svc` exposing `nodePort: 30001` (`port: 80` -> `targetPort: 80`). Because [`manifests/cluster/kind-cluster.yaml`](manifests/cluster/kind-cluster.yaml) maps container port `30001` to host port `30001`, the service is reachable from the host at `http://localhost:30001`.

```bash
kubectl apply -f manifests/services/clusterip-service.yaml
kubectl apply -f manifests/services/nodeport-service.yaml
kubectl get svc
```

---

## 8. Planned Ideas & Homelab Notes

See [`deployments.md`](deployments.md) for upcoming exploration notes, including:
- MetalLB network load balancing in `kind`
- Ingress controllers (Nginx, Traefik) and `cert-manager` for TLS certificates
- Self-hosted homelab workloads (Nginx, Grafana, Prometheus, dashboards, automation tools)
- Storage, backup, and restore considerations
