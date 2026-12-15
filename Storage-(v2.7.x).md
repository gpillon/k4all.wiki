# Storage (v2.7.x)

k4all has three kinds of persistent storage:

| | StorageClass | Volumes | From |
|---|---|---|---|
| **TopoLVM** (the default) | `topolvm-provisioner` | on the disk of one node, in the `vg_data` volume group | always |
| **Rook/Ceph** (optional) | `ceph-rbd`, `ceph-cephfs` | shared: block volumes for VM disks that move live, and shared files | v2.7.0 (CephFS v2.7.2) |
| **NFS** (optional) | one per NFS server entry | shared files (ReadWriteMany) on an NFS server you run | v2.7.2 |

You set them on the **Storage** page of the [Headlamp plugin](Headlamp-plugin) (**k4all > Storage**), or in the ClusterConfig. The full references are in the repo: [docs/rook.md](https://github.com/gpillon/k4all/blob/main/docs/rook.md) and [docs/nfs.md](https://github.com/gpillon/k4all/blob/main/docs/nfs.md).

## TopoLVM

The installer puts 80% of the disk in the OS volume group and the rest in `vg_data`. TopoLVM makes its volumes there, in its thin pool `vg_data/thin-pool`. A TopoLVM volume lives on one node, so what uses it stays with that node. For volumes that several nodes share, or VM disks that move live, use Ceph or NFS.

From v2.7.2 `fstrim.timer` trims the TopoLVM volumes every week. From v2.7.5 TopoLVM volumes can be snapshotted ([#134](https://github.com/gpillon/k4all/issues/134)): once the snapshot API is served (Virtualization, Rook, NFS or Velero on), k4all makes the VolumeSnapshotClass `topolvm-provisioner-snapshot`, once. A TopoLVM snapshot is a thin snapshot in the same volume group of the same node, not a backup: for backups see [Backups (v2.7.5)](Backups-(v2.7.5)).

## Rook/Ceph (v2.7.0 and later)

Turn it on with **Storage** in the plugin, or `features.rook.enabled: true`. k4all installs Rook, the Ceph CSI drivers and the [Cairn](Headlamp-plugin#hangar-and-cairn) console. Then it creates, **once**: the Ceph cluster, the pool `vm-pool`, the StorageClass `ceph-rbd` (shared block volumes, so VMs can live-migrate) and the VolumeSnapshotClass `ceph-rbd-snapshot`.

From then on the Ceph cluster is yours: manage it in Cairn, or with kubectl. k4all keeps only a few of its fields: the Ceph image, so Ceph follows the release, and with monitoring on the monitoring fields.

- **3 nodes by default.** Below 3 schedulable nodes nothing is created. `features.rook.smallCluster: Allow` creates it anyway, with one mon and a pool size equal to the node count. That means no redundancy: a failed disk loses data.
- **Memory.** Rook requests 1 GiB per OSD and 512 MiB per mon and mgr. With Virtualization too, plan at least 8 GiB per node.
- **Turning Rook off** is refused while a Ceph cluster exists. k4all never wipes disks: before you turn Rook on again, wipe `/var/lib/rook` on every node and the disks the OSDs used.

### Which disks

By default an OSD goes on every blank disk of every node. A disk with a filesystem or an LVM signature is skipped, so the OS disk and TopoLVM's volume group are safe. Two settings narrow it:

- `features.rook.storage.deviceFilter`, a regular expression of disk names such as `^sdb$`;
- from v2.7.2, `features.rook.storage.nodes`: the nodes that get OSDs, and their devices. It's the only way to give Ceph a **logical volume**, which must be thick (not in TopoLVM's thin pool) and carry no signature.

Both are read once, when k4all creates the Ceph cluster. On a cluster that exists already, add OSDs in the CephCluster itself: see [docs/rook.md, Which disks](https://github.com/gpillon/k4all/blob/main/docs/rook.md#which-disks).

### New in v2.7.2

- **CephFS**: the StorageClass `ceph-cephfs`, shared files (ReadWriteMany) next to `ceph-rbd`. It comes with every Ceph cluster k4all creates from v2.7.2. On a cluster made before, it is **not** created: turn it on with `features.rook.filesystem.enabled: true`, or **CephFS: On** on the Storage page. Pods that share a CephFS volume need the same `securityContext.seLinuxOptions.level`: a pod with another level makes the kubelet relabel the volume, and the other pods get `Permission denied`.
- **The Ceph CSI build for older CPUs**: cephcsi v3.18 needs an x86-64-v3 CPU on amd64, and its plugins crash-loop on older CPUs (Intel before Haswell, older AMD). k4all picks the build for the whole cluster from the CPU level each node reports (`features.rook.csi.imageVariant`: `Auto`, the default, `Standard` or `OlderCPUs`). The `-rocky9` override some clusters set by hand on v2.7.0 or v2.7.1 keeps working, and can be dropped: see [docs/rook.md](https://github.com/gpillon/k4all/blob/main/docs/rook.md#the-ceph-csi-image-for-older-cpus).
- **The crash collector** is on for Ceph clusters k4all creates. On a cluster k4all created before, it is turned on once, unless someone changed it. It posts the crash dumps already on the nodes, so `RECENT_CRASH` may show at once: archive them in Cairn. It doesn't hold upgrades.
- **Monitoring**, opt-in (`features.rook.monitoring`): Ceph's metrics and alert rules for a Prometheus Operator you run. k4all ships no Prometheus.
- **Small clusters**: below 3 replicas k4all creates the pool `builtin-mgr`, so Ceph's mgr modules work on 1 or 2 nodes.

## NFS StorageClasses (v2.7.2 and later)

k4all can use NFS servers you already run, a Linux server or a NAS. It installs csi-driver-nfs and makes one StorageClass per server entry. The volumes are shared filesystems (ReadWriteMany): several pods on several nodes use the same files, and VMs on them move live. Hangar offers them as shared datastores.

```yaml
spec:
  features:
    nfs:
      enabled: true
      classes:
        - name: nas                  # the StorageClass
          server: nas.example.lan    # an address, or a name every node resolves
          share: /srv/k4all          # the export
```

What the server needs:

- **NFSv4** (4.1 by default) and **TCP port 2049** open to every node;
- **numeric owners**: files keep the user and group numbers the apps write;
- **root not squashed** for the nodes;
- **no SELinux labels with NFS 4.2**: keep 4.1 if the server exports them.

The **probe** checks each server through its StorageClass, from two nodes, and the Storage page says in words what is wrong. After you fix the server, **Probe now** runs it again.

Good to know:

- k4all mounts NFS `hard`. While the server doesn't answer, the pods that use its volumes hang (the nodes don't), and they go on once it is back.
- The server and the share of an entry can't change: to move to another one, add a new entry.
- Turning NFS off is refused while NFS volumes exist.

The server side, for knfsd, TrueNAS and Synology: [docs/nfs.md](https://github.com/gpillon/k4all/blob/main/docs/nfs.md).

## The default StorageClass (v2.7.2 and later)

`spec.storage.defaultClass` names the class of the claims that name none: `topolvm-provisioner`, `ceph-rbd`, or an NFS entry. Left out, TopoLVM stays the default, as before. k4all marks the new default before the old one gives it up, so the cluster always has one.

```yaml
spec:
  storage:
    defaultClass: nas
```

The Storage page sets it too (**Default storage class**).

## Not yet

Moving volumes from one StorageClass to another comes in v2.8.x. An ID mapping setting for NFS servers that send user names isn't there yet either.
