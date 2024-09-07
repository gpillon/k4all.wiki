OFC, [kubevirt](https://kubevirt.io/user-guide/) WORKS! :D 

Just run:

```bash
# Point at latest release
export RELEASE=$(curl https://storage.googleapis.com/kubevirt-prow/release/kubevirt/kubevirt/stable.txt)
# Deploy the KubeVirt operator
kubectl apply -f https://github.com/kubevirt/kubevirt/releases/download/${RELEASE}/kubevirt-operator.yaml
# Create the KubeVirt CR (instance deployment request) which triggers the actual installation
kubectl apply -f https://github.com/kubevirt/kubevirt/releases/download/${RELEASE}/kubevirt-cr.yaml
# wait until all KubeVirt components are up
kubectl -n kubevirt wait kubevirt kubevirt --for condition=Available

curl -O -L https://github.com/kubevirt/kubevirt/releases/download/${RELEASE}/virtctl-${RELEASE}-linux-amd64
mv virtctl-${RELEASE}-linux-amd64 /usr/local/bin/virtctl
chmod +x /usr/local/bin/virtctl
```

Add this if your host doesn't support the KVM virtualization or just for testing purposes:
```bash
kubectl -n kubevirt patch kubevirt kubevirt --type=merge --patch '{"spec":{"configuration":{"developerConfiguration":{"useEmulation":true}}}}'
```

Sample kubevirt VM:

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
      # nodeSelector: # Optional Select the host to pin the vm
        # kubernetes.io/hostname: kube-control-0h3ob.mkt.local  # Optional Select the host to pin the vm
      volumes:
        - containerDisk:
            image: kubevirt/cirros-registry-disk-demo
          name: rootdisk
```

Sample Network Attachment Definition:
```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: ovs-net-conf
  namespace: default
spec:
  config: |-
    {
     "cniVersion":"0.3.1",
     "type":"ovs",
     "bridge":"ovs-bridge",
     "ipam":{
        "type":"host-local",
        "subnet":"192.168.220.0/24",
        "rangeStart":"192.168.220.211",
        "rangeEnd":"192.168.220.213",
        "gateway":"192.168.220.1",
        "routes":[
           {
              "dst":"0.0.0.0/0"
           }
        ]
     }
    }
```

and then run 

```bash
virtctl start small-vm
virtctl console small-vm
```
now enjoy your Cirros :) 

# NOTES 
install CDI 
```bash
export TAG=$(curl -s -w %{redirect_url} https://github.com/kubevirt/containerized-data-importer/releases/latest)
export VERSION=$(echo ${TAG##*/})
kubectl create -f https://github.com/kubevirt/containerized-data-importer/releases/download/$VERSION/cdi-operator.yaml
kubectl create -f https://github.com/kubevirt/containerized-data-importer/releases/download/$VERSION/cdi-cr.yaml
```

then:
```bash
kubectl patch cdi cdi --patch '{"spec": {"config": {"podResourceRequirements": {"limits": {"memory": "5G"}}}}}' --type merge
```

```bash
kubectl patch cdi cdi --patch '{"spec": {"config": {"podResourceRequirements": {"limits": {"memory": "5G"}}}}}' --type merge
```

```bash
curl -O https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img
virtctl image-upload dv cirros --size=30000000 --image-path=cirros-0.6.2-x86_64-disk.img --insecure
```

## OPNSense
```bash
curl -O https://mirror.ams1.nl.leaseweb.net/opnsense/releases/24.7/OPNsense-24.7-vga-amd64.img.bz2
bzip2 -d OPNsense-24.7-vga-amd64.img.bz2
virtctl image-upload pvc opnsense-24-7 --image-path=/var/home/core/OPNsense-24.7-vga-amd64.img --size=2.5Gi --insecure
FQDN=$(hostname -f)
cat <<EOF | kubectl apply -f -
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: ovs-net-vlan7
  namespace: default
spec:
  config: >-
    { "cniVersion": "0.3.1", "type": "ovs", "bridge": "ovs-bridge", "vlan": 7,
    "ipam": { "type": "host-local", "subnet": "192.168.7.0/24" } }
---
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  labels:
    fw.kubevirt-manager.io/vm-name: opnsesnee
    kubevirt-manager.io/managed: 'true'
    kubevirt.io/domain: opnsesnee
  name: opnsesnee
  namespace: default
spec:
  running: true
  template:
    metadata:
      creationTimestamp: null
      labels:
        fw.kubevirt-manager.io/vm-name: opnsesnee
        kubevirt-manager.io/managed: 'true'
        kubevirt.io/domain: opnsesnee
    spec:
      architecture: amd64
      domain:
        cpu:
          cores: 2
          sockets: 1
          threads: 1
        devices:
          disks:
            - disk: {}
              name: disk1
            - disk:
                bus: virtio
              name: disk3
          interfaces:
            - bridge: {}
              name: ovs-net7
            - masquerade: {}
              name: default
          networkInterfaceMultiqueue: true
        firmware:
          bootloader:
            bios: {}
        machine:
          type: q35
        resources:
          requests:
            memory: 2Gi
      networks:
        - name: default
          pod: {}
        - multus:
            networkName: ovs-net-vlan7
          name: ovs-net7
      nodeSelector:
        kubernetes.io/hostname: $FQDN
      volumes:
        - dataVolume:
            name: opnsense-24-7-dv
          name: disk1
        - cloudInitNoCloud:
            networkData: |
              version: 1
              config: {}
            userData: |
              #cloud-config
              manage_etc_hosts: true
              hostname: opnsesnee
              ssh_pwauth: true
          name: disk3
EOF
```
