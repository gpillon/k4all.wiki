# The k4all Small Wiki

> This wiki covers the **bootc line (v2.x)** of k4all. v1 (Fedora CoreOS) lives in the [`v1.x` branch](https://github.com/gpillon/k4all/tree/v1.x) of the repo: pages marked *v1 (Fedora CoreOS) only* are for v1.

This repository is dedicated to documenting and guiding the setup and configuration of a home Kubernetes cluster. Here, you'll find detailed guides and specific configurations for utilizing Kubernetes in a smaller scale environment, ideal for development, testing, or learning purposes.

## Upgrades and v2.x news
- **[Upgrading k4all (v2.x)](Upgrading-k4all-(v2.x))**: the v2.2.4 bridge, the release ladder, `k4all-upgrade`, upgrades from Headlamp
- **[Moving from ingress-nginx to Traefik (v2.4.0)](Moving-from-ingress-nginx-to-Traefik-(v2.4.0))**: what changes, and how to move your Ingresses
- **[Headlamp plugin](Headlamp-plugin)**: the k4all section in the dashboard (from v2.4.0)
- **[Known issue: kube-vip on HA clusters (v2.0–v2.2.3)](https://github.com/gpillon/k4all/wiki/Known-issue:-kube-vip-on-HA-clusters-(v2.0–v2.2.3))**: read it before the bridge
- The full upgrade reference is in the repo: [docs/upgrades.md](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md)

## FAQ
- **[Setting Static IPs on Control Plane](Control-Plane-Static-IPs)**
- **[Node not starting, Failed Units: 1, ovsdb-server.service](Node-not-starting,-failing-unit-"ovsdb‐server.service")**

## What You Will Find in This Wiki
- **[How to Scale your Cluster](How-to-Scale-your-Cluster)**: HA modes, joining control plane and worker nodes, multi-node upgrades
- **[Removing a Node](Removing-a-Node)**: take a node out of the cluster and out of etcd
- **[MetalLB Configuration](MetalLB-Configuration)**: Instructions for configuring MetalLB to manage Load Balancers in your cluster.
- **[Creating a VLAN with OVS CNI](Creating-a-VLAN-with-OVS-CNI)**: Guides on how to implement advanced virtual networking with Multus and OVS CNI.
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
