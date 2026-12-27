# Troubleshooting: Calico BGP Not Established on `master` (`10.207.214.10`)

## Environment

- **Incus bridge:** `incusbr0` (`10.207.214.1/24`), with `security.acls.default.egress.action: allow` and `security.acls.default.ingress.action: reject`
- **Nodes (`k8s` Incus project):**
  - `master`: `10.207.214.10` (ACL: `k8s-cp`)
  - `worker1`: `10.207.214.11` (ACL: `k8s-worker`)
  - `worker2`: `10.207.214.12` (ACL: `k8s-worker`)
- **CNI:** Calico `v3.33.0` (`bgp: Enabled`, `linuxDataplane: Iptables`)
- **IPPool:** `default-ipv4-ippool`, CIDR `10.244.0.0/16`, `encapsulation: VXLANCrossSubnet`

---

## Symptoms

- All three `calico-node` pods stayed `0/1 Running` with repeated restarts (`10` restarts, failing startup probe every ~5 min).
- `kubectl get tigerastatus` reported `calico` as `AVAILABLE=False`, `DEGRADED=True`:
  - `Pod calico-system/calico-node-9xfmn is running but not ready (3 pods affected)`
- On `master` (`calico-node-fzpqr`):
  - `confd`, `felix`, and `node-services` logged `i/o timeout` connecting to Typha at `10.207.214.11:5473` and `10.207.214.12:5473`.
  - BIRD repeatedly logged:
    - `bird: Unable to open configuration file /etc/calico/confd/config/bird.cfg: No such file or directory`
    - `bird: Unable to open configuration file /etc/calico/confd/config/bird6.cfg: No such file or directory`
  - Startup probe failed with: `dial unix /var/run/calico/bird.ctl: connect: connection refused` (and `bird6.ctl`).
- On `worker1` and `worker2`:
  - BIRD was running and listening on `0.0.0.0:179`, but BGP peering was stuck:
    - `BGP not established with 10.207.214.10,10.207.214.11` (on `worker2`)
    - `birdcl show protocols` on `worker1` showed `Mesh_10_207_214_10` in `Connect` and `Mesh_10_207_214_12` in `Passive`.
  - Felix on `worker2` also timed out reaching `goldmane.calico-system.svc:7443` (`10.106.123.210:7443`).

---

## Investigation Steps & Evidence

1. **Checked cluster and Calico status** (`kubectl get pods -A -o wide`, `kubectl get tigerastatus`, `kubectl get installations.operator.tigera.io -o yaml`):
   - `calico-typha` had 2 replicas, scheduled on `worker1` (`10.207.214.11:5473`) and `worker2` (`10.207.214.12:5473`) — none on `master`.
   - `default-ipv4-ippool` used `VXLANCrossSubnet` with CIDR `10.244.0.0/16`.
2. **Checked host firewall and routes on `master`:**
   - No `ufw` installed; `iptables` default policies were `ACCEPT` with only standard `KUBE-*` chains.
   - `master` had no `/etc/calico/` directory on host and `ss -tlnp` showed nothing listening on `:179` or `:5473`.
3. **Tested node-to-node reachability:**
   - `ping` between all three nodes (`master` ↔ `worker1` ↔ `worker2`): **100% packet loss**.
   - `master` → `10.207.214.11:5473` and `10.207.214.12:5473`: **FAILED**.
   - `worker1` → `10.207.214.11:5473` (self): **OPEN**, `worker1` → `10.207.214.12:5473`: **FAILED**.
   - `worker2` → `10.207.214.11:5473`: **FAILED**.
   - `worker1` and `worker2` → `10.207.214.10:6443`: **OPEN**.
4. **Checked Incus network and ACLs** (`incus network show incusbr0`, `incus network acl show k8s-cp`, `incus network acl show k8s-worker`):
   - `incusbr0` defaults to rejecting all ingress (`security.acls.default.ingress.action: reject`).
   - Initial allowed ingress (all from `10.207.214.0/24`):
     - `k8s-cp` (`master`): `tcp/22`, `tcp/6443`, `tcp/2379-2380`, `tcp/10248-10260`
     - `k8s-worker` (`worker1`, `worker2`): `tcp/22`, `tcp/10250`, `tcp/10256`, `tcp/30000-32767`

---

## Root Cause

