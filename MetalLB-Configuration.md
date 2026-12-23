# MetalLB Configuration

MetalLB allows the use of `LoadBalancer` services in Kubernetes environments that do not rely on cloud service providers. It is especially useful in a home environment where dynamic external IP allocation is needed.

## Configuring IP Addresses for LoadBalancer services
You need to configure MetalLB with a pool of IP addresses it can use. Here is an example configuration (you can paste directy  in the Kubernetes dashboard):

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: my-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.10.0/24
  - 192.168.9.1-192.168.9.5
  - fc00:f853:0ccd:e799::/124
```

With this setup, MetalLB is now able to allocate IP addresses for LoadBalancer services within the specified range.

## Ingress IP on HA clusters with kube-vip (v2.4.0 and later)

On HA clusters with kube-vip, from v2.4.0, the ingress IP (Traefik's dedicated IP, `spec.ingress.traefik.dedicatedIP`) is announced by kube-vip, not by MetalLB: its Service gets kube-vip's class, `kube-vip.io/kube-vip-class`.

kube-vip holds the API VIP and the LoadBalancer Services of that class. MetalLB takes the Services without a class, so no address has two announcers. Your own LoadBalancer Services, without a class, stay with MetalLB.

More: [Moving from ingress-nginx to Traefik (v2.4.0)](Moving-from-ingress-nginx-to-Traefik-(v2.4.0)) and [docs/upgrades.md, kube-vip on HA clusters](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md#kube-vip-on-ha-clusters).

## The ingress pool (v2.7.2 and later)

Traefik's dedicated IP (`spec.ingress.traefik.dedicatedIP`) comes from MetalLB's pool `metallb-system/k4all-ingress-pool`. From v2.7.2 that pool no longer auto-assigns: only a Service that asks for the address by name gets it, so no other LoadBalancer Service can take the ingress's IP. A Service that took it before the hop keeps it until it is made again.

For your own LoadBalancer Services, use a pool of your own, as above.

## Clusters of control planes only (v2.7.6 and later)

kubeadm labels control-plane nodes `node.kubernetes.io/exclude-from-external-load-balancers`, and MetalLB announces no address from a node with that label. On a cluster with no worker, a single node included, a LoadBalancer address (a dedicated ingress IP too) answered on the node but not from the network.

From v2.7.6 (k4all-operator v0.7.4) MetalLB announces from control-plane nodes when it has to:

| `spec.networking.loadBalancer.announceFromControlPlane` | MetalLB announces from control-plane nodes |
|---|---|
| left out (**Automatic** in Headlamp) | while no node outside the control plane can run pods |
| `true` | always |
| `false` | never |

It is also in Headlamp, in **Settings → Networking → Load balancer (MetalLB)**. After the upgrade, addresses that answered only on the node can answer from the network: set `false` before the upgrade to keep the old behaviour. Cilium's L2 announcements are not concerned.

More: [docs/networking.md, LoadBalancer addresses from the control plane](https://github.com/gpillon/k4all/blob/main/docs/networking.md#loadbalancer-addresses-from-the-control-plane).

## Cilium clusters: no CiliumLoadBalancerIPPool with the ingress's dedicated IP (until v2.8.0)

On a cluster with Cilium where Traefik has a dedicated IP, **don't create a CiliumLoadBalancerIPPool** ([#176](https://github.com/gpillon/k4all/issues/176), until v2.8.0). As soon as any such pool exists, Cilium's LB IPAM takes Traefik's Service too, and MetalLB and Cilium fight over it: the ingress address comes and goes many times a second, and requests to it fail. A LoadBalancer Service of yours without a class flaps between the two as well.

- This holds even for a pool whose `serviceSelector` takes only the Services with Cilium's class (`io.cilium/l2-announcer`): the pool alone starts it. Deleting the pool stops it.
- For other LoadBalancer Services on such a cluster, use a MetalLB IPAddressPool of your own, with an L2Advertisement for it.

More: [docs/upgrades.md, Ingress: Traefik](https://github.com/gpillon/k4all/blob/main/docs/upgrades.md#ingress-traefik-v240).
