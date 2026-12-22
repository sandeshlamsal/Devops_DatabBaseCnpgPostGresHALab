# PostgreSQL Backups: S3 Object Storage and Local Mac MinIO Option

**Status:** Design documented; not deployed or tested  
**Last updated:** 21 December 2026  
**Current lab:** VMware Fusion on one Intel MacBook Pro, K3s `v1.37.4+k3s1`, CloudNativePG operator `1.31.0`, PostgreSQL cluster `postgres-ha` (3 instances)

> This document describes the backup destination design. It does not claim that a backup, MinIO server, S3 bucket, Barman plugin, or restore test has been configured.

## 1. Why PostgreSQL needs object storage

The current PostgreSQL cluster is healthy and has three instances, but the backup inventory returned no `Backup` resources, no `ScheduledBackup` resources, and no backup configuration in `Cluster/postgres-ha`.

The three database PVCs are 5 GiB each, use the `local-path` StorageClass, and are node-local. Their PV reclaim policy is `Delete`. These volumes are database working storage, not an independent backup destination.

Streaming replication protects availability against some instance failures. It is not a backup: accidental deletion, logical corruption, or unwanted changes can be replicated to the standbys. A separate backup copy is needed to recover from those events.

For physical PostgreSQL backup and point-in-time recovery (PITR), the design needs:

1. **Base backup** — a consistent physical copy of the PostgreSQL data directory.
2. **WAL archive** — continuous archiving of PostgreSQL Write-Ahead Log segments generated after and around the base backup.
3. **Object storage** — a durable destination accessible from the Kubernetes Pods for both base-backup objects and WAL objects.
4. **Credentials** — least-privilege credentials supplied to the backup integration through Kubernetes Secrets, never committed to Git.
5. **Restore test** — restore into a separate disposable PostgreSQL cluster and verify data and recovery behavior.

A successful backup job alone is not proof of recoverability. The project exit criterion is a successful restore, followed by a PITR exercise and recorded recovery time.

## 2. What S3-compatible object storage provides

Amazon S3 is an object-storage service accessed through an HTTP API. Applications store objects in buckets and address them using object keys. The backup integration does not require the destination to be AWS S3 specifically if it supports the S3 API features that the Barman tooling uses.

For this lab, an S3-compatible service gives CloudNativePG/Barman a destination for:
- PostgreSQL base-backup data;
- archived WAL segments;
- backup metadata needed to identify and restore a backup.

The Kubernetes cluster must be able to reach the object-storage endpoint over the VMware NAT network. An endpoint that is only reachable as `localhost` on the Mac will not work from a PostgreSQL Pod.

## 3. Destination options

| Option | What it is | Advantages | Limitations |
|---|---|---|---|
| Amazon S3 | Managed cloud object storage | Separate physical failure domain; durable managed service; realistic production-like destination | Requires AWS account, permissions, network access, and potentially charges |
| MinIO on the Mac | Local S3-compatible object store hosted on the Mac | No cloud bucket required; useful for learning S3 APIs, buckets, credentials, uploads, WAL archive, and restore workflows | Shares the Mac's physical failure domain with the VMs; not independent DR |
| Another S3-compatible service | Self-hosted or hosted object storage | Can provide an endpoint outside the Mac | Compatibility, support, durability, and operational responsibility vary by product |

### 3.1 Proposed local topology

The proposed local learning topology is:

```text
Intel MacBook Pro
|
+-- VMware Fusion NAT network (172.16.204.0/24)
|   |
|   +-- K3s server: 172.16.204.133
|   +-- K3s worker1: 172.16.204.134
|   +-- K3s worker2: 172.16.204.135
|   +-- K3s worker3: 172.16.204.136
|       |
|       +-- CloudNativePG postgres-ha (3 instances)
|           |
|           +-- Barman Cloud Plugin
|               |
|               +-- S3-compatible endpoint on the Mac
|
+-- Local object-store service (candidate: MinIO-compatible)
    |
    +-- Bucket: postgres-backups
        +-- base backups
        +-- WAL archive
```

