# Upgrading k4all (v2.x)

> This page is for the bootc line (v2.x). On v1 (Fedora CoreOS) see [Kubernetes updates](Kubernetes-updates).

k4all 2.x nodes are [bootc](https://bootc-dev.github.io/bootc/) images. An upgrade switches the node to a newer image and reboots it. Kubernetes, CRI-O and the kubelet live inside the image, so an upgrade can also move Kubernetes. Doing that safely needs kubeadm, and `k4all-upgrade` takes care of it.

This page is the short version. The full reference is [docs/upgrades.md](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md) in the repo.

**Don't run `bootc upgrade` by hand**: it skips the kubeadm step. For the same reason k4all masks bootc's own `bootc-fetch-apply-updates.timer`. Don't unmask it.

## Step 0: the bridge (v2.0 – v2.2.3 only)

Nodes on v2.0 – v2.2.3 don't have `k4all-upgrade` yet. Move them to the v2.2.4 bridge first:

```bash
curl -fsSL https://github.com/gpillon/k4all/releases/download/v2.2.4/k4all-bridge.sh | sudo bash -s -- --now
```

- **HA cluster with kube-vip?** Read [Known issue: kube-vip on HA clusters (v2.0–v2.2.3)](Known-issue-kube-vip-on-HA-clusters) first.
- One node at a time: the bootstrap node, then the other control planes, then the workers. Each one Ready again before the next.
- The bridge reboots the node **without a drain**. On a cluster with more nodes, drain the node first and uncordon it once it is Ready on v2.2.4:
  ```bash
  kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
  # on the node: run the bridge command above
  kubectl uncordon <node>
  ```
- Without `--now` the bridge is staged and applied at the next reboot.
- The script checks the node first. If a check fails, it stops and changes nothing.
- After the bridge the node has the default policy (`mode: auto`). On a cluster with more nodes, change it right away: see [Policy and modes](#policy-and-modes).

## The release ladder

Every minor release (`v2.Y.0`) is a mandatory stop: **no skipping**. Patch releases inside the same line can be skipped, but before a node leaves a line it always takes that line's latest patch. Kubernetes never moves more than one minor per release.

| Release | Kind | What changes |
|---|---|---|
| v2.2.4 | bridge | The bridge: brings `k4all-upgrade`, masks the bootc timer, fixes scripts. Kubernetes 1.35, CRI-O 1.32 and Fedora 43 stay the same. |
| v2.3.0 | minor | CRI-O 1.35, to match Kubernetes 1.35, plus the latest 1.35 patch. Image names without a registry (`nginx:latest`) now resolve on docker.io only. |
| v2.4.0 | minor | First sync of the cluster components: k4all-operator v0.5.0 (with ClusterUpgrade), the [Headlamp plugin](Headlamp-plugin), every component pinned and updated. **Traefik replaces ingress-nginx**: see [Moving from ingress-nginx to Traefik (v2.4.0)](Moving-from-ingress-nginx-to-Traefik-(v2.4.0)). kube-vip now belongs to the host. |
| v2.5.0 | minor | Fedora 45. |
| v2.6.0 | minor | Kubernetes 1.36 (and CRI-O 1.36). ingress-nginx leaves the release manifest. |
| v2.6.1 | patch | k4all-operator v0.5.1, which also removes the empty `ingress-nginx` namespace that v2.4.0 left behind. Fixes how `k4all-upgrade` matches a staged image when the upgrade graph pins images by digest. |
| v2.6.2 | patch | A 1.x node moves to 2.x: reinstall it with a backup (`k4all-backup.sh`, then the installer's Restore), and the restored cluster keeps its components (Unmanaged). The first boot no longer hangs on Open vSwitch. |
| v2.6.3 | patch | The installer's disk layout fits RAID controllers with a large optimal I/O size. |
| v2.6.4 | patch | Every node pins the kubelet's `--node-ip` to its own address. k4all-operator v0.5.3: Cilium starts on nodes with the OVS bridge, KubeVirt VMs on the pod network reach ClusterIPs and DNS, Multus secondary networks attach. |
| v2.6.5 | patch | k4all-operator v0.5.4: KubeVirt's emulation `auto` uses KVM on the nodes that have it (before, every cluster ran its VMs in software emulation). TopoLVM waits for lvmd on a new node, a first boot without network waits for it, and with firewalld on each node opens the ports of its CNI. New clusters take 250 pods per node. |
| v2.6.6 | patch | k4all-operator v0.5.7: turning Virtualization off is refused while VMs or their disks exist ([#94](https://github.com/gpillon/k4all/issues/94)), and KubeVirt's feature gates are kept. Drains label their node, and a budget that never allows a disruption holds the hop. `k4all-upgrade` checks a saved plan before each hop. |
| v2.6.7 | patch | Before the reboot each pod gets its own grace period (at most `podStopMaxSeconds`, 300 seconds), so VMs on a single node shut down cleanly. Pods that declare no controller are named before anything changes (k4all-operator v0.5.8). |
| v2.7.0 | minor | k4all-operator v0.6.0. [Hangar](KubeVirt#hangar-v270-and-later) replaces kubevirt-manager, optional [Rook/Ceph](Storage-(v2.7.x)) with the Cairn console, node settings, a metadata service for VMs, and the settings pages of the k4all addon 0.2.0. Every new field is optional, so the hop changes no setting. Kubernetes doesn't change. **`minFrom: v2.6.7`**: nodes on v2.6.0 – v2.6.6 take v2.6.7 first, and the plan shows both hops. |
| v2.7.1 | patch | k4all-operator v0.6.1 and the addon 0.2.1, the fixes of v2.7.0. A Helm release that k4all did not write last keeps its values instead of losing them (`ValuesDropRefused`). `k4all-upgrade status` no longer calls a newer release a rollback. |
| v2.7.2 | patch | Kubernetes 1.36.7, the first patch whose hops run kubeadm. k4all-operator v0.7.0: upgrade readiness, NFS StorageClasses and the default StorageClass, more Rook options (see [Storage (v2.7.x)](Storage-(v2.7.x))). Hangar 0.2.0 with its guest bridge, Cairn 0.1.2, the k4all addon 0.3.0. The preflight checks the thin pool (`maxThinPoolPercent`). **`minFrom: v2.7.0`**: a v2.7.0 node hops straight to v2.7.2. Read [Before you upgrade to v2.7.2](#before-you-upgrade-to-v272) first. |
| v2.7.3 | patch | k4all-operator v0.7.1: **Retry** on a failed fix retries that fix only, a removal of an Unmanaged component is refused instead of marked Removed, and the ingress address is always a control plane's. The k4all addon 0.3.1, and Hangar 0.3.0 with the remote desktop (RDP) console. Kubernetes doesn't change and the hop runs no kubeadm. **`minFrom: v2.7.2`**: nodes on v2.7.0 or v2.7.1 take v2.7.2 first. The notes: [docs/release-notes/v2.7.3.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.3.md). |
| v2.7.4 | patch | The first node patch: a new image with fixes and Fedora's package updates. k4all-operator v0.7.2 and the addon 0.3.2. With firewalld on, pods on different nodes can talk again (#224). The readiness check names a VM that a drain may preempt (k4all-operator#118). An upgrade no longer waits the whole settle time for a budget that selects no pod. Kubernetes doesn't change and the hop runs no kubeadm. **`minFrom: v2.7.2`**: a v2.7.2 node skips v2.7.3. The notes: [docs/release-notes/v2.7.4.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.4.md). |
| v2.7.5 | patch | k4all-operator v0.7.3, the addon 0.4.0 and Cairn 0.3.0. Optional [backups with Velero](Backups-(v2.7.5)), with the Cellar console. Velero is off by default, and the hop does not install it. Also: snapshots of TopoLVM volumes, the ingress IP and domain in the ClusterConfig status, and Cairn can expose an object store outside the cluster. A node patch: Kubernetes doesn't change and the hop runs no kubeadm. **`minFrom: v2.7.2`**: nodes on v2.7.2, v2.7.3 or v2.7.4 hop straight to it. The notes: [docs/release-notes/v2.7.5.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.5.md). |
| v2.7.6 | patch | k4all-operator v0.7.4, the addon 0.5.0 and Hangar 0.3.1. Two optional features, off by default and not installed by the hop: [hosted clusters with Cloister](Hosted-clusters-(v2.7.6)) and the [Galleria application store](Headlamp-plugin#cloister-and-galleria-v276). Image uploads from Hangar work again (k4all-operator#138). On clusters of control planes only, [MetalLB announces from the control plane](MetalLB-Configuration#clusters-of-control-planes-only-v276-and-later). A node patch: Kubernetes doesn't change and the hop runs no kubeadm. **`minFrom: v2.7.2`**. The notes: [docs/release-notes/v2.7.6.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.6.md). |
| v2.7.7 | patch | Kubernetes 1.36.8, so the hop runs kubeadm. Security fixes in Kubernetes, crun, runc, Argo CD (3.6.7) and Rook (1.21.4, with Ceph v20.2.5). k4all-operator v0.7.5 and the addon 0.6.0 with the [Network page](Node-network-(v2.7.7)). The QEMU guest agent on nodes that are VMs. Cloister 0.1.5, with hosted clusters in Headlamp's own list, and Cellar 0.1.1. A node patch. **`minFrom: v2.7.2`**: nodes on v2.7.2 to v2.7.6 hop straight to it. Read [The hop into v2.7.7](#the-hop-into-v277) first. The notes: [docs/release-notes/v2.7.7.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.7.md). |
| v2.7.8 | patch | v2.7.7 with one more check: a hop into v2.8.0 does not start while the node finds keepalived. Nothing else changes. **`minFrom: v2.7.2`**: nodes on v2.7.2 to v2.7.7 hop straight to it. The notes: [docs/release-notes/v2.7.8.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.8.md). |
| v2.8.0 | minor | keepalived is gone: with keepalived, [move to kube-vip](Keepalived-to-kube-vip) first. KubeVirt 1.10, CDI 1.67, Traefik 3.8 and k4all-operator v0.8.0. Old container images leave the node after a hop. Later releases can be cluster patches: new components with no reboot. Kubernetes stays on 1.36.8. **`minFrom: v2.7.8`**. The notes: [docs/release-notes/v2.8.0.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.8.0.md). |

So a node on v2.2.4 goes v2.3.0 → v2.4.0 → v2.5.0 → v2.6.0 → v2.6.7 → v2.7.0 → v2.7.2 → v2.7.8 → v2.8.0: nine hops, one reboot each. A node on v2.6.1 goes v2.6.7 → v2.7.0 → v2.7.2 → v2.7.8 → v2.8.0.

Next in the plan: v2.8.1, the first cluster patch, with new versions of Cilium, Rook with Ceph, cert-manager, Headlamp and metrics-server, and no reboot. Then v2.9.0 with Kubernetes 1.37 and CRI-O 1.37.

The notes of each release are on the [Releases](https://github.com/gpillon/k4all/releases) page, and from v2.7.0 also in the repo, in [docs/release-notes](https://github.com/gpillon/k4all/tree/main/docs/release-notes).

## The k4all-upgrade command

On v2.2.4 or newer:

```bash
sudo k4all-upgrade status      # where am I, what is the policy, any HOLD
sudo k4all-upgrade plan        # which releases would be visited
sudo k4all-upgrade run         # do it now (one reboot per release)
```

`plan` and `run` go to the latest release. Add `--to <release>` to stop earlier, for example `sudo k4all-upgrade run --to v2.4.0`.

After each reboot the upgrade goes on by itself (`k4all-upgrade-resume.service`).

What one hop does, in short:

1. **Preflight**: enough disk space (for the hops that start from v2.7.2, also in the thin pool under it), the apiserver and all nodes Ready, the right order on multi-node clusters.
2. **Backup**: `k4all-backup.sh` (etcd snapshot, PKI, configs).
3. **Stage** the new image.
4. **kubeadm**, only when Kubernetes changes: the control plane is upgraded before the reboot.
5. **Drain and reboot.**
6. **Post-boot checks**: new kubelet, node Ready, apiserver answers.
7. **Sync**, only for releases that update the cluster components (like v2.4.0).
8. **Commit**, then the next hop starts.

## Policy and modes

The policy is `/etc/k4all-upgrade.yaml`. When that file is missing, this default applies:

```yaml
mode: auto          # auto | manual | managed
autoAllow: patch    # patch | minor
window:
  days: [Sat]
  start: "02:30"    # node local time
  durationMinutes: 120
# podStopMaxSeconds: 300   # from v2.6.7: the most time one pod gets to stop before the reboot
# maxThinPoolPercent: 90   # from v2.7.2: the preflight holds above this thin pool use
```

- `mode: auto`: a timer checks every 15 minutes. Inside the window it runs what `autoAllow` allows. With `patch` (the default) patch releases install by themselves, and minor releases wait for `sudo k4all-upgrade run`. With `autoAllow: minor` everything runs by itself.
- `mode: manual`: nothing happens until you run `sudo k4all-upgrade run`.
- `mode: managed`: the timer does nothing. Hops start only when the k4all-operator asks for one (a ClusterUpgrade, see below), or with `sudo k4all-upgrade run`.

In every mode the node also follows the k4all-operator's requests.

With the default policy the minor releases wait for you, and the patches (v2.6.1 – v2.6.7, v2.7.1 – v2.7.8) install by themselves in the window. A patch can also bring a new k4all-operator, and v2.7.2 and v2.7.7 a new Kubernetes patch: that runs in the window too.

On a cluster with more nodes, `mode: auto` upgrades each node on its own, in no order. Right after the bridge, on each node:

```bash
printf 'mode: manual\n' | sudo tee /etc/k4all-upgrade.yaml     # hops from the command line
printf 'mode: managed\n' | sudo tee /etc/k4all-upgrade.yaml    # from v2.4.0, ClusterUpgrade
```

## From Headlamp, with a ClusterUpgrade (v2.4.0 and later)

From v2.4.0 the k4all-operator can upgrade the whole cluster: you set the target release on the `ClusterUpgrade` named `k4all`. The easy way is the [Headlamp plugin](Headlamp-plugin): **k4all > Upgrades**.

1. **Choose a release.** The page lists the releases the cluster can move to, with their notes and the hops to get there.
2. **Review.** The path hop by hop, the node order, how nodes are drained, how many reboots and how much downtime to expect. You can change the drain timeout (30 minutes by default). Tick the box and start.
3. **Follow it.** Each node's phase, what `k4all-upgrade` is doing on it, and how long it took.

The operator moves one node at a time: the bootstrap node, then the other control planes, then the workers. It cordons and drains each node, asks it for the hop, and uncordons it once it is back. Set `mode: managed` on these nodes, so they never start a hop on their own.

**Pause** stops before the next node. **Resume** goes on. **Stop** clears the target: the node in progress finishes its hop, and the others stay where they are.

Clusters before v2.4.0 can't do this yet. Bring each node to v2.4.0 from the command line first (`sudo k4all-upgrade run --to v2.4.0`, bootstrap node first). Nodes on v2.0 – v2.2.3 take the bridge before that.

From v2.7.0 the node that runs the k4all-operator goes last among the nodes of its type, and the operator moves its own pod to another node before that node's hop. From v2.7.2 the page also shows what each node's drain and reboot would do: see below.

## Before you upgrade to v2.7.2

v2.7.2 is a patch. Nodes in `mode: auto` take it in their window; otherwise use `sudo k4all-upgrade run` or a ClusterUpgrade. A v2.7.0 or v2.7.1 node hops straight to it. Nodes on v2.6.x reach it through v2.7.0, which stays a mandatory stop. The full notes: [docs/release-notes/v2.7.2.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.2.md).

### Every node: kubelet's CRI socket, a step before the hop

On every node, before the hop into v2.7.2 or a change of `spec.nodes`, make sure `/var/lib/kubelet/instance-config.yaml` names CRI-O's socket. A node restored from 1.x may not have the file. kubeadm 1.36 keeps the node's CRI socket there, and where the file is missing (and `kubeadm-flags.env` names no `--container-runtime-endpoint`) it writes an empty endpoint: kubelet then restarts without its container runtime, and the node stays NotReady. v2.7.2 repairs this by itself after the hop's reboot, but on v2.7.0 and v2.7.1 a node-settings rollout runs kubeadm with no such repair. As root, on each node (it changes nothing where the file names the socket, and needs no restart):

```bash
f=/var/lib/kubelet/instance-config.yaml
grep -qs '^containerRuntimeEndpoint: *"\?unix://' "$f" \
  || printf 'containerRuntimeEndpoint: "unix:///var/run/crio/crio.sock"\n' > "$f"
```

A node whose kubelet already lost it logs `validate CRI v1 runtime API for endpoint "unix:///run/containerd/containerd.sock"` in `journalctl -u kubelet`. The recovery is in the notes, under *Fixed in v2.7.2* ([#185](https://github.com/gpillon/k4all/issues/185)), and in [docs/upgrades.md, kubelet's CRI endpoint](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md#kubelets-cri-endpoint-the-hop-into-v272).

### Cilium with one control plane and workers: a step before the hop

On a cluster with Cilium, **one** control-plane node and one or more workers, give Cilium the API server's endpoint **before** the hop into v2.7.2, whether a ClusterUpgrade or `k4all-upgrade run` drives it. With kube-proxy replacement on (k4all's default with Cilium), the workers' Cilium agents lose the `kubernetes` Service whenever the only API server restarts. The hop can then hold before the bootstrap node's reboot: kubeadm's preflight fails on its health-check Job, whose pod runs on a worker.

The commands, to run on the bootstrap node as root, and what to do if the hop already holds there, are in the notes: [Upgrading from v2.7.0 or v2.7.1](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.2.md#upgrading-from-v270-or-v271) and [docs/upgrades.md, Cilium with one control plane](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md#cilium-with-one-control-plane-before-the-hop-into-v272). There is nothing to undo afterwards. A single node, and a cluster with more than one control plane, don't need it.

### Kubernetes 1.36.7: kubeadm before the reboot

v2.7.2 moves Kubernetes from 1.36.6 to 1.36.7. It is the first patch release whose hops run kubeadm: before the reboot, `kubeadm upgrade apply` on the bootstrap node and `kubeadm upgrade node` on the others. Each control plane restarts its static pods once. In `mode: auto` this runs in the window, like any patch.

kubeadm's preflight warns that the runtime's pause image (3.10.1) differs from the one kubeadm uses (3.10.2). That warning is harmless.

### Upgrade readiness

From v2.7.2 (k4all-operator v0.7.0) the operator checks what each node's drain and reboot would do, before it drains the node. The [Headlamp plugin](Headlamp-plugin) shows it in **k4all > Upgrades**, under **Before you upgrade**, with a card per node:

- what **stops the drain**: a single-instance database, a VM that can't move live, a pod that declares no controller, a budget that never allows a disruption, Ceph not healthy;
- what **disrupts** a workload: a VM that shuts down, a pod that waits for its node;
- what is good to know.

For what stops or disrupts, the operator offers **fixes**: move a VM live first, stop it cleanly and start it after, relax a budget for the node's hop, and others. It applies a fix with your approval, records it on the object it changed, and puts it back once the node is done. Each fix has a mode, set in **Settings → Upgrades**: *ask* (the default), *auto* or *off*. Approvals count for one release only. A node that waits shows **Apply fix** and **Accept**, and **What k4all changed** lists what k4all will put back.

A single node is not drained, so it is never held. On a cluster with more nodes, `k4all-upgrade run` reads the operator's verdict too, from the hops that start from v2.7.2: something that blocks stops the hop in HOLD before anything is downloaded. It applies no fix.

In a ClusterUpgrade into v2.7.2 itself, k4all-operator v0.6.1 still drives the bootstrap node, and drains it without the check. From the bootstrap node's sync on, v0.7.0 checks each of the other nodes before its cordon. With Rook, the first thing that holds them is usually Ceph, while the same sync rolls every Ceph daemon again: the nodes wait until Ceph is healthy.

More: [docs/upgrades.md, Before you upgrade](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md#before-you-upgrade-from-v272) (the API, for kubectl) and [docs/headlamp-plugin.md, Before you upgrade](https://github.com/gpillon/k4all/blob/main/docs/headlamp-plugin.md#before-you-upgrade-from-v272).

## The hop into v2.7.7

v2.7.7 is a patch. Nodes in `mode: auto` take it in their window; otherwise use `sudo k4all-upgrade run` or a ClusterUpgrade. Nodes on v2.7.0 or v2.7.1 take v2.7.2 first. The full notes: [docs/release-notes/v2.7.7.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.7.md).

### Why take it

- **Kubernetes 1.36.8** fixes two high advisories, CVE-2026-126533 and CVE-2026-124275. Clusters made with kubeadm, as k4all's are, are affected by the first.
- **crun and runc** (CVE-2026-133553, CVE-2026-151720): a container that shares a volume with another one could make the runtime write to files of the host.
- **Argo CD 3.6.7** fixes two critical advisories: a Git repository that Argo CD reads could run commands in its repo-server. Only clusters with `features.argocd` on run it.
- **Rook 1.21.4** fixes four high advisories.

### What the hop does

- **It runs kubeadm before the reboot**, unlike the hops into v2.7.3 to v2.7.6: `kubeadm upgrade apply v1.36.8` on the bootstrap node, `kubeadm upgrade node` on the others. Each control plane restarts its static pods once. With one control plane, the API server is away for a moment before the reboot too.
- **`bootc rollback` does not take the control plane back**: the kubelet goes back to 1.36.7 and the control plane stays on 1.36.8. Kubernetes supports that.
- **With Rook on, Ceph's daemons restart**, one after the other. On a cluster of several nodes the next node waits until Ceph is healthy again, which can take many minutes on slow disks. With pools of one copy, the volumes with data on an OSD wait while it restarts.
- **Coming from v2.7.2 to v2.7.5**, the hop also brings v2.7.6: on a cluster of control planes only, MetalLB may [start announcing from them](MetalLB-Configuration#clusters-of-control-planes-only-v276-and-later).

### Check these

- **Argo CD and Helm charts**: a chart whose `values.schema.json` has a `$ref` to a URL or to another file no longer renders (`external schema $ref resolution is not supported`). Fix the chart, or set `spec.source.helm.skipSchemaValidation: true` on the Application. If you set `resource.selectors`, resources it filters out are now left out on the Git side too.
- **Control planes that joined before v2.7.7**, with kube-vip: they don't have the cluster's HA settings in their own `/etc/k4all-config.yaml`. On each one, after the hop: `sudo k4all-upgrade kube-vip-manifest --write --save-ha`. Those that join from v2.7.7 on get them by themselves.
- **Cloister's physical machines** need [`cloister-boot.yaml` of v0.1.5](Hosted-clusters-(v2.7.6)#nodes), applied by hand.
- **The roles of `rbac.yaml`** (`k4all-viewer`, `k4all-editor`): [apply the file again](Headlamp-plugin#users-other-than-admin).

### Nodes that are VMs: the QEMU guest agent

From v2.7.7 the node image has qemu-guest-agent. This is about k4all nodes that are VMs themselves, not about the VMs that run on k4all. The agent starts only in a VM that has its virtio port (Proxmox's **QEMU Guest Agent** option, KubeVirt, OpenStack). On bare metal it never runs.

- The hypervisor sees the node's IP addresses, can shut it down cleanly, and can freeze its filesystems for a backup.
- It cannot run commands on the node: k4all blocks `guest-exec`, the file calls, and adding or removing SSH keys. Setting a user's password stays allowed. To change the list, set `QEMU_GA_ARGS` in `/etc/sysconfig/qemu-ga`.
- **On a VM that already has the option on**, the hypervisor starts using the agent after the reboot. On Proxmox, shutdown goes through it, and a backup freezes the node's filesystems, etcd's included, while it starts. If you do not want that, turn off **Freeze/thaw guest filesystems on backup** (`freeze-fs-on-backup`) in the VM's agent options. This was not tried on a node with etcd under load, nor with Ceph volumes mounted.

## What to expect

- **One reboot per hop**, on every node.
- **Single node**: it is cordoned, not drained. While it reboots, your workloads, the Kubernetes API and the dashboard are down. From v2.6.7 each pod gets its own grace period before the reboot (at most `podStopMaxSeconds`), so VMs shut down cleanly.
- **More nodes**: one node at a time, drained first. See [How to Scale your Cluster](How-to-Scale-your-Cluster#upgrading-a-multi-node-cluster).
- **Two control planes**: the API goes down at every control plane reboot. Use one control plane or three.
- **v2.4.0**: ingress-nginx is removed and Traefik installed. The routes are down until Traefik runs: plan for some minutes.
- **Rollback**: if the node isn't healthy after the reboot, `k4all-upgrade` goes back to the previous image once (`bootc rollback`) and stops in HOLD. A failure in the component sync also stops in HOLD, but never rolls the OS back. `bootc rollback` only changes the node's image: it can't undo CRD upgrades or the first component sync. That's one reason a CRD change that isn't additive comes in a minor release (new optional fields can come in a patch, as in v2.7.2). From v2.7.0 the k4all-operator also refuses downgrades: never run an older operator again.

## When something goes wrong (HOLD)

`sudo k4all-upgrade status` shows the reason. Fix the cause, then:

```bash
sudo k4all-upgrade clear-hold
sudo k4all-upgrade resume
```

To give up the remaining hops instead: `sudo k4all-upgrade clear-hold --abandon`.

A wrong order or a missing drain is not a HOLD: the hop just doesn't start yet, and `status` says why (`Waiting:`).

More in [docs/upgrades.md](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md#when-something-goes-wrong-hold).
