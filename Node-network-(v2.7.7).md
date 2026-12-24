# Node network (v2.7.7)

From v2.7.7 (k4all-operator v0.7.5, the k4all addon 0.6.0) the k4all section of Headlamp has a **Network** page (**k4all > Network**). It shows how the nodes are wired, and lets an administrator:

- make **bridges** (Open vSwitch) on the nodes: a virtual switch on free NICs, on a bond of NICs, on a node's main interface, or with no uplink;
- define **networks** on a bridge, with a VLAN or untagged, for VMs and pods, storage or live migration;
- **test** that the nodes reach each other on a network;
- **open firewall ports** on the nodes.

**Nothing changes on your nodes until you make a bridge, a network or a firewall rule.** The upgrade to v2.7.7 makes none.

The full guide is in the repo: [docs/headlamp-plugin.md, Network](https://github.com/gpillon/k4all/blob/main/docs/headlamp-plugin.md#network-v277). The words are in the [glossary](https://github.com/gpillon/k4all/blob/main/GLOSSARY.md#the-node-network).

## Before you start

- Bridges and networks need nmstate, which comes with `features.ovsCni` or `features.ovsBridge`. A network that VMs and pods attach to needs **OVS secondary networks** (`features.ovsCni`) in **Settings → Features**.
- Read [What was not tested](#what-was-not-tested) and [Limits](#limits).
- Try a change of a main interface first on a node whose console you can reach.
- Users other than admin: if you use the roles of [`headlamp-plugin/distribution/rbac.yaml`](https://github.com/gpillon/k4all/blob/main/headlamp-plugin/distribution/rbac.yaml), apply the file again after the upgrade. Without it, they cannot open or use the page.

## Make a bridge

**Bridges → New bridge**, or **Make a bridge on this NIC** from a free NIC in the topology.

1. **Name**: at most 15 characters.
2. **Where**: all nodes (the default, with the nodes that join later), chosen nodes, or by label.
3. **Uplink**:
   - **Choose NICs**: the recommended way when the nodes have a free NIC. Two or more NICs become a bond.
   - **The node's main interface**: for nodes with a single NIC. The node keeps its address, which moves onto the bridge. This is the risky choice: read [Safe changes](#safe-changes) first.
   - **No uplink (internal)**: a network inside each node.
4. **On each node**: the same NICs on every node, or different ones per node. A NIC in use has a lock.
5. **Review**, then **Apply changes**.

Bridges that k4all did not make here, such as the one of `features.ovsBridge`, are listed as **Adopted**. The page does not change them, but networks can go on them.

## Make a network

**Networks → New network**. Choose what it is for (Workload network, Storage network, Storage replication, Live migration, Custom), the bridge and the VLAN (empty: untagged). MTU, subnet and gateway are optional.

- **Node access**: none, static addresses, or DHCP.
- **VMs and pods can attach**: k4all makes an attachment named after the network, in `default` (usable from every namespace) or in the namespaces you list.

For a network named `workloads`:

```yaml
# KubeVirt VirtualMachine
networks:
  - name: workloads
    multus:
      networkName: default/workloads
```

```yaml
# Pod
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: default/workloads
```

To write the NetworkAttachmentDefinition by hand instead, see [Creating a VLAN with OVS CNI](Creating-a-VLAN-with-OVS-CNI).

## Safe changes

- Each change goes to **one node at a time**: workers, then control planes, the bootstrap node last. It stops at the first failure.
- A node that loses its gateway or the API server after the change **rolls itself back**.
- **Undo automatically unless I confirm within 2 min**: when the change is on every node, a banner asks you to keep it. If you do nothing, k4all takes the change back. For a change of the main interface this cannot be turned off.
- If a change stops before every node has it, you have 15 minutes to repair the cause (or the time you picked, if it is longer). Then it is undone.
- Deleting has no confirmation timer. A bridge that still carries networks cannot be deleted.

### The API address on HA clusters

When a bridge takes the main interface of a control plane, the API address must go with it.

| The cluster has | A bridge on the main interface of control planes |
|---|---|
| kube-vip, with `cluster.ha.interface: auto` (the default) | k4all moves the API address, one control plane at a time |
| kube-vip on an interface set by hand | refused: use free NICs, or first set `cluster.ha.interface` to `auto` |
| keepalived (gone in v2.8.0) | refused: use free NICs, or put the bridge on worker nodes only |

### Cilium

- **Managed by k4all**: when the main address moves onto a bridge, k4all restarts each node's Cilium agent at that node's turn. You have nothing to run.
- **Unmanaged**: the bridge waits, and the page shows the steps to add it to Cilium's `devices`. When you have done them, click **I added it to Cilium's devices**. Don't say so before it is true: an agent that does not know the bridge stops at its next restart, and the pods of that node lose their network.

## Tests

**Tests → Run a test**: every node pings every other one, and the extra targets you name. Give an **MTU** to check that jumbo frames pass whole. A test can also **probe a VLAN before anything is configured**, on a bridge or a free NIC, to see that the switch passes it. A test leaves nothing on the nodes.

## Firewall

The **Firewall** tab is about the firewall of the nodes themselves (firewalld), for services that listen on a node's own address. **Open ports** makes a rule: which ports, who may connect, on which nodes.

Rules only open ports; there are no rules that close them yet. firewalld is off unless you turned it on at installation. On a node without it every port is open, and rules have nothing to do.

To read the firewall, k4all-operator runs a short privileged pod on each node, in `k4all-operator-system`: once when it starts, then every 30 minutes while a rule exists or while firewalld does not run on the node. So by default the pod comes back every 30 minutes. Its image, `docker.io/library/busybox`, comes from Docker Hub. Without access to Docker Hub, or to a mirror of it, the node's firewall shows as not reported.

## Limits

- The API address itself cannot be changed from the console.
- `features.ovsBridge` does not move the API address. Don't turn it on or off on a running cluster, and don't change `networking.cni.type`: up to k4all v2.7.8, k4all-operator does not carry out these changes safely ([k4all-operator#145](https://github.com/gpillon/k4all-operator/issues/145)); from v2.8.0 it refuses them and changes nothing.
- With firewalld running and no rule, what the page says of a node's firewall is from the last time it was read, usually when k4all-operator started.

## What was not tested

It was tested on one lab cluster of three control planes, with kube-vip, firewalld, and Cilium both managed and not managed by k4all. An early build also ran on a single node with Calico.

Not tested on real nodes:

- worker nodes (their order in the rollout has unit tests only);
- several nodes with Calico;
- keepalived (gone in v2.8.0);
- two bridges on main interfaces at the same time;
- a change that stays stopped until its 15 minutes end.
