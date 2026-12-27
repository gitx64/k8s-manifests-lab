# Ansible provisioning — kubeadm on Incus VMs

Automates the manual note **“Kubeadm master on Incus”** (`Technical/Incus/`
in the vault) for 1 control-plane + 2 workers. Deliberately simple: one
playbook, plain task files that mirror the manual steps, core modules only.

## Layout

| File                           | What it does                                                           |
| ------------------------------ | ---------------------------------------------------------------------- |
| `inventory.ini`                | master/worker1/worker2, IPs, SSH user + key                            |
| `group_vars/all.yml`           | **all version pins** (K8s 1.37, containerd, runc, CNI, crictl, Calico) |
| `site.yml`                     | 3 plays: prepare nodes → initialise master → join workers              |
| `includes/node-prep.yml`       | swap off, modules, sysctl                                              |
| `includes/containerd.yml`      | containerd + systemd unit + cgroup driver, runc, CNI                   |
| `includes/kubernetes-node.yml` | K8s apt repo, kubelet/kubeadm/kubectl + hold, crictl                   |
| `includes/control-plane.yml`   | `kubeadm init`, kubeconfig, Calico (`kubectl apply`)                   |
| `includes/workers-join.yml`    | fresh join token from the master, then join                            |

## Assumes

- Controller (this host): `ansible-core` installed, SSH key `~/.ssh/id_incus`.
- Nodes: user `ubuntu` with that key and **passwordless sudo**; 3 Ubuntu VMs
  reachable at 10.207.214.10 (master), .11 and .12 (workers).
- Take an Incus snapshot of the VMs before the first run (your usual habit),
  so a bad first run is a restore, not a rebuild.

## Run it

```bash
cd ~/Projects/kube-project/ansible-provisioning

ansible all -m ping                       # 1. preflight: SSH + python3 OK?
ansible all -m command -a id --become     #    ...and sudo gives uid=0?

ansible-playbook site.yml                 # 2. everything, in order
```

Useful variations while learning:

```bash
ansible-playbook site.yml --limit master          # prepare + init master only
ansible-playbook site.yml --limit worker1,worker2 # prepare + join workers
ansible-playbook site.yml --check                 # dry run (command tasks are skipped in check mode)
ansible-playbook site.yml -v                      # verbose output
```

After a successful run, `includes/control-plane.yml` fetched the kubeconfig to
`~/.kube/config` on this controller (set `fetch_kubeconfig: false` in
`group_vars/all.yml` to skip that). Validate from the controller:

```bash
kubectl get nodes     # master + workers Ready (master waits for Calico)
kubectl get pods -A   # all system pods Running
```

## Rerunning / idempotency

Rerunning `site.yml` is the normal workflow — that's the point of Ansible:

- `kubeadm init` runs only if `/etc/kubernetes/admin.conf` is missing.
- Worker join runs only if `/etc/kubernetes/kubelet.conf` is missing.
- A fresh join token is generated on the master each run (tokens expire
  after 2h), so a failed join is fixed by simply rerunning.
- Calico uses `kubectl apply`, never `create`.
- Downloads/extractions use `creates:` guards or checksum comparison, so
  converged nodes report `changed=0` (the token, kubeconfig copy and
  `kubectl apply` tasks always run but change nothing).

## Changing versions

Edit `group_vars/all.yml` only — e.g. bump `kubernetes_minor_version` and
`crictl_version` together, then rerun. Kubernetes upgrades are minor-by-minor
in reality; this playbook installs from scratch and does not do in-place
upgrades of a running cluster.

## Troubleshooting (from the manual note)

- Sick node: `ssh ubuntu@<ip>`, then `sudo journalctl -u kubelet -f` or
  `sudo crictl ps -a` to inspect its containers.
- `calico-node` unhealthy: check the interface name with `ip a` on the node
  — don't copy Day27's EC2 `ens5` blindly.
- Full reset of a node: `sudo kubeadm reset`, then rerun the playbook
  (the guards above will re-init/re-join it).

  Further calico troubleshooting including Ingress allowance of security groups [here](./troubleshoot.md)

## Notes

- `ansible.cfg` sets `host_key_checking = False` because lab VMs are
  rebuilt and their SSH host keys change. Lab only — remove it elsewhere.
- `arch: amd64` in `group_vars/all.yml`; switch to `arm64` on ARM nodes
  (runc and crictl publish `arm64` assets under the same naming pattern).
