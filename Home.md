# The k4all Small Wiki

This repository is dedicated to documenting and guiding the setup and configuration of a home Kubernetes cluster. Here, you'll find detailed guides and specific configurations for utilizing Kubernetes in a smaller scale environment, ideal for development, testing, or learning purposes.

## FAQ
- **[Setting Static IPs on Control Plane](Control-Plane-Static-IPs)**
- **[Node not starting, Failed Units: 1, ovsdb-server.service](Node-not-starting,-failing-unit-"ovsdb‐server.service")**

## What You Will Find in This Wiki
- **[MetalLB Configuration](MetalLB-Configuration)**: Instructions for configuring MetalLB to manage Load Balancers in your cluster.
- **[Creating a VLAN with OVS CNI](Creating-a-VLAN-with-OVS-CNI)**: Guides on how to implement advanced virtual networking with Multus and OVS CNI.
- **[KubeVirt](KubeVirt)**: Manage Your VMS :)
- **[Kubernetes updates](Kubernetes-updates)**: How to update kubernetes minor version (not patch!)
- **[Running K4all Locally on MacOS (Arm-Based)](Run-VM-on-MacOS-(Arm-Based))**: Test K4all on your MAC! 
- **[Running K4all Locally on Linux x86_64](Running-K4all-Locally-on-Linux-(x86_64))**: Test K4all on your Linux! 
- **[Proxy Setup](Proxy-Configuration)**: Configure node-wide proxy


I hope these resources help you maximize your home Kubernetes cluster!

You can find some informations about installation here: 
- [Geeky Stuff: Build Process](https://github.com/gpillon/k4all/wiki/Geeky-Stuff:-Build-Process) 
- [Geeky Stuff: Installation Process](https://github.com/gpillon/k4all/wiki/Geeky-Stuff:-Installation-Process)

## Other useful stuff:
- [Upgrade Keycloak 23 → 26 + PostgreSQL 16 → 17 via ArgoCD](Upgrade-Keycloak-23-→-26---PostgreSQL-16-→-17-via-ArgoCD)