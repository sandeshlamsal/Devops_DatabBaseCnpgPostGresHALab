# PostgreSQL Backups: S3 Object Storage with Garage on the Mac

**Status (updated 23 December 2026):** Garage and Barman Cloud integrated; manual physical backup completed and independently verified; separate restore completed with application data match; daily ScheduledBackup configured but first execution pending; PITR not tested.  
**Last updated:** 23 December 2026  
**Current lab:** VMware Fusion on one Intel MacBook Pro, K3s `v1.37.4+k3s1`, CloudNativePG operator `1.31.0`, PostgreSQL cluster `postgres-ha` (3 instances)

> This document separates verified lab implementation from remaining work and production guidance. The detailed execution procedure is in the [step-by-step backup and restore runbook](postgres-garage-barman-cloud-backup-restore-runbook.md); the chronological evidence is in [the Garage + Barman Cloud implementation log](postgres-garage-barman-cloud-implementation-log.md). The 23 December 2026 completion update at the end supersedes earlier pending statements in this design record.

## 1. Why PostgreSQL needs object storage

The PostgreSQL cluster has three instances. The Barman Cloud plugin is now configured for WAL archiving, and one WAL object has been independently verified in Garage. The first manual plugin-based `Backup` resource has been created and initially reported `started`; completion and base-backup object verification are still pending. No `ScheduledBackup`, restore, or PITR test has yet been completed. The three 5 GiB `local-path` PVCs are node-local database working storage, not an independent backup destination.

Streaming replication protects availability against some instance failures. It is not a backup: accidental deletion, logical corruption, or unwanted changes can be replicated to standbys. A recoverable design needs a base backup, continuous WAL archiving, object storage, protected credentials, and a demonstrated restore.

## 2. Object-store selection and RustFS-to-Garage change

### 2.1 RustFS attempt — removed

RustFS 1.1.0 was built from source on the Intel Mac and launched against a local data directory. It never reached a healthy state. Its readiness output reported `ready:false`, degraded storage/IAM, unavailable pool metadata, and no read or write quorum. Logs repeatedly reported `formats_total: 2`, `formats_present: 0`, `required_votes: 2`, disk-not-found/unformatted-disk errors, and erasure read-quorum failures.

The RustFS process was stopped. On 22 December 2026, the complete `~/rustfs` directory (approximately 10 GiB, including source/build output, data, logs, and local credentials) was removed. A follow-up check confirmed no RustFS process and no listeners on TCP ports 9000/9001.

**Outcome:** RustFS is not part of the current lab deployment. Do not describe its backup integration as implemented.

### 2.2 Selected implementation — Garage v2.6.0 in Docker

Garage was selected to avoid another lengthy source build and to provide an S3-compatible endpoint using the already-running Docker Desktop engine.

| Setting | Verified lab value |
|---|---|
| Docker Engine | 29.8.2 |
| Image | `dxflrs/garage:v2.6.0` |
| Container | `garage-s3` |
| Container mode | Detached; restart policy `unless-stopped` |
| Mac VMware-facing address | `172.16.204.1` |
| S3 API endpoint | `http://172.16.204.1:3900` |
| S3 region | `garage` |
| Bucket | `cnpg-backups` |
| Admin API bind | `127.0.0.1:3903` on the Mac only |
| RPC port | `3901` inside the container |
| Persistent metadata | `~/garage-s3/meta` |
| Persistent object data | `~/garage-s3/data` |
| Configuration | `~/garage-s3/garage.toml` |
| Private environment file | `~/garage-s3/.env` |

The container mounts the configuration read-only and persists Garage metadata and object data through the two host bind mounts. The configuration uses SQLite metadata and `replication_factor = 1`. Garage initialized a single-node layout with one healthy node and created the default access key and bucket `cnpg-backups`.

The environment file and Garage configuration are private local files. **Do not commit them, print their contents, paste credentials into chat, or use the default access key as the final CNPG workload identity.** A separate least-privilege key should be created for the backup workload and stored in a Kubernetes Secret.

### 2.3 Why Garage instead of MinIO

MinIO Community Edition's repository/lifecycle status made it a poor default for a new lab build. Garage provided a pinned Docker image and an uncomplicated single-node S3-compatible learning endpoint. This is a lab implementation decision, not a claim that Garage is equivalent to managed S3 in durability, support, or failure isolation. Re-check the selected Garage release's documentation and compatibility before upgrades.

