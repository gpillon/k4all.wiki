OFC, [kubevirt](https://kubevirt.io/user-guide/) WORKS! :D 

From Version 1.4.0 Kubevirt is a selectable feature in k4all.

On v2.x, turn it on:
- at install: "Enable KubeVirt (virtualization)" in the K4All screen of the attended ISO, or `--virt` in a kickstart;
- later: **Virtualization** in Headlamp (**k4all > Settings > Features**, see [Headlamp plugin](Headlamp-plugin)), or in the ClusterConfig:

```yaml
spec:
  features:
    virt:
      enabled: true
      emulation: auto
```

The k4all-operator then installs KubeVirt, CDI and virtctl, and the VM console: from v2.7.0 [Hangar](#hangar-v270-and-later), with Hangar's node agent and snapshot-controller; up to v2.6.x kubevirt-manager.

A few things that changed on v2.x:

- **v2.6.5**: `emulation: auto` uses KVM on the nodes that have it. Before, every cluster ran its VMs in software emulation. A manual edit of `useEmulation` in the KubeVirt CR is reverted: set `features.virt.emulation` instead (`auto`, `"true"`, `"false"`).
- **v2.6.6**: turning Virtualization off is refused while VMs or their disks exist. On a cluster where it was turned off on v2.6.5 or earlier ([#94](https://github.com/gpillon/k4all/issues/94)), follow the data-safe recovery in that issue before you turn it on again: the usual fix, clearing finalizers, deletes the VM disks.
- **v2.7.0**: the **Virtualization** page of the [Headlamp plugin](Headlamp-plugin) sets the KubeVirt feature gates, where the VMs keep their EFI and TPM state, and the metadata service for VMs (instance metadata, SSH keys and tokens, in the OpenStack and EC2 formats). The metadata service is on for new installs with Virtualization, and off on existing clusters until you turn it on. See [docs/headlamp-plugin.md, Virtualization settings](https://github.com/gpillon/k4all/blob/main/docs/headlamp-plugin.md#virtualization-settings-v270).

On v1 (Fedora CoreOS), set

```json
...
 "features": {
    "virt": {
      "enabled": "true",
      "emulation": "auto"
    }
  },
...
```

in your config `/etc/k4all-config.json` and run script `/usr/local/bin/setup-feature-virt.sh`. And then go to "https://kubevirt-manager.<YOUR-IP>.nip.io" to open the dashboard

## Hangar (v2.7.0 and later)

[Hangar](https://github.com/kalik1/hangar) is the VM console in Headlamp. It replaced kubevirt-manager in v2.7.0 (Hangar 0.1.1), and comes with Virtualization.

At the v2.7.0 hop the operator removes kubevirt-manager, unless it is `management: Unmanaged` in the ReleaseManifest. It keeps what is still in use (the PriorityClasses `vm-standard` and `vm-preemptible` that its VMs name, its image catalog while it holds images, its namespace while your objects are in it), and the **Components** page lists it. VMs, VMIs, DataVolumes and PVCs are not touched. A cluster restored from 1.x has kubevirt-manager Unmanaged already: it keeps running next to Hangar, and removing it is up to you. Details: [docs/release-notes/v2.7.0.md](https://github.com/gpillon/k4all/blob/main/docs/release-notes/v2.7.0.md).

`hangar-node-agent` is a privileged DaemonSet (namespace `hangar-system`) behind Hangar's Hardware tab and PCI passthrough. To leave it out, set `features.virt.hangar.nodeAgent: false`.

### Hangar 0.2.0 (v2.7.2)

- **The Guest tab**: what the VM's QEMU guest agent reports: the OS, CPUs and load, memory, disks, filesystems, network interfaces, logged-in users, SSH keys.
- **The Files tab**: the VM's files next to your PC's, copies both ways, and edit on your PC with each save written back. In Firefox and Safari, the VM's side only: upload and download.
- **Published ports** (Configure → Published ports): a VM's ports inside the cluster, on every host's port, on an address of its own, or at a web address through the ingress, with a certificate from a cert-manager issuer.
- **The console resizes the VM's desktop** to its window, with the VirtIO video card.
- **The New VM wizard** adds the user `k4all` through cloud-init and installs the guest agent on Ubuntu and Debian.

The Guest and Files tabs go through Hangar's **guest bridge**, the component `hangar-guest-bridge`: one pod per node, behind an API that the API server checks against the user's RBAC. k4all installs it with Virtualization. To leave it out:

```yaml
spec:
  features:
    virt:
      hangar:
        guestBridge: false    # absent: installed with Virtualization
```

or turn off **Hangar guest bridge** on the Virtualization page.

The Files tab needs the role `hangar-guest-admin`, which no other role includes: bind it on its own, next to `hangar-viewer`. Where the guest agent runs as root (Debian, Ubuntu) or SYSTEM (Windows), that role is root on the VM's files, so bind it as strictly as root SSH into that guest. On Fedora and the RHEL family SELinux confines the agent, and the Files tab offers the guest-side change that lets it reach every file.

Windows guests were not tested with the Guest and Files tabs and the console resize in v2.7.2 ([kalik1/hangar#19](https://github.com/kalik1/hangar/issues/19)). The full guide, with the roles and the limits: [docs/guest-bridge.md](https://github.com/gpillon/k4all/blob/main/docs/guest-bridge.md).

### Hangar 0.3.0 (v2.7.3)

- **The remote desktop (RDP) console** in the browser. A guest bridge pod tunnels it to the VM's RDP port over the cluster network, so nothing is published outside the cluster. You sign in with the guest's own account: the password is never stored, and the bridge never sees the sign-in. It has H.264, sound and the clipboard both ways. It needs the role `hangar-vm-operator`; `hangar-viewer` sees whether a VM answers.
- **Windows' Remote Desktop turned on from Hangar** (Configure → Remote desktop (RDP) → In Windows, with `hangar-guest-admin`), and 60 frames per second. Both can be undone.
- Remote desktop sessions hold an API server seat for their whole life: the guest bridge brings the FlowSchema and PriorityLevelConfiguration `hangar-remote-desktop`, so they compete only with each other.

The guide: [docs/guest-bridge.md](https://github.com/gpillon/k4all/blob/main/docs/guest-bridge.md), *The remote desktop*.

### Hangar 0.3.1 (v2.7.6)

The routes of a Linux guest show again, as `ip route` lists them ([kalik1/hangar#74](https://github.com/kalik1/hangar/issues/74)).

## Upload n image

From v2.7.6 image uploads from Hangar work again ([k4all-operator#138](https://github.com/gpillon/k4all-operator/issues/138)). k4all-operator publishes CDI's upload proxy through Traefik as `cdi-uploadproxy.<ingress domain>` (HTTPS only), unless you set CDI's `uploadProxyURLOverride` or an Ingress of your own.

With virtctl:

```bash
curl -O https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img
virtctl image-upload dv cirros --size=30000000 --image-path=cirros-0.6.2-x86_64-disk.img --insecure
```

## Cirros Sample VM:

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
            - masquerade: {}
              name: default
        machine:
          type: q35
        resources:
          requests:
            memory: 512M
      networks:
        - name: default
          pod: {}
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

# OPNSense Example
```bash
curl -O https://mirror.ams1.nl.leaseweb.net/opnsense/releases/24.7/OPNsense-24.7-vga-amd64.img.bz2
bzip2 -d OPNsense-24.7-vga-amd64.img.bz2
virtctl image-upload pvc opnsense-24-7 --image-path=OPNsense-24.7-vga-amd64.img --size=12Gi --insecure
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
EOF
```
