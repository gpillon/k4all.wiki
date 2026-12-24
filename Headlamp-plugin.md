# Headlamp plugin

From v2.4.0 the Headlamp dashboard has a **k4all** section. It shows the state of the cluster, runs upgrades and changes the common settings, without editing YAML. From v2.7.0 Headlamp also comes with two more plugins: [Hangar](#hangar-and-cairn), the VM console, and [Cairn](#hangar-and-cairn), the Ceph console. From v2.7.5, with Velero on, it also has [Cellar](#cellar-v275), the backup console. From v2.7.6 it can also have [Cloister and Galleria](#cloister-and-galleria-v276), and from v2.7.7 there is a [Network](#network-v277) page.

The full user guide is [docs/headlamp-plugin.md](https://github.com/gpillon/k4all/blob/main/docs/headlamp-plugin.md). Developer notes: [DESIGN.md](https://github.com/gpillon/k4all/blob/main/headlamp-plugin/DESIGN.md) and [DISTRIBUTION.md](https://github.com/gpillon/k4all/blob/main/headlamp-plugin/DISTRIBUTION.md).

## Versions

| k4all | k4all addon | What it adds |
|---|---|---|
| v2.4.0 | the first release | Overview, Upgrades, Settings, Components |
| v2.7.0 | 0.2.0 | the Virtualization, Node settings and Storage pages |
| v2.7.1 | 0.2.1 | Node settings says when dedicated CPUs for VMs lack KubeVirt's `CPUManager` gate |
| v2.7.2 | 0.3.0 | **Before you upgrade** and **Settings → Upgrades**; on Storage the NFS servers, the default StorageClass and the new Rook options; the guest bridge switch on Virtualization |
| v2.7.3 | 0.3.1 | **Retry** on a failed fix retries that fix only; a removal k4all-operator refuses reads as refused; a fix that waits for its node is listed as waiting, and an upgrade that stops reads as stopping |
| v2.7.4 | 0.3.2 | the Latest hop of a node reads "running for N min" only while that node drains or upgrades; a node that a Stop let go reads "took N min" |
| v2.7.5 | 0.4.0 | **Settings → Backups**: turns Velero on and sets the node agent, the default volume method and how long backups are kept, with **Open Cellar** |
| v2.7.6 | 0.5.0 | the **Hosted clusters (Cloister)** and **Application store (Galleria)** switches in Settings → Features, and the **Load balancer (MetalLB)** panel in Settings → Networking |
| v2.7.7 | 0.6.0 | the **Network** page: bridges, networks, tests and firewall ports on the nodes |

## Where to find it

Open Headlamp on NodePort 32323 (`https://<node-ip>:32323/`) and log in with the admin token. A control plane shows it at root's login (`sudo -i`), or, as root:

```bash
kubectl get secret headlamp-admin-token -n headlamp -o jsonpath='{.data.token}' | base64 -d
```

On a cluster restored from 1.x the Secret is `admin-user`. From v2.7.2, `sudo k4all-login-info` prints whichever one exists.

The **k4all** entry is in the sidebar. Headlamp's Node page also gets a k4all section: role, release, upgrade phase, network interfaces, and from v2.7.7 one line about its bridges and networks.

## Pages

| Page | What it's for |
|---|---|
| **Overview** | The k4all release, whether an upgrade is available or running, health, components, features, ingress, and each node with its release and upgrade phase. |
| **Upgrades** | Move every node to a newer k4all release and follow it. From v2.7.2 it starts with **Before you upgrade**. See [Upgrading k4all (v2.x)](Upgrading-k4all-(v2.x)#from-headlamp-with-a-clusterupgrade-v240-and-later). |
| **Network** (v2.7.7) | How every node is wired, bridges and networks for VMs and pods, storage and live migration, tests that the nodes reach each other, and the ports open on the nodes. See [Node network (v2.7.7)](Node-network-(v2.7.7)). |
| **Settings** | Features (Virtualization, Argo CD, OVS secondary networks, from v2.7.6 Cloister and Galleria), ingress (dedicated IP, default IngressClass, Ingresses still on the `nginx` class), Cilium options. From v2.7.0 it links the three pages below, and warns when Cilium's pod addresses overlap another network (`PodNetworkOverlap`). From v2.7.2 **Settings → Upgrades** sets the mode of each fix. From v2.7.6 **Settings → Networking** says whether MetalLB announces from control-plane nodes: see [MetalLB Configuration](MetalLB-Configuration#clusters-of-control-planes-only-v276-and-later). |
| **Virtualization** (v2.7.0) | The Virtualization switch and emulation, the KubeVirt feature gates k4all turns on or off, where the VMs' EFI/TPM state lives, Hangar's node agent (and from v2.7.2 its guest bridge), the metadata service for VMs. See [KubeVirt](KubeVirt). |
| **Node settings** (v2.7.0) | Max pods, CPU manager, reserved CPUs, topology manager, hugepages, IOMMU, the same on every node. It shows the plan before you save, then the rollout, one node at a time. |
| **Storage** (v2.7.0) | Rook/Ceph: turn it on, which disks it takes, what to do below 3 nodes. From v2.7.2 also named devices, the Ceph CSI image, the crash collector, monitoring, CephFS, the NFS servers and the default StorageClass. See [Storage (v2.7.x)](Storage-(v2.7.x)). |
| **Backups** (v2.7.5) | Turn Velero on or off, the node agent, the default volume method and how long backups are kept, and whether Velero can back up (`VeleroReady`). **Open Cellar** while Cellar is loaded. See [Backups (v2.7.5)](Backups-(v2.7.5)). |
| **Components** | Every component of the release: state, versions, Helm value overrides that survive upgrades, management (Managed, Unmanaged, Removed), re-apply. Components the release removed (ingress-nginx, kubevirt-manager) are hidden unless you turn on "Show removed". |

The Ingresses still on the `nginx` class have a **Switch to traefik** button: see [Moving from ingress-nginx to Traefik (v2.4.0)](Moving-from-ingress-nginx-to-Traefik-(v2.4.0)).

## Before you upgrade (v2.7.2)

From v2.7.2 the operator checks what each node's drain and reboot would do. **Before you upgrade**, on the Upgrades page, shows its verdict and a card per node, in upgrade order: what stops the drain, what disrupts a workload, and what is good to know, each with its fixes.

- When you start an upgrade, the review begins with the same cards. **Approve all safe fixes** picks every fix without downtime. The choices count for that release only.
- While the upgrade runs, a node that waits shows what holds it, with **Apply fix** and **Accept**. **What k4all changed** lists every fix k4all applied, and **Put back now** restores one at once.
- **Settings → Upgrades** sets the mode of each fix: *auto*, *ask* (the default) or *off*.

More in [Upgrading k4all (v2.x)](Upgrading-k4all-(v2.x)#upgrade-readiness) and in [docs/headlamp-plugin.md, Before you upgrade](https://github.com/gpillon/k4all/blob/main/docs/headlamp-plugin.md#before-you-upgrade-from-v272).

## Storage (v2.7.0, NFS from v2.7.2)

- **Rook/Ceph**: turn it on, pick the disks (a regular expression, or from v2.7.2 named devices, logical volumes included), and whether to create it below 3 nodes (**Below 3 nodes: Allow**, with no redundancy). Once the Ceph cluster exists, the page says **Created: manage it in Cairn**.
- From v2.7.2: the **Ceph CSI image** (Auto picks the build for older CPUs), the **crash collector**, **monitoring** for a Prometheus Operator you run, and **CephFS**.
- **NFS servers** (v2.7.2): each entry becomes a StorageClass on one export of one server. The **probe** checks each server from two nodes and says in words what is wrong. **Probe now** runs it again.
- **Default storage class** (v2.7.2): the class of the claims that name none. Not set, TopoLVM stays the default.

What these do: [Storage (v2.7.x)](Storage-(v2.7.x)).

## Network (v2.7.7)

**k4all > Network** draws each node with its NICs, bonds, bridges and networks, and marks the interface the node reaches the cluster through as **MGMT**. From it you make bridges and VLAN networks, test them, and open firewall ports. Each change goes to one node at a time, and can take itself back unless you confirm it. Nothing changes on the nodes until you make something.

How to use it, its limits and what was not tested: [Node network (v2.7.7)](Node-network-(v2.7.7)).

## Hangar and Cairn

Both are Headlamp plugins that the k4all release installs and updates, like every component.

- **[Hangar](https://github.com/kalik1/hangar)**, the VM console, comes with Virtualization. It replaced kubevirt-manager in v2.7.0 (Hangar 0.1.1). k4all v2.7.2 brings Hangar 0.2.0, with the Guest and Files tabs, published ports and the console that resizes the VM's desktop. k4all v2.7.3 brings Hangar 0.3.0, with the remote desktop (RDP) console, and v2.7.6 Hangar 0.3.1. See [KubeVirt](KubeVirt#hangar-v270-and-later).
- **[Cairn](https://github.com/kalik1/cairn)**, the Ceph console, comes with Rook (Cairn 0.1.1 in v2.7.0). Once k4all has created the Ceph cluster, Cairn manages it: disks, pools, daemon counts, Ceph settings. Cairn 0.1.2, in v2.7.2, shows what k4all v2.7.2 owns: the monitoring fields, the CSI image k4all picks, and that the CephFS class needs CephFS turned on in the k4all addon. Cairn 0.3.0, in v2.7.5, can expose an object store outside the cluster: an Ingress `s3-<store>` of k4all's IngressClass, by default on `s3-<store>.<ingress domain>`.

## Cellar (v2.7.5)

**[Cellar](https://github.com/kalik1/cellar)** is Velero's console in Headlamp (`/backup`). It comes with Velero (`features.velero`, off by default) and goes with it. It covers storage locations, schedules, backups, restores, VMs and volumes. Its roles are `cellar-viewer`, `cellar-operator` and `cellar-admin`: see [Backups (v2.7.5)](Backups-(v2.7.5)) for how to bind them. From v2.7.7 (Cellar 0.1.1) a page opened while k4all still installs Cellar shows how far the install is, and opens when it is done; before, it kept saying "not installed" until you reloaded it.

## Cloister and Galleria (v2.7.6)

Both are optional and off by default. Turn them on in **Settings → Features**. They need k4all-operator v0.7.4.

- **[Cloister](https://github.com/kalik1/cloister)** (`features.cloister`) runs Kubernetes clusters inside this one. From v2.7.7 (Cloister 0.1.5) a hosted cluster can also be in Headlamp's own list of clusters. See [Hosted clusters (v2.7.6)](Hosted-clusters-(v2.7.6)).
- **[Galleria](https://github.com/kalik1/galleria)** (`features.galleria`) is an application store: charts from Artifact Hub and your own repositories, and operators from OLM's catalogs. It installs them with Helm, with Argo CD, or as a commit to a Git repository Argo CD follows. The feature is the plugin only: Galleria's hub and OLM are installed from its **Setup** page when someone asks, and stay when the feature is turned off. See [docs/headlamp-plugin.md, Applications: Galleria](https://github.com/gpillon/k4all/blob/main/docs/headlamp-plugin.md#applications-galleria).

If you loaded one of these plugins before v2.7.6 with an entry in `componentOverrides.headlamp` (`cloister-plugin` or `galleria-plugin`), remove the entry: with it the plugin stays loaded whatever the switch says.

## How changes work

Every change opens a review first. The API server checks it (dry run), and the review lists what changes and what that does to the cluster, with the YAML diff. Nothing is saved until you apply it. If someone else changed the same thing in the meantime, the review tells you.

The Overview and Upgrades pages keep the last known state while the cluster doesn't answer (for example while the API server or Headlamp restarts during an upgrade), and retry by themselves.

## Users other than admin

The admin token can do everything. For other users, bind one of the ClusterRoles in [`headlamp-plugin/distribution/rbac.yaml`](https://github.com/gpillon/k4all/blob/main/headlamp-plugin/distribution/rbac.yaml):

| Role | Can |
|---|---|
| `k4all-viewer` | see every page |
| `k4all-editor` | also change settings, overrides, management, re-apply, and switch Ingresses to traefik; from v2.7.2 also **Settings → Upgrades**; from v2.7.7 also make, change and delete bridges, networks and firewall rules, run tests, and keep or undo a network change |
| `k4all-upgrader` | also start, pause, resume, stop and retry upgrades; from v2.7.2 also check again, approve fixes, accept, and put back now |

After the upgrade to v2.7.7 apply that file again, or these users cannot open or use the Network page.

Controls a user may not use are disabled, with the reason. The crash collector's **Turn on** / **Turn off** needs `patch` on the CephCluster (Cairn's `cairn-editor`, or the admin token).

## What it doesn't do (yet)

- **Switching the CNI** (Calico, Cilium) on a running cluster. The CNI is chosen at installation. From k4all v2.8.0, Settings shows the CNI that runs, and k4all-operator v0.8.0 refuses a change: it removes nothing, and the page shows why, with **Put the type back**. On older versions don't change it in the ClusterConfig either: k4all-operator does not carry out the change safely ([k4all-operator#145](https://github.com/gpillon/k4all-operator/issues/145)). The switch is planned for the next release of k4all-operator.
- **Turning the OVS bridge on or off** in Settings. `features.ovsBridge.enabled` only says what an installation starts with. k4all-operator v0.8.0 refuses a change on a running cluster.
- **Install-time settings** (pod and service networks, API endpoint, HA, firewalld, proxy). They're shown read-only, with the reason.
- **Running a hop on a node directly.** The plugin sets the ClusterUpgrade target; the k4all-operator and `k4all-upgrade` on each node do the rest. When a node gets stuck, the fix is on the node: the page shows the commands to run.
- **Editing component versions or values in the ReleaseManifest.** The next release sync would overwrite them. Use the Helm value overrides in **Components**: they survive upgrades.
- **Older operators**: the Virtualization, Node settings and Storage pages need k4all-operator v0.6.0 (k4all v2.7.0), and the NFS servers and the default StorageClass need v0.7.0 (k4all v2.7.2). The Backups page needs v0.7.3 (k4all v2.7.5), the Cloister, Galleria and MetalLB settings v0.7.4 (k4all v2.7.6), and the Network page v0.7.5 (k4all v2.7.7). With an older operator they say so and are read-only.
- **Clusters before v2.4.0** have no plugin. Upgrade them from the command line first.

## Updates of the plugin

The plugin is part of the k4all release, like every component. A release that brings a new version updates Headlamp during the release sync. Reload the page afterwards.