## 3. Network topology and verified connectivity

The Mac's VMware-facing address `172.16.204.1` is the address published for the Garage S3 API. The three K3s workers are:

- `k3s-worker1`: `172.16.204.134`
- `k3s-worker2`: `172.16.204.135`
- `k3s-worker3`: `172.16.204.136`

The endpoint must be reachable from PostgreSQL Pods; `localhost` inside a Pod would refer to that Pod, not the Mac.

**Verified 22 December 2026:**

1. Garage started and logged that the S3 API was listening on `[::]:3900` and the Admin API on `[::]:3903`.
2. The Mac showed Docker's published listener on `172.16.204.1:3900`; the admin listener was bound to `127.0.0.1:3903`.
3. From each of the three workers, an unauthenticated HTTP request to `http://172.16.204.1:3900` returned HTTP 403. This is an expected unauthenticated response and confirms network reachability plus an HTTP response. It does **not** prove that credentials work from the workers or from a PostgreSQL Pod.
4. On the Mac, AWS CLI 1.36.27 listed `cnpg-backups`, uploaded `garage-connectivity-test.txt`, downloaded it, passed a byte-for-byte `cmp`, and deleted the test object. The test completed successfully.

### 3.1 Lab topology

```text
Intel MacBook Pro
|
+-- Docker Desktop / Garage v2.6.0
|   +-- S3 API: 172.16.204.1:3900
|   +-- Admin API: 127.0.0.1:3903 (Mac loopback only)
|   +-- Persistent metadata: ~/garage-s3/meta
|   +-- Persistent objects:  ~/garage-s3/data
|   +-- Bucket: cnpg-backups
|
+-- VMware Fusion network: 172.16.204.0/24
    +-- K3s server:  172.16.204.133
    +-- worker1:    172.16.204.134
    +-- worker2:    172.16.204.135
    +-- worker3:    172.16.204.136
        +-- CNPG postgres-ha (3 PostgreSQL instances)
            +-- Planned Barman Cloud CNPG-I Plugin
                +-- Garage S3 endpoint
```

## 4. CloudNativePG and Barman Cloud integration

The installed CloudNativePG operator is 1.31.0. The lab uses the Barman Cloud CNPG-I Plugin v0.16.0 rather than the legacy built-in `barmanObjectStore` backup method.

**Verified on 23 December 2026:**

- Barman Cloud plugin deployment `barman-cloud` in `cnpg-system`: ready 1/1.
- Plugin Service: `barman-cloud`, ClusterIP `10.43.49.68:9090`.
- cert-manager 1.22.0 is installed; plugin Issuer and client/server certificates were observed Ready.
- Plugin CRD `objectstores.barmancloud.cnpg.io` is present.
- Plugin sidecar `plugin-barman-cloud` is running in all three PostgreSQL pods.
- Plugin name: `barman-cloud.cloudnative-pg.io`.
- Kubernetes Secret `garage-s3-credentials` exists in namespace `postgres-db`; its values are intentionally not documented.
- ObjectStore `garage-store` exists in `postgres-db`, targeting `s3://cnpg-backups/postgres-ha` at `http://172.16.204.1:3900`, using path-style addressing and gzip compression for WAL and data.
- The CNPG cluster plugin configuration enables this plugin as the WAL archiver and references `garage-store`.

### 4.1 WAL archive verification

The primary's `pg_stat_archiver` reported `archived_count=10`, latest WAL `000000020000000000000010`, and `failed_count=6`. The six failures predated the successful archive event; a subsequent inspection still showed the counter at 6.

The Barman sidecar logged `barman-cloud-wal-archive` against the Garage endpoint and logged a successful archive of WAL `000000020000000000000010`.

An independent recursive AWS CLI listing, using the same workload credentials from the Kubernetes Secret (without displaying the secret values), showed this object in Garage:

```text
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000010.gz
```

Object size observed: 16,493 bytes. This confirms one WAL object exists in Garage. Continue checking `failed_count` and object arrival over time; one successful object does not prove long-term continuity.

The first Mac AWS CLI listing attempt failed because its shared credentials file supplied an access-key ID not registered in Garage. Exporting the workload credentials temporarily from the Kubernetes Secret allowed the listing to succeed. This was a client credential mismatch, not evidence of Barman upload failure.