The actual Mac-side address reachable from the VMware NAT network has **not yet been verified**. Do not assume `localhost`, `127.0.0.1`, or an unverified gateway address. Before configuring CNPG, identify the Mac's host-side VMware NAT address, confirm routing from a worker/Pod, and test the S3 API endpoint from inside the cluster.

### 3.2 MinIO option — important project status caveat

MinIO is an S3-compatible object-storage implementation and has historically been used for local development and S3 API testing. However, the original `minio/minio` Community Edition GitHub repository was archived on 25 April 2026 and is read-only. MinIO's current project information says the Community Edition is source-only; the old prebuilt community binaries are legacy and are no longer maintained. The project lists AIStor Free as an alternative.

Therefore:

- MinIO is documented here as the requested **local S3-learning option**, not as an automatically approved production dependency.
- Do not blindly pull an unpinned `latest` image or rely on old setup tutorials.
- If we use a legacy Community Edition container for a disposable lab exercise, pin the exact image/version, understand that it is unmaintained, keep it off the public internet, and do not store the only copy of important data there.
- The old Community Edition web console may not be available in legacy builds; bucket and credential administration may require the MinIO Client (`mc`) or S3 API tooling.
- Before deployment, decide whether to use a suitable supported MinIO distribution (including checking its current terms) or another actively maintained S3-compatible implementation. The Barman Cloud Plugin documentation for the selected version must be checked for compatibility.

A local MinIO server on one Mac is a single-node development endpoint. Multiple containers on that same Mac do not create an independent physical failure domain.

## 4. CloudNativePG version and backup integration

The installed operator image was observed as:

```text
ghcr.io/cloudnative-pg/cloudnative-pg:1.31.0
```

The installed CRDs expose the native `barmanObjectStore` backup method. This matters because CloudNativePG 1.31 is the last minor release that includes the built-in native Barman Cloud integration. Native `spec.backup.barmanObjectStore` support is removed starting in CloudNativePG 1.32.0. The native integration has been deprecated in favor of the **Barman Cloud CNPG-I Plugin**.

**Design decision:** use the Barman Cloud Plugin for the forward-looking implementation rather than building a new long-lived configuration around the deprecated native integration. Before applying manifests, select a plugin release explicitly documented as compatible with the installed CNPG 1.31.0 operator and review its installation and upgrade guidance. Do not upgrade the operator or change the backup API as part of this initial destination setup.

The plugin provides physical online backups, WAL archiving and restore, full-cluster recovery, and PITR. It uses an object-store configuration resource and a plugin-based Cluster configuration. The exact manifest and credential fields must come from the selected plugin version's official documentation; do not copy a configuration for a different plugin release.

The current CRD inspection is evidence only of the native API fields available in CNPG 1.31.0. It does not mean that backup storage or the plugin has been configured.

## 5. Network and security requirements

Before connecting CNPG to a local object store:

- The object-store service must listen on a Mac interface reachable from the VMware NAT subnet, not only on loopback.
- Confirm the exact Mac-side NAT address and TCP port from the guest network.
- Restrict inbound access to the VMware lab subnet or the specific lab VMs. Do not expose the S3 API or administration interface to the public internet.
- Use a dedicated bucket such as `postgres-backups` and a dedicated access identity for the PostgreSQL backup workload.
- Grant only the bucket/object operations required by the selected Barman plugin. Avoid using the object-store root/admin credentials in Kubernetes.
- Store access and secret keys in a Kubernetes Secret. Never put credentials in Git, command output, screenshots, or this document.
- Use TLS where practical. If a private lab uses HTTP temporarily, explicitly record that as a lab-only limitation and never reuse that configuration for production.
- Protect the Mac with disk encryption and access controls. Keep the MinIO/object-store data directory outside ephemeral container storage.
- Ensure the Mac does not sleep or disconnect from the network during scheduled backups and WAL archiving.
- Monitor disk capacity. Object storage on the Mac consumes the same physical disk capacity as VMware VM disks and macOS.
- Keep a second copy on a separate physical device or cloud destination if the data must survive Mac loss.

## 6. Backup and recovery workflow

The implementation will be performed in small verified stages:

