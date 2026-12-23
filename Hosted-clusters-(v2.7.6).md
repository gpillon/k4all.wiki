# Hosted clusters with Cloister (v2.7.6)

From v2.7.6 (k4all-operator v0.7.4) k4all can run Kubernetes clusters inside this one, with [Cloister](https://github.com/kalik1/cloister). Each **hosted cluster** has a control plane and an etcd of its own, which run here as pods, and nodes that are virtual machines or pods. It is optional, and off by default: the upgrade does not install it.

The full guide is in the repo: [docs/cloister.md](https://github.com/gpillon/k4all/blob/main/docs/cloister.md).

## Turn it on

**Don't turn it on in a cluster that already runs Cluster API or Kamaji**: k4all applies its own versions of their CRDs.

Use **Settings → Features → Hosted clusters (Cloister)** in the [Headlamp plugin](Headlamp-plugin), or the ClusterConfig:

```yaml
spec:
  features:
    cloister:
      enabled: true
```

A kickstart can set the same `features.cloister` at install.

k4all installs Cluster API with its kubeadm bootstrap provider, Kamaji (which runs the control planes), Cloister, and Cloister's console in Headlamp. Everything else is done in the console: the clusters, their node pools and Cloister's settings. Start with **Cloister → New cluster**.

## Nodes

| Nodes as | Needs | Good for |
|---|---|---|
| Virtual machines | Virtualization (`features.virt`) | teams, production, people you do not know: each node has a kernel of its own |
| Pods | `isolation.allowSharedKernel: true` in the hosted cluster | tests, CI, people you trust: a node starts in under a minute, but shares the kernel of the k4all node it runs on |

- **A node that is a pod is evicted by a drain.** When a ClusterUpgrade drains the k4all node it runs on, Cloister brings a new node up elsewhere, or on the same node after the upgrade. What ran on it stops meanwhile.
- **On clusters with several k4all nodes, nodes that are pods need v2.7.7** (Cloister 0.1.5) where Cilium enforces the network policies. Before, they never became Ready there.
- **Physical machines** need Cloister's boot server, which k4all does not install, update or remove. Apply `cloister-boot.yaml` of the same Cloister release by hand, and again after an upgrade that changes Cloister's version (v0.1.5 in k4all v2.7.7): see [docs/cloister.md, Nodes](https://github.com/gpillon/k4all/blob/main/docs/cloister.md#nodes).

## Roles

| Role | Can |
|---|---|
| `cloister-viewer` | see the clusters, pools and machines, and look inside a hosted cluster; never a Secret |
| `cloister-operator` | also make, change, scale and delete node pools, take snapshots, get a read-only kubeconfig. It decides what runs as root on the nodes: give it only to people you trust with them |
| `cloister-admin` | also make, change and delete clusters, work inside them as administrator, restore a snapshot, get an administrator kubeconfig or a join token |

Nobody has one until you bind it. The admin token can do everything.

## A hosted cluster in Headlamp's own list (v2.7.7)

From v2.7.7 (Cloister 0.1.5) a hosted cluster can be in Headlamp's list of clusters, next to `main`, with every page Headlamp has. Turn on **List it in Headlamp** for the cluster: in **People** when you make or edit it, or in its **Access** tab.

- The cluster shows up, or goes away, within about a minute and a half.
- Headlamp gets no credential for it. Open the cluster there and sign in with your own token, the same one you use for `main`.
- What you can do in it follows your Cloister role.
- Everybody who can open Headlamp sees the names of the listed clusters.
- A hosted cluster that is itself named `main` cannot be listed.
- If `componentOverrides.headlamp` sets `config.extraArgs`, keep `-kubeconfig=/headlamp/cloister/config` in it: your list takes the place of k4all's.

## Turning it off

Turning Cloister off never deletes a hosted cluster. It is refused while one exists, or while a Cluster of Cluster API or a TenantControlPlane of Kamaji does. To go on, delete the clusters in Cloister: that destroys them, with their data.

Once off, the CRDs of both stay, with Cloister's settings and node providers. Turned on again, Cloister finds them.
