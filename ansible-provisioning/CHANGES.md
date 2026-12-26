# Ansible Provisioning Fixes

This document describes logical issues found in the Ansible setup and the fixes applied to prevent runtime problems.

## Changes Summary

### 1. Kubeconfig fetch destination fix
**File:** `includes/control-plane.yml` (line 38-43)

**Problem:** The `ansible.builtin.fetch` task used `dest: "~/.kube/config"` which relies on `~` shell expansion. The `~` character resolves differently depending on:
- Which user runs the playbook
- Whether `become: true` is set (changes the effective user)
- The environment's USER variable

This could cause the kubeconfig to be fetched to the wrong location (e.g., `/root/.kube/config` instead of `/home/ubuntu/.kube/config`), making `kubectl` unusable from the controller.

**Fix:** Changed `dest: "~/.kube/config"` to `dest: "/home/{{ ansible_user }}/.kube/config"`. This explicitly uses the `ansible_user` variable from the inventory (set to `ubuntu` in `inventory.ini`), ensuring the kubeconfig is always fetched to the correct location regardless of who invokes the playbook.

### 2. Crictl configuration fix
**File:** `includes/kubernetes-node.yml` (replaces old "Point crictl at containerd" task)

**Problem:** The original task used `ansible.builtin.command: crictl config runtime-endpoint unix:///run/containerd/containerd.sock`. The `crictl config` subcommand does not reliably create a proper `/etc/crictl.conf` file with all necessary settings. This can cause `crictl` commands to fail later because the runtime endpoint configuration is missing or incomplete.

**Fix:** Replaced with `ansible.builtin.lineinfile` task that:
- Creates `/etc/crictl.conf` if it doesn't exist (`create: true`)
- Ensures the `runtime-endpoint: unix:///run/containerd/containerd.sock` line is present
- Is idempotent and produces a complete, valid crictl configuration file

### 3. Calico --server-side removal
**File:** `includes/control-plane.yml` (lines 52 and 66)

**Problem:** Both Calico application tasks used `--server-side` flag with `kubectl apply`. The code comment already acknowledges: "The CRD's configuration is too large to fit within Kubernetes' annotation limit. Consequently, Kubernetes rejects that particular CRD." Using `--server-side` with large CRDs can cause silent failures or errors because server-side apply handles annotations differently than client-side apply, and the annotation size limit can be hit.

**Fix:** Removed `--server-side` from both tasks:
- Calico CRDs and operator application
- Calico custom resources application

Now using standard client-side `kubectl apply`, which is more reliable for the large Calico CRDs and custom resources.

### 4. CNI plugins creates guard removal
**File:** `includes/containerd.yml` (line 128)

**Problem:** The CNI plugins extraction task had `creates: /opt/cni/bin/bridge` as its idempotency guard. This check only looks for the `bridge` binary. If the tarball was previously partially downloaded or the `bridge` binary existed from a non-Ansible source, the extraction would be skipped on reruns — but other essential CNI plugins (loopback, ptp, ipvlan, etc.) might be missing from `/opt/cni/bin/`. This results in nodes being unable to establish pod networking.

**Fix:** Removed the `creates` guard. The Ansible `unarchive` module has its own checksum-based idempotency that correctly handles re-runs. Removing the `creates` guard ensures CNI plugins are always present and complete, at the cost of re-extracting on every run (which is fast since the files already exist and Ansible skips based on checksum).

## Additional Notes

- **`ansible.cfg: host_key_checking = False`** (line 5): This is intentionally set for this lab environment where VMs are rebuilt and SSH host keys change. For production use, this should be changed to use proper StrictHostKeyChecking. No change made to this setting as it's documented as lab-only.

- **Worker join command parsing**: The `workers-join.yml` task using `{{ join_command.stdout.split() }}` is functional for standard `kubeadm token create --print-join-command` output, as tokens and hashes do not contain whitespace. No change needed.

- **Fetch kubeconfig variable**: The `fetch_kubeconfig: true` setting in `group_vars/all.yml` is preserved. The fetch task now uses an explicit path, making this setting reliably work as intended.
