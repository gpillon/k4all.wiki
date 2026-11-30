# K4all Cluster Documentation

This documentation covers the concepts, configuration, and installation process for **K4all** clusters with more than one node. The project supports multiple High Availability (HA) modes and provides a set of scripts to bootstrap the cluster and join new nodes.

> This page is for the bootc line (v2.x). On v1 (Fedora CoreOS) the settings were in `config.json`, see [v1 (Fedora CoreOS)](#v1-fedora-coreos) at the end.

---

## Overview

K4all uses a **bootstrap node** (a control plane node) to start the cluster. After bootstrapping, additional nodes (either worker or control plane nodes) can join the cluster using dedicated join scripts.

### High Availability (HA) Modes for Control Plane

During installation you can choose one of these HA modes:

- **[kubevip](https://github.com/kube-vip/kube-vip)**
  Sets up a virtual IP for the API server using [kubevip](https://github.com/kube-vip/kube-vip).
  - From v2.4.0, kube-vip runs on **every control plane**. `join_cluster.sh` writes it right after a control plane joins, and `k4all-upgrade` writes it again after every upgrade hop (`k4all-upgrade kube-vip-manifest`). Up to v2.3.0 only the bootstrap node runs it.
  - From v2.4.0 kube-vip also announces Traefik's dedicated IP: see [MetalLB Configuration](MetalLB-Configuration).
  - On v2.0 – v2.2.3, read [Known issue: kube-vip on HA clusters (v2.0–v2.2.3)](Known-issue-kube-vip-on-HA-clusters).

- **[keepalived](https://www.keepalived.org/)**
  Uses [keepalived](https://www.keepalived.org/) to manage virtual IPs.
  > **Note:** This mode is not recommended and may be removed in a future release.

- **External Load Balancer**
  Use your own load balancer: keep the HA mode at `none` and set the API endpoint by hand ("Custom API endpoint" in the installer, `spec.cluster.customApiEndPoint` in the config).

---

## Installation Process

1. **Bootstrapping the Cluster**
   - Install the first node from the `k4all-bootstrap` ISO (unattended, default settings: no HA) or from the `k4all-attended` ISO.
   - The attended ISO shows the standard Anaconda screens plus a **K4All** screen. There you pick the node role, the CNI and the **High Availability** mode (None, Keepalived, KubeVIP). For HA, also fill in **Control Plane VIP** (a free IP on the same subnet) and **VIP Subnet Size**.
   - With a kickstart, the same settings are options of the K4All addon, for example:
     ```
     %addon com_k4all_installer --role=bootstrap --ha=kubevip --api-control-endpoint=<VIP> --api-control-endpoint-subnet=24
     %end
     ```
   - For kube-vip, set the HA mode on the bootstrap node only. The other control planes keep `ha.type: none` in their own config, and kube-vip takes its settings from the cluster's ClusterConfig.

2. **Downloading Node Images**
   - Each [release](https://github.com/gpillon/k4all/releases) ships four ISOs, for x86_64 and aarch64:
     - **`k4all-bootstrap`**: the first node (unattended)
     - **`k4all-control`**: an additional control plane node (unattended)
     - **`k4all-worker`**: a worker node (unattended)
     - **`k4all-attended`**: an interactive install, for any role
   - How to download and unpack them: see [Which ISO](https://github.com/gpillon/k4all#which-iso) in the README.

3. **Generating Join Commands**
   - Once the bootstrap node is running, use the `generate_join.sh` script to generate a join command for additional nodes.
   - The script supports two modes:
     - **worker:** for adding worker nodes.
     - **control:** for adding additional control plane nodes.
   - By default, the join command is encoded in base64. Use `--debug` to print it in clear text, or `--unattended` to print only the join command.

4. **Joining New Nodes**
   - Install the new node from the `k4all-control` or `k4all-worker` ISO (or the attended ISO, with that role).
   - On the new node, run `join_cluster.sh` (different for worker and control nodes) with the join command as the argument.
   - The script decodes the join command, executes it, and sets up the kubeconfig. On control nodes it also removes the scheduling taint and, on HA kube-vip clusters, writes kube-vip.

> **Joining is still by hand in v2.7.2**: `generate_join.sh` on the bootstrap node, then `join_cluster.sh` on the new node. A declarative (unattended) join comes when it is ready; no release is planned for it yet.

---

## Configuration File: `/etc/k4all-config.yaml`

On v2.x the node settings are a ClusterConfig resource in `/etc/k4all-config.yaml`. The installer writes it from the K4All screen or the kickstart, together with `/etc/node-type` (the node role).

The HA part looks like this:

```yaml
apiVersion: k4all.magesgate.com/v1alpha1
kind: ClusterConfig
metadata:
  name: k4all-cluster-config
spec:
  cluster:
    apiEndPointUseHostName: false
    customApiEndPoint: ""            # external load balancer: its address
    ha:
      interface: auto                # network interface for the VIP ("auto": the default route)
      type: none                     # none | keepalived | kubevip
      apiControlEndpoint: ""         # the VIP
      apiControlEndpointSubnetSize: ""
```

The full schema, with its defaults, is [`bootc/overlay/etc/k4all-config.yaml.default`](https://github.com/gpillon/k4all/blob/main/bootc/overlay/etc/k4all-config.yaml.default) in the repo. The installer options are in the [K4All Anaconda addon README](https://github.com/gpillon/k4all/blob/main/k4all-anaconda-addon/README.md).

---

## The API endpoint: a name must resolve on every node

The cluster's API endpoint is the address that every kubeconfig and the join command name. The bootstrap node sets it at its first boot, and it doesn't change later:

| Setting | Endpoint |
|---|---|
| `ha.type: kubevip` or `keepalived` | the VIP |
| `customApiEndPoint` | that name or address |
| `apiEndPointUseHostName: true` | the bootstrap node's name (`hostname -f`) |
| none of these (the default) | the bootstrap node's address |

**When the endpoint is a name, it must resolve on every node**, in the node's `/etc/hosts` or at the network's DNS servers, to the bootstrap node's address (or to the VIP, or to your load balancer). kube-proxy, Cilium and the joining nodes look it up there. The bootstrap node itself doesn't tell: it always resolves its own name, whatever the DNS has.

With `apiEndPointUseHostName`, the name is the one k4all gives the bootstrap node at its first boot (`kube-bootstrap-<5 characters>`, plus the DHCP domain), so it can't be in a DNS before the install. It resolves only through a DNS that registers the names of DHCP clients, or through `/etc/hosts`. Otherwise keep the default (the node's address), or set a `customApiEndPoint` that you add to the DNS.

From v2.7.2 the first boot checks the name, on the bootstrap node before `kubeadm init` and in `join_cluster.sh` before each join. When it doesn't resolve, the first boot stops with an error that says what to do, in `k4all-upgrade status` (`Install: STOPPED`), at SSH logins and on the console. The bootstrap node goes on by itself once the name resolves. On a joining node, run `join_cluster.sh` again.

The details, and how to add the name to `/etc/hosts`: [docs/networking.md](https://github.com/gpillon/k4all/blob/main/docs/networking.md).

---

## Scripts Overview

All scripts are in the system `PATH` for easy access.

### `generate_join.sh`

This script generates a join command that is used by new nodes to join the cluster. Run it on the bootstrap node.

- **Usage:**
  ```bash
  generate_join.sh [worker|control] [--debug|--unattended]
  ```

- **Parameters:**
  - `worker` or `control`: Specifies whether the join command is for a worker node or a control plane node.
  - `--debug`: (Optional) Outputs the join command in clear text instead of base64 encoding it.
  - `--unattended`: (Optional) Outputs only the join command, nothing else.

- **Functionality:**
  - Generates a join token using `kubeadm token create`.
  - For control plane nodes, it uploads certificates and appends the certificate key to the join command.
  - By default, the join command is encoded in base64, and the script prints the `join_cluster.sh` command to run.
  - For worker nodes, the script also waits for the new node to show up in the cluster, then labels it as a worker and deletes the join token.

*Example:*
```bash
# Generate a join command for a worker node (encoded)
generate_join.sh worker

# Generate a join command for a control plane node (clear text)
generate_join.sh control --debug
```

---

### `join_cluster.sh` (Worker Version)

This script is executed on a new worker node to join the existing Kubernetes cluster.

- **Usage:**
  ```bash
  join_cluster.sh '<base64_join_command>'
  ```

- **Process:**
  - Decodes the provided join command from base64 and runs it.
  - Sets up kubeconfig for the `root` and `core` users (with `kubelet.conf`).
  - Verifies the join by reading its own Node with `kubelet.conf`. A worker may read only its own Node, so `kubectl get nodes` doesn't work there.

Source: [`overrides/worker/join_cluster.sh`](https://github.com/gpillon/k4all/blob/main/bootc/overlay/usr/local/bin/overrides/worker/join_cluster.sh).

---

### `join_cluster.sh` (Control Plane Version)

This variant is used on a new control plane node.

- **Usage:**
  ```bash
  join_cluster.sh '<base64_join_command>'
  ```

- **Process:**
  - Decodes and executes the join command.
  - Sets up kubeconfig for both `root` and `core` users.
  - Verifies that the node has joined the cluster.
  - Removes the default taint from the control plane node, allowing workloads to be scheduled if needed.
  - On an HA kube-vip cluster, after a join that worked, writes kube-vip's static pod with `k4all-upgrade kube-vip-manifest --write`. If that fails, it prints a warning: run that command again by hand.

Source: [`overrides/control/join_cluster.sh`](https://github.com/gpillon/k4all/blob/main/bootc/overlay/usr/local/bin/overrides/control/join_cluster.sh).

---

## Upgrading a multi-node cluster

Upgrades go **one node at a time**: the bootstrap node, then the other control planes, then the workers. Every hop reboots the node. The whole story is in [Upgrading k4all (v2.x)](Upgrading-k4all-(v2.x)) and in [docs/upgrades.md, Multi-node clusters](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md#multi-node-clusters).

- **From v2.4.0, use a ClusterUpgrade**, from the [Headlamp plugin](Headlamp-plugin) (**k4all > Upgrades**). The k4all-operator takes the nodes in order, one at a time. It cordons and drains each one, and uncordons it once it is back. Set `mode: managed` in `/etc/k4all-upgrade.yaml` on every node.
- **Before that** (the bridge, v2.3.0, and v2.4.0 itself), go node by node from the command line, with `mode: manual` on every node; later hops can go that way too. Control planes drain themselves. A worker can't: drain it from a control plane, and its hop starts once it is cordoned. On v2.6.6 and later, also label it while it drains, so the k4all-operator stays off it (a ClusterUpgrade does both by itself):
  ```bash
  kubectl label node <node> k4all.magesgate.com/draining=true    # v2.6.6 and later
  kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
  # after the hop, once the node is back:
  kubectl uncordon <node>
  kubectl label node <node> k4all.magesgate.com/draining-        # v2.6.6 and later
  ```
- **From v2.7.2 the k4all-operator checks each node before its drain** (upgrade readiness), and offers fixes for what would stop the drain. See [Upgrading k4all (v2.x), Upgrade readiness](Upgrading-k4all-(v2.x)#upgrade-readiness).
- **One control plane, Cilium and workers?** Before the hop into v2.7.2, give Cilium the API server's endpoint, or the hop can hold before the bootstrap node's reboot. See [Upgrading k4all (v2.x), Before you upgrade to v2.7.2](Upgrading-k4all-(v2.x)#cilium-with-one-control-plane-and-workers-a-step-before-the-hop) and the [v2.7.2 notes](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.2.md#upgrading-from-v270-or-v271).
- **Two control planes are not real HA.** etcd needs more than half of its members. With two control planes it needs both, so every reboot of a control plane takes etcd, and the API, down until that node is back, also through the VIP. Workloads keep running, but nothing can change them meanwhile. For real HA use **three control planes** (or stay with one).

To remove a node, see [Removing a Node](Removing-a-Node).

---

## Summary

- **Bootstrap Node:**
  The first node in the cluster, installed from the bootstrap or attended ISO, and responsible for generating join tokens.

- **Join Process:**
  Use `generate_join.sh` on the bootstrap node to generate a join command. Then, run `join_cluster.sh` on new nodes (installed from the control or worker ISO) to add them to the cluster. Joining is still by hand in v2.7.2. With a name as the API endpoint, the name must resolve on every node.

- **HA Modes:**
  Choose your HA mode (kubevip, keepalived, or external load balancer) at install time, on the bootstrap node. From v2.4.0 kube-vip runs on every control plane.

- **Upgrades:**
  One node at a time. From v2.4.0 a ClusterUpgrade does the cordon and drain for you. Use three control planes for real HA.

By following these steps and using the provided scripts, you can easily deploy and scale your Kubernetes cluster with K4all.

Happy clustering!

---

## v1 (Fedora CoreOS)

On v1 the settings were in `config.json`. You could edit it during the first 10 seconds of the installation (press `1` for Nano or `2` for Vi). The HA mode was the `"node.ha.type"` field (`"kubevip"`, `"keepalived"` or `"none"`), and there were separate bootstrap, control plane and worker images. The v1 code is in the [`v1.x` branch](https://github.com/gpillon/k4all/tree/v1.x).