1. Select the object-store implementation and pin its supported version/distribution.
2. Create a persistent data directory on the Mac and start the local object-store service.
3. Create the dedicated bucket and least-privilege access credentials.
4. Verify S3 API connectivity from the K3s network and, preferably, from a test Pod.
5. Install a CNPG-compatible Barman Cloud Plugin release.
6. Create the plugin's object-store resource and Kubernetes Secret without exposing credentials.
7. Configure the PostgreSQL Cluster to use the plugin and enable WAL archiving according to the plugin's version-specific documentation.
8. Verify WAL objects arrive in the bucket.
9. Trigger an on-demand base backup and verify the CNPG Backup resource reports success and the expected objects exist.
10. Configure a scheduled backup only after the on-demand backup and archive path are verified.
11. Restore into a separate disposable PostgreSQL cluster; do not overwrite the existing `postgres-ha` cluster.
12. Verify restored data, perform a PITR test, and record actual recovery time and any data-loss window.

### Completion checklist

- [ ] Object-store product/distribution and exact version selected.
- [ ] Mac persistent data directory selected and disk capacity checked.
- [ ] Mac-side VMware NAT address identified.
- [ ] S3 API reachable from a test Pod.
- [ ] Dedicated bucket created.
- [ ] Least-privilege access identity created.
- [ ] Credentials stored in a Kubernetes Secret.
- [ ] Compatible Barman Cloud Plugin installed.
- [ ] CNPG object-store configuration applied.
- [ ] WAL archiving verified by observing uploaded WAL objects.
- [ ] On-demand base backup completed successfully.
- [ ] Scheduled backup configured and observed.
- [ ] Restore into a separate disposable cluster completed.
- [ ] PITR test completed.
- [ ] RPO/RTO observations and limitations documented.
- [ ] Second copy outside the Mac failure domain evaluated.

No item should be marked complete until its command output or other verification evidence is recorded.

## 7. Lab versus production

| Concern | This lab with local object storage on the Mac | Production guidance |
|---|---|---|
| Backup destination | S3-compatible service hosted on the same Mac | Managed S3 or independently operated object storage |
| Failure domain | Same physical Mac as K3s and PostgreSQL VMs | Separate account/project and independent infrastructure/site |
| Durability | Depends on the Mac disk and local backup/replication strategy | Provider durability, versioning, retention, immutability, and tested recovery |
| Credentials | Kubernetes Secret with a dedicated local object-store identity | Workload identity or managed secret integration and least privilege |
| Network | Private VMware NAT network | Private endpoints/network controls and TLS |
| DR | Useful for restore practice, but lost with the Mac | Copy backups/WAL to an independent failure domain and test a separate recovery environment |

**Important:** local object storage improves separation from Kubernetes PVCs and VM-local storage, but it does not make the current single-Mac lab a disaster-recovery solution. A Mac failure can destroy both the running cluster and its local backup destination.

## 8. Current verified baseline

As of the backup inventory performed on 21 December 2026:

- CNPG operator: `1.31.0`.
- PostgreSQL Cluster: `postgres-ha`, healthy, 3/3 instances Ready.
- Current primary at inspection: `postgres-ha-2`.
- PVCs: three 5 GiB RWO claims using `local-path`.
- PV reclaim policy: `Delete`.
- Existing CNPG Backup resources: none.
- ScheduledBackup resources: none.
- `Cluster/postgres-ha.spec.backup`: empty.
- Backup and ScheduledBackup CRDs: present.
- WAL archiving had previously been observed enabled, but no independent base backup or successful restore has been demonstrated.
- No local S3-compatible server or AWS S3 bucket has yet been configured.

These are lab observations, not production capabilities.

## 9. Official references

- [CloudNativePG 1.31 backup documentation](https://cloudnative-pg.io/docs/1.31/backup/)
- [CloudNativePG current backup documentation and native Barman deprecation notice](https://cloudnative-pg.io/documentation/current/backup/)
- [Barman Cloud CNPG-I Plugin documentation](https://cloudnative-pg.io/plugin-barman-cloud/docs/intro/)
- [Barman Cloud Plugin object-store providers](https://cloudnative-pg.io/plugin-barman-cloud/docs/object_stores/)
- [MinIO Community Edition repository status](https://github.com/minio/minio)
- [MinIO current project and distribution information](https://charts.min.io/)
