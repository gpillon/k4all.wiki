# MetalLB Configuration

MetalLB allows the use of `LoadBalancer` services in Kubernetes environments that do not rely on cloud service providers. It is especially useful in a home environment where dynamic external IP allocation is needed.

## Configuring IP Addresses for LoadBalancer services
You need to configure MetalLB with a pool of IP addresses it can use. Here is an example configuration (you can paste directy  in the Kubernetes dashboard):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: metallb-system
  name: config
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 192.168.1.240/28
```

With this setup, MetalLB is now able to allocate IP addresses for LoadBalancer services within the specified range.