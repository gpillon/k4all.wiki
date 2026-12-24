# The k4all Small Wiki

> This wiki covers the **bootc line (v2.x)** of k4all. v1 (Fedora CoreOS) lives in the [`v1.x` branch](https://github.com/gpillon/k4all/tree/v1.x) of the repo: pages marked *v1 (Fedora CoreOS) only* are for v1.

This repository is dedicated to documenting and guiding the setup and configuration of a home Kubernetes cluster. Here, you'll find detailed guides and specific configurations for utilizing Kubernetes in a smaller scale environment, ideal for development, testing, or learning purposes.

## Upgrades and v2.x news

The current release is **v2.8.0** (Kubernetes 1.36.8). Nodes on v2.7.0 or v2.7.1 take v2.7.2 first: before that hop, read [Before you upgrade to v2.7.2](Upgrading-k4all-(v2.x)#before-you-upgrade-to-v272). v2.7.7 fixes high and critical security advisories: see [The hop into v2.7.7](Upgrading-k4all-(v2.x)#the-hop-into-v277).

- **[Upgrading k4all (v2.x)](Upgrading-k4all-(v2.x))**: the v2.2.4 bridge, the release ladder up to v2.8.0, `k4all-upgrade`, upgrades from Headlamp, upgrade readiness
- **[Keepalived to kube-vip](Keepalived-to-kube-vip)**: keepalived is gone in v2.8.0. A cluster that has it moves its API address to kube-vip before that upgrade
- **[Node network (v2.7.7)](Node-network-(v2.7.7))**: bridges, VLAN networks, tests and firewall ports on the nodes, from Headlamp
- **[Hosted clusters (v2.7.6)](Hosted-clusters-(v2.7.6))**: Kubernetes clusters inside this one with Cloister, optional, and from v2.7.7 in Headlamp's own list
- **[Nodes that are VMs](Upgrading-k4all-(v2.x)#nodes-that-are-vms-the-qemu-guest-agent)**: the QEMU guest agent in the node image (v2.7.7)
- **[Storage (v2.7.x)](Storage-(v2.7.x))**: TopoLVM, Rook/Ceph, NFS StorageClasses and the default StorageClass
- **[Backups (v2.7.5)](Backups-(v2.7.5))**: Velero, optional, with the Cellar console in Headlamp
- **[Headlamp plugin](Headlamp-plugin)**: the k4all section in the dashboard (from v2.4.0), with Hangar and Cairn (from v2.7.0), Cellar (from v2.7.5), Cloister and Galleria (from v2.7.6), and the Network page (from v2.7.7)
- **[KubeVirt](KubeVirt)**: Hangar replaces kubevirt-manager (v2.7.0), Hangar's guest bridge (v2.7.2), the remote desktop console (v2.7.3), image uploads through the ingress (v2.7.6)
- **[MetalLB Configuration](MetalLB-Configuration)**: the ingress pool, announcing from control planes (v2.7.6), and no CiliumLoadBalancerIPPool with the ingress's dedicated IP (until v2.8.0)
- **[How to Scale your Cluster](How-to-Scale-your-Cluster)**: an API endpoint name must resolve on every node, the step before v2.7.2 for one control plane with Cilium
- **[Moving from ingress-nginx to Traefik (v2.4.0)](Moving-from-ingress-nginx-to-Traefik-(v2.4.0))**: what changes, and how to move your Ingresses
- **[Known issue: kube-vip on HA clusters (v2.0–v2.2.3)](Known-issue-kube-vip-on-HA-clusters)**: read it before the bridge
- The full upgrade reference is in the repo: [docs/upgrades.md](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md)

## FAQ
- **[Setting Static IPs on Control Plane](Control-Plane-Static-IPs)**
- **[Node not starting, Failed Units: 1, ovsdb-server.service](Node-not-starting,-failing-unit-"ovsdb‐server.service")**

## What You Will Find in This Wiki
- **[How to Scale your Cluster](How-to-Scale-your-Cluster)**: HA modes, joining control plane and worker nodes, multi-node upgrades
- **[Removing a Node](Removing-a-Node)**: take a node out of the cluster and out of etcd
- **[MetalLB Configuration](MetalLB-Configuration)**: Instructions for configuring MetalLB to manage Load Balancers in your cluster.
- **[Creating a VLAN with OVS CNI](Creating-a-VLAN-with-OVS-CNI)**: Guides on how to implement advanced virtual networking with Multus and OVS CNI. From v2.7.7 the [Network page](Node-network-(v2.7.7)) does it from Headlamp.
- **[KubeVirt](KubeVirt)**: Manage Your VMS :)
- **[Proxy Setup](Proxy-Configuration)**: Configure node-wide proxy
- **[Kubernetes updates](Kubernetes-updates)** (*v1 (Fedora CoreOS) only*): How to update kubernetes minor version (not patch!). On v2.x see [Upgrading k4all (v2.x)](Upgrading-k4all-(v2.x)).
- **[Running K4all Locally on MacOS (Arm-Based)](Run-VM-on-MacOS-(Arm-Based))** (*v1 (Fedora CoreOS) only*): Test K4all on your MAC!
- **[Running K4all Locally on Linux x86_64](Running-K4all-Locally-on-Linux-(x86_64))** (*v1 (Fedora CoreOS) only*): Test K4all on your Linux!


I hope these resources help you maximize your home Kubernetes cluster!

You can find some informations about installation here:
- [Geeky Stuff: Build Process](https://github.com/gpillon/k4all/wiki/Geeky-Stuff:-Build-Process) (*v1 (Fedora CoreOS) only*)
- [Geeky Stuff: Installation Process](https://github.com/gpillon/k4all/wiki/Geeky-Stuff:-Installation-Process) (*v1 (Fedora CoreOS) only*)
- For v2.x, see in the repo: [bootc/README.md](https://github.com/gpillon/k4all/blob/main/bootc/README.md) (the image and how it's built) and [k4all-anaconda-addon/README.md](https://github.com/gpillon/k4all/blob/main/k4all-anaconda-addon/README.md) (the installer addon and its kickstart options)

## Other useful stuff:
- [Upgrade Keycloak 23 → 26 + PostgreSQL 16 → 17 via ArgoCD](Upgrade-Keycloak-23-→-26---PostgreSQL-16-→-17-via-ArgoCD)