Incus network ACLs (`k8s-cp` and `k8s-worker`) blocked Calico control-plane and data-plane traffic under `incusbr0`'s default ingress `reject` policy.

### Why `master` failed before BGP even started

1. The two `calico-typha` pods ran on `worker1` and `worker2`, not `master`.
2. `tcp/5473` (Typha) was blocked, so `master` could not reach either Typha pod.
3. Because `confd` could not sync from Typha, `/etc/calico/confd/config/bird.cfg` and `bird6.cfg` were never generated, so BIRD never started on `master`.
4. `worker1` and `worker2` bypassed the Typha block only because each reached its local Typha pod on the same node — but `tcp/179` (BGP) was still blocked between all nodes, so peering never established there either.

### Additional traffic impacted by the same default-reject ACL

- **Pod-to-pod traffic (`10.244.0.0/16`):** Because all nodes share `10.207.214.0/24`, `VXLANCrossSubnet` routes pod traffic **unencapsulated** over `enp5s0`. Without allowing `10.244.0.0/16`, cross-node pod traffic is dropped.
- **Node-to-pod / ClusterIP traffic (e.g., Felix → Goldmane `tcp/7443`):** `kube-proxy` SNATs host-originated requests to a ClusterIP using the source node's IP (`10.207.214.x`) with destination pod IP (`10.244.x.x`).

---

## Required ACL Rules (Both `k8s-cp` and `k8s-worker`)

| Direction | Action  | Source            | Destination     | Protocol / Port                                       | Purpose                                                                           |
| --------- | ------- | ----------------- | --------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------- |
| `ingress` | `allow` | `10.207.214.0/24` | _(any)_         | `tcp/179`                                             | Calico BGP peering                                                                |
| `ingress` | `allow` | `10.207.214.0/24` | _(any)_         | `tcp/5473`                                            | Calico Typha sync                                                                 |
| `ingress` | `allow` | `10.244.0.0/16`   | `10.244.0.0/16` | _(all protocols)_                                     | Cross-node pod traffic (TCP, UDP incl. CoreDNS `53/udp`, ICMP)                    |
| `ingress` | `allow` | `10.207.214.0/24` | `10.244.0.0/16` | _(all protocols, or at least `tcp/7443` on `k8s-cp`)_ | Node-originated ClusterIP/pod traffic (e.g., Felix → Goldmane)                    |
| `ingress` | `allow` | `10.207.214.0/24` | _(any)_         | `udp/4789` _(optional)_                               | VXLAN if nodes are later on different subnets or encapsulation changes to `VXLAN` |
| `ingress` | `allow` | `10.207.214.0/24` | _(any)_         | `icmp` _(optional)_                                   | Node-to-node `ping`                                                               |

---

## ACL Follow-Up Review

After updating `k8s-cp` and `k8s-worker`, the following were verified in place:

- `tcp/179` (BGP) from `10.207.214.0/24` — **OK**
- `tcp/5473` (Typha) from `10.207.214.0/24` — **OK**
- `10.244.0.0/16` → `10.244.0.0/16` — **needs update**: currently set with `protocol: tcp` only, which still rejects UDP (including CoreDNS `53/udp` from worker pods to CoreDNS on `master`) and ICMP between pods across nodes. Remove `protocol: tcp` to allow all protocols.
- Node-to-pod (`10.207.214.0/24` → `10.244.0.0/16`) — **not yet added**: needed for worker Felix → Goldmane (`tcp/7443`) and any other node-originated ClusterIP traffic routed to a pod on another node.

_(Note: After the ACL updates and before the instance restart, `master` had already brought up `vxlan.calico`, showing Typha connectivity had started working. Full post-restart BGP/pod verification was pending the restart and remaining ACL tweaks.)_

---

## Quick Verification Commands

```bash
# Inspect Incus ACLs
incus network acl show k8s-cp
incus network acl show k8s-worker

# Check Calico & pod health
kubectl get pods -A -o wide
kubectl get tigerastatus

# Check BIRD BGP status on every calico-node pod
for pod in $(kubectl get pods -n calico-system -l k8s-app=calico-node -o jsonpath='{.items[*].metadata.name}'); do
  node=$(kubectl get pod -n calico-system "$pod" -o jsonpath='{.spec.nodeName}')
  echo "--- $node ($pod) ---"
  kubectl exec -n calico-system "$pod" -c calico-node -- birdcl show protocols
done

# Inspect routes on each node
ip route
```
