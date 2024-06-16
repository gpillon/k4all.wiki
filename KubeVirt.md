

sample kubevirt VM:

```yaml
apiVersion: kubevirt.io/v1alpha3
kind: VirtualMachine
metadata:
  name: small-vm
  namespace: default
spec:
  running: true
  template:
    metadata:
      creationTimestamp: null
      labels:
        kubevirt.io/vm: small-vm
    spec:
      architecture: amd64
      dnsConfig:
        nameservers:
          - 1.1.1.1
          - 8.8.8.8
      dnsPolicy: None
      domain:
        devices:
          disks:
            - disk:
                bus: virtio
              name: rootdisk
          interfaces:
            - bridge: {}
              name: ovs-net
        machine:
          type: q35
        resources:
          requests:
            memory: 512M
      networks:
        - multus:
            networkName: ovs-net-conf
          name: ovs-net
      nodeSelector:
        kubernetes.io/hostname: kube-control-0h3ob.mkt.local
      volumes:
        - containerDisk:
            image: kubevirt/cirros-registry-disk-demo
          name: rootdisk
```