### 4.2 First manual base backup

The installed `backups.postgresql.cnpg.io/v1` CRD was inspected. Its schema confirms `spec.method: plugin` and requires `spec.pluginConfiguration.name`.

The first manual Backup resource, `postgres-ha-first-manual`, was created in namespace `postgres-db` with method `plugin` and plugin name `barman-cloud.cloudnative-pg.io`. Kubernetes accepted it. Its initial phase was `started`, with instance `postgres-ha-1` selected and a `Backup started` event.

**Completion is not yet verified.** Do not describe this as a successful base backup until the Backup phase is `completed` and the corresponding base-backup objects have been independently listed in Garage.

For the step-by-step timeline, exact commands, observations, and next actions, see [Garage + Barman Cloud implementation log](postgres-garage-barman-cloud-implementation-log.md).

## 5. How cert-manager works in this architecture

cert-manager is a Kubernetes certificate lifecycle manager. It automates certificate requests, issuance, storage, and renewal. It is not an S3 credential manager, a PostgreSQL backup tool, or a general-purpose encryption switch.

### 5.1 Main building blocks

| Resource/component | What it does |
|---|---|
| `Issuer` | A namespaced definition of the certificate authority/issuer used to sign requests. |
| `ClusterIssuer` | A cluster-scoped issuer that can be referenced from multiple namespaces. |
| `Certificate` | Desired certificate state: issuer reference, subject/SANs, validity, and the Kubernetes Secret where the certificate/key are stored. |
| Controller | Watches resources, creates CertificateRequests, obtains signed certificates from the issuer, writes TLS Secrets, and renews certificates before expiry. |
| Webhook | Validates and defaults cert-manager API resources; the API server uses TLS when calling it. |
| CA injector (`cainjector`) | Injects CA bundles into annotated webhook/API-service configurations so clients can verify webhook serving certificates. |

### 5.2 Certificate lifecycle

1. An administrator installs cert-manager and its CRDs/controllers.
2. An `Issuer` or `ClusterIssuer` is configured. It represents the authority that will sign certificates.
3. A `Certificate` resource declares what certificate is needed and references that issuer.
4. cert-manager creates a private key and CertificateRequest, obtains a signed certificate, and stores the certificate/key in the target Kubernetes TLS Secret.
5. The consuming service mounts or references that Secret. cert-manager watches its validity and renews/reissues it before expiry.

The application must support reloading or restarting when certificate material changes; certificate renewal alone does not guarantee every process reloads the new files automatically.

### 5.3 Why Barman Cloud needs it

The Barman Cloud CNPG-I plugin runs separately from the CloudNativePG operator. CloudNativePG plugin communication uses mutual TLS (mTLS): the operator authenticates the plugin and the plugin authenticates the operator. The two sides use TLS certificates held in Kubernetes Secrets, referenced by the plugin Service configuration.

The Barman Cloud plugin installation creates the required Certificate and Issuer resources. cert-manager is the recommended way to issue and maintain those certificates. The plugin documentation also allows users to provide their own certificate bundles, but then the operator must manage issuance, CA trust, expiry, renewal, and rotation.

Conceptual flow:

```text
Barman Cloud installation
       |
       +--> Issuer + Certificate resources
                    |
                    v
             cert-manager
                    |
                    v
          TLS Secrets (client/server)
                    |
                    v
CloudNativePG operator <==== mTLS ====> Barman Cloud plugin
                                             |
                                             v
                                       Garage S3 API
```

The plugin's mTLS channel protects operator-to-plugin communication. It is separate from the plugin's S3 connection to Garage. Our current Garage endpoint is HTTP on the private VMware lab network; cert-manager does not automatically turn that endpoint into HTTPS. Likewise, cert-manager does not create or rotate the Garage access key and does not configure PostgreSQL WAL archiving.

### 5.4 What we will verify after installation

- cert-manager, cainjector, and webhook deployments are available.
- cert-manager CRDs are registered and the API is ready.
- After Barman plugin installation, its Issuer and Certificate resources reach Ready.
- The expected TLS Secrets exist in `cnpg-system` without exposing their data.
- The Barman plugin Deployment becomes available and its Service has the expected CNPG plugin annotations.
- CloudNativePG can establish the plugin connection; successful backup/WAL operations must then be tested separately.

