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
