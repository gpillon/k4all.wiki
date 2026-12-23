# Backups (v2.7.5)

From v2.7.5 (k4all-operator v0.7.3) k4all can back up the cluster with [Velero](https://velero.io). A backup can take namespaces with their objects, the data of their volumes, and virtual machines with their disks. It is optional, and off by default: a cluster that does not turn it on gets no Velero, and the upgrade to v2.7.5 does not install it.

The full guide is in the repo: [docs/velero.md](https://github.com/gpillon/k4all/blob/main/docs/velero.md).

## Turn it on

Use the k4all addon's **Settings → Backups** page, or the ClusterConfig:

```yaml
spec:
  features:
    velero:
      enabled: true
      nodeAgent: true                   # the default
      defaults:
        volumeMethod: SnapshotAndCopy   # or Snapshot, FileCopy
        backupTTL: 720h                 # Velero's default: 30 days
```

A kickstart can set the same `features.velero` at install.

k4all installs:

- Velero, in the namespace `velero`, with its node agent;
- the plugin for S3 storage (Ceph's object store, MinIO, AWS);
- with Virtualization on, KubeVirt's plugin for VMs;
- the [Cellar](Headlamp-plugin#cellar-v275) console in Headlamp, with its roles. From v2.7.7 (Cellar 0.1.1) its page shows how far the install is, and opens when it is done.

## Where backups go

k4all creates no storage location. Velero waits for one: the ClusterConfig condition `VeleroReady` reads `NoStorageLocation` until you add one in Cellar.

A storage location is an S3 bucket.

- **Outside the cluster** (MinIO on another machine, a NAS with S3, AWS): the backups outlive the cluster. This is the one to have.
- **On the cluster's own Ceph** (Rook's object store): fine to restore a namespace, but lost with the cluster.

## Volume methods

| Method | What it keeps |
|---|---|
| `SnapshotAndCopy` (the default) | A CSI snapshot, then the node agent copies its data to the storage location. A real backup. |
| `Snapshot` | A CSI snapshot only, kept in the volume's own storage. The data does not leave the cluster. |
| `FileCopy` | The node agent copies the volume's files through the pod that mounts it, with no snapshot. The files are read while the apps write. Volumes no running pod mounts are skipped, and block volumes (VM disks) cannot be copied this way. |

`SnapshotAndCopy` and `FileCopy` need the node agent.

From v2.7.5 TopoLVM volumes can be snapshotted too: the VolumeSnapshotClass is `topolvm-provisioner-snapshot` ([#134](https://github.com/gpillon/k4all/issues/134)).

## Virtual machines

With Virtualization on, a backup of a VM takes the VM with its disks, its DataVolumes and its running pod. KubeVirt freezes the guest's filesystems around the snapshot. VM disks on `ceph-rbd` are block volumes: back them up with snapshots, not with `FileCopy`.

KubeVirt publishes its Velero plugin for amd64 only. With Virtualization on, k4all-operator runs Velero's server on amd64 nodes. On a cluster with no amd64 node it leaves the plugin out, so there are no VM backups there.

## Turning it off

Turning Velero off is refused while a backup or a restore runs. Cellar goes with Velero.

These stay:

- the namespace `velero`;
- Velero's CRDs;
- what Cellar made (storage locations, schedules, backups);
- the locations' credentials Secrets and Velero's ConfigMaps;
- every backup in the storage locations.

Turned on again, Velero finds them.