For this lab, a plugin-created self-signed issuer is an internal trust mechanism, not a publicly trusted CA. Production should use an approved PKI/issuer and documented trust, access, renewal, and rotation procedures.

**References:** [cert-manager Certificate resources](https://cert-manager.io/docs/usage/certificate/), [Issuer and ClusterIssuer](https://cert-manager.io/docs/concepts/issuer/), [cert-manager webhook](https://cert-manager.io/docs/concepts/webhook/), [CA injector](https://cert-manager.io/docs/concepts/ca-injector/), [Barman Cloud plugin requirements](https://cloudnative-pg.io/plugin-barman-cloud/docs/intro/), and [CloudNativePG plugin mTLS](https://cloudnative-pg.io/documentation/current/cnpg_i/).

## 6. Remaining implementation plan

The detailed execution history and exact commands are in [the implementation log](postgres-garage-barman-cloud-implementation-log.md). Continue one verified stage at a time:

1. Finish and verify the first manual plugin-based base backup.
2. Independently list and record its base-backup objects in Garage.
3. Configure a ScheduledBackup only after the manual base backup and WAL archive are verified.
4. Restore into a separate disposable PostgreSQL Cluster; do not overwrite `postgres-ha`.
5. Perform PITR to a known marker time and record recovery point and elapsed recovery time.
6. Evaluate an independent off-Mac copy and failure domain.

### Completion checklist

- [x] Garage v2.6.0 deployed with persistent host data paths.
- [x] Garage single-node layout and `cnpg-backups` bucket created.
- [x] Mac AWS CLI upload/download/content comparison/delete smoke test passed.
- [x] Authenticated Kubernetes Pod S3 upload/read/compare/delete test passed.
- [x] cert-manager 1.22.0 installed; plugin certificates observed Ready.
- [x] Barman Cloud CNPG-I Plugin 0.16.0 installed and healthy.
- [x] Dedicated Kubernetes Secret reference created for plugin credentials.
- [x] ObjectStore `garage-store` created.
- [x] CNPG cluster configured to use plugin for WAL archiving.
- [x] Successful WAL archive logged by Barman.
- [x] WAL object independently listed in Garage.
- [x] Manual plugin-based Backup resource created; initial phase `started`.
- [ ] Manual base backup reaches `completed`.
- [ ] Base-backup objects independently verified in Garage.
- [ ] Scheduled backup configured and observed.
- [ ] Restore into a separate disposable cluster completed.
- [ ] PITR test completed.
- [ ] RPO/RTO observations recorded.
- [ ] Independent off-Mac backup copy evaluated.

No unchecked item should be marked complete without command output or other verification evidence.

## 7. Security and operational notes

- Keep `~/garage-s3/.env` and `garage.toml` private; do not commit credentials or print them in terminal transcripts.
- Use a dedicated bucket-scoped key for CNPG. Keep administrative credentials separate.
- The S3 endpoint currently uses HTTP on a private VMware lab network. Treat this as lab-only; use TLS and appropriate network controls in production.
- The Garage admin API is bound to Mac loopback and should not be published to the VMware subnet or public internet.
- Monitor Mac disk capacity; object data consumes the same physical disk as macOS and VMware VM disks.
- Keep the Mac awake and the Docker service running while WAL archiving or scheduled backups are expected.
- Protect the Mac and its storage. A Docker volume/bind mount is persistent across container recreation, but it is not a second copy or a backup of itself.
- Do not expose the Garage endpoint or admin interface to the public internet.

## 8. Lab versus production

| Concern | Current lab | Production guidance |
|---|---|---|
| Object store | Single Garage v2.6.0 node in Docker on the Mac | Managed S3 or independently operated object storage |
| Replication | Garage replication factor 1 | Provider durability or a designed multi-node/multi-site policy |
| Failure domain | Same physical Mac as K3s and PostgreSQL VMs | Separate account/project and independent infrastructure/site |
| Network | Private VMware NAT; HTTP for lab testing | Private endpoints/network controls and TLS |
| Credentials | Local Garage env file; Kubernetes Secret not yet created | Workload identity/managed secret integration and least privilege |
| Recovery | Not tested yet | Restore drills, PITR, retention/immutability, monitoring, and documented RPO/RTO |

**Important:** local object storage separates backup objects from the PostgreSQL PVCs, but does not make this single-Mac environment disaster-recovery ready. A Mac or host-disk failure can affect the Kubernetes lab and its Garage backup destination together.

## 9. Official references

- [CloudNativePG 1.31 backup documentation](https://cloudnative-pg.io/docs/1.31/backup/)
- [CloudNativePG current backup documentation and native Barman deprecation notice](https://cloudnative-pg.io/documentation/current/backup/)
- [Barman Cloud CNPG-I Plugin documentation](https://cloudnative-pg.io/plugin-barman-cloud/docs/intro/)
- [Barman Cloud Plugin object-store providers](https://cloudnative-pg.io/plugin-barman-cloud/docs/object_stores/)
- [Garage documentation](https://garagehq.deuxfleurs.fr/documentation/)
- [Garage quick start](https://garagehq.deuxfleurs.fr/documentation/quick-start/)
- [Garage Docker image](https://hub.docker.com/r/dxflrs/garage)
- [Docker documentation](https://docs.docker.com/)


## 10. Implementation status update — 23 December 2026 UTC

This dated update supersedes earlier statements in this design document that the manual backup, scheduled backup, or restore were still pending.

### Completed manual backup

The Backup resource postgres-db/postgres-ha-first-manual reached phase completed. Its backup ID is 20261223T044243; backup name backup-20261223044242; timeline 2; PostgreSQL major version 19; online backup true; begin LSN 0/11004778; end LSN 0/120000E0; begin WAL 000000020000000000000011; end WAL 000000020000000000000012. The operation ran from 2026-12-23T04:42:43Z to 2026-12-23T04:42:49Z. Plugin logs reported backup completion.

### Independently verified Garage objects

Using the workload credentials from the Kubernetes Secret, the recursive S3 listing showed backup.info and data.tar.gz under base/20261223T044243, plus WAL objects 000000020000000000000010.gz, 000000020000000000000011.gz, and 000000020000000000000012.gz under the timeline-2 WAL prefix (full object keys and exact commands are in the runbook). Five objects were listed, approximately 4.0 MiB total.

### ScheduledBackup configuration

Resource postgres-db/postgres-ha-daily is configured for 0 0 2 * * * (daily at 02:00:00 UTC), method plugin, plugin barman-cloud.cloudnative-pg.io, target prefer-standby, and backupOwnerReference self. Its lastCheckTime was present, but the first scheduled Backup had not yet completed at final evidence capture. First execution was due by 2026-12-24T02:00:00Z.

### Isolated restore and data validation

A separate Cluster postgres-db/postgres-restore-test was restored using backup ID 20261223T044243. It reached healthy state with one Ready PostgreSQL 19.0 instance. Both source postgres-ha-2 and restored postgres-restore-test-1 reported pg_is_in_recovery()=false. Both listed databases app, postgres, template1 and the application tables public.ha_lab_test and public.ha_failover_test. Their exact rows and timestamps matched:
- ha_lab_test: CNPG replication test, created_at 2026-12-21 20:48:52.186907+00.
- ha_failover_test: worker1-down-test, created_at 2026-12-22 01:30:12.582563+00.

The restore Cluster must retain the Barman plugin in spec.plugins with enabled=true and isWALArchiver=false. Omitting the plugin declaration initially caused PodSpec drift because the plugins volume was removed; adding the plugin declaration corrected the reconciliation and the Pod became healthy.

### Updated status

- [x] ObjectStore and source plugin WAL archiving configured.
- [x] WAL upload independently verified (at least one WAL object; continuous long-term health still needs monitoring).
- [x] Manual physical Backup completed.
- [x] Base-backup metadata and data archive independently verified in Garage.
- [x] ScheduledBackup resource configured.
- [x] Separate restore Cluster healthy and application data compared successfully.
- [ ] First scheduled Backup execution reaches completed.
- [ ] PITR tested to a selected timestamp.
- [ ] RPO/RTO measured.
- [ ] Independent off-Mac copy/failure domain tested.

### Lab limitations remain

Garage is a single-node service with replication factor 1 on the same Mac as the K3s and PostgreSQL VMs; the endpoint uses HTTP on the private VMware network. This is not independent disaster recovery. The source cluster uses asynchronous streaming replication. Sustained WAL continuity, scheduled execution, PITR, RPO/RTO, and off-Mac recovery remain pending. See the runbook for the complete step-by-step commands, manifests, verification, troubleshooting, and production guidance.
