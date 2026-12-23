# PostgreSQL Backups: S3 Object Storage with Garage on the Mac

**Status:** Garage deployed and S3 API smoke-tested; CNPG/Barman integration and restore not yet implemented  
**Last updated:** 22 December 2026  
**Current lab:** VMware Fusion on one Intel MacBook Pro, K3s `v1.37.4+k3s1`, CloudNativePG operator `1.31.0`, PostgreSQL cluster `postgres-ha` (3 instances)

> This document separates verified lab implementation from remaining work and production guidance. A working S3 endpoint does not mean PostgreSQL backups or disaster recovery are complete.

## 1. Why PostgreSQL needs object storage

The PostgreSQL cluster has three instances, but the backup inventory found no CNPG `Backup` or `ScheduledBackup` resources and no backup configuration in `Cluster/postgres-ha`. The three 5 GiB `local-path` PVCs are node-local database working storage, not an independent backup destination.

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

The installed operator image is `ghcr.io/cloudnative-pg/cloudnative-pg:1.31.0`. CNPG 1.31 is the last minor release with the built-in native `barmanObjectStore` integration; that native integration is removed starting in 1.32. The forward-looking design is to use the Barman Cloud CNPG-I Plugin release explicitly documented as compatible with the installed operator. Do not upgrade CNPG or switch backup APIs as part of the initial object-store setup.

**Current verified baseline from 22 December 2026:**

- CNPG operator deployment: `cnpg-controller-manager`, 1/1 available, image 1.31.0.
- Cluster: `postgres-ha` in namespace `postgres-db`.
- PostgreSQL instances: 3/3 healthy; primary at inspection: `postgres-ha-2`.
- PVCs: three 5 GiB `local-path` claims.
- `Backup` resources: none.
- `ScheduledBackup` resources: none.
- `postgres-ha.spec.backup`: empty.
- Backup and ScheduledBackup CRDs: present.
- Cert-manager namespace, deployments, and CRDs: absent during prerequisite inspection.
- No Barman Cloud plugin has been installed or registered yet.

The cluster status previously reported `ContinuousArchiving=True` with a message that continuous archiving was working. This condition is not evidence that WAL objects have been uploaded to Garage. Actual object listing and restore evidence are required.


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

Perform one verified stage at a time. Do not modify PostgreSQL PVCs, replace the existing cluster, or claim backup completion based only on configuration.

1. Install and verify cert-manager if required by the selected plugin release.
2. Install a Barman Cloud CNPG-I Plugin release documented as compatible with CNPG 1.31.0; verify its deployment/pods and plugin registration.
3. Create a dedicated Garage access key with only the bucket/object permissions required by the plugin. Do not use the default Garage key for the workload.
4. Create a Kubernetes Secret in the appropriate namespace without exposing its values.
5. Create the plugin's object-store configuration using the exact schema for the selected plugin version. Configure endpoint `http://172.16.204.1:3900`, bucket `cnpg-backups`, and region `garage` as appropriate to that schema.
6. Test authenticated S3 access from a Kubernetes Pod before changing the PostgreSQL cluster.
7. Configure `postgres-ha` for the plugin and WAL archiving using version-specific official documentation.
8. Generate WAL activity and verify actual WAL objects appear in Garage; check archive continuity and errors.
9. Trigger a manual base backup. Verify the CNPG Backup resource reports success and expected backup objects exist.
10. Configure a ScheduledBackup only after manual backup and WAL upload are verified.
11. Restore into a separate disposable PostgreSQL Cluster; do not overwrite `postgres-ha`.
12. Perform PITR between known marker transactions and record recovery time, recovery point, and observed RPO/RTO.

### Completion checklist

- [x] RustFS attempt stopped and removed; old ports 9000/9001 confirmed free.
- [x] Garage v2.6.0 Docker container deployed.
- [x] Garage metadata and object data persisted on host bind mounts.
- [x] Garage single-node layout and `cnpg-backups` bucket created.
- [x] Mac AWS CLI bucket listing and upload/download/content comparison/delete test passed.
- [x] S3 endpoint returned HTTP 403 from all three workers when queried without credentials.
- [ ] Dedicated least-privilege CNPG key created.
- [ ] Authenticated S3 access tested from a Kubernetes Pod.
- [ ] Cert-manager installed and healthy (if required by selected plugin).
- [ ] Compatible Barman Cloud Plugin installed and healthy.
- [ ] Kubernetes Secret and plugin object-store configuration created.
- [ ] CNPG cluster configured for plugin-based backup and WAL archiving.
- [ ] Actual WAL objects observed in Garage.
- [ ] Manual base backup completed and verified.
- [ ] Scheduled backup configured and observed.
- [ ] Restore into a separate disposable cluster completed.
- [ ] PITR test completed.
- [ ] RPO/RTO observations recorded.
- [ ] Independent off-Mac backup copy evaluated.

No unchecked item should be marked complete without command output or other verification evidence.

## 8. Security and operational notes

- Keep `~/garage-s3/.env` and `garage.toml` private; do not commit credentials or print them in terminal transcripts.
- Use a dedicated bucket-scoped key for CNPG. Keep administrative credentials separate.
- The S3 endpoint currently uses HTTP on a private VMware lab network. Treat this as lab-only; use TLS and appropriate network controls in production.
- The Garage admin API is bound to Mac loopback and should not be published to the VMware subnet or public internet.
- Monitor Mac disk capacity; object data consumes the same physical disk as macOS and VMware VM disks.
- Keep the Mac awake and the Docker service running while WAL archiving or scheduled backups are expected.
- Protect the Mac and its storage. A Docker volume/bind mount is persistent across container recreation, but it is not a second copy or a backup of itself.
- Do not expose the Garage endpoint or admin interface to the public internet.

## 9. Lab versus production

| Concern | Current lab | Production guidance |
|---|---|---|
| Object store | Single Garage v2.6.0 node in Docker on the Mac | Managed S3 or independently operated object storage |
| Replication | Garage replication factor 1 | Provider durability or a designed multi-node/multi-site policy |
| Failure domain | Same physical Mac as K3s and PostgreSQL VMs | Separate account/project and independent infrastructure/site |
| Network | Private VMware NAT; HTTP for lab testing | Private endpoints/network controls and TLS |
| Credentials | Local Garage env file; Kubernetes Secret not yet created | Workload identity/managed secret integration and least privilege |
| Recovery | Not tested yet | Restore drills, PITR, retention/immutability, monitoring, and documented RPO/RTO |

**Important:** local object storage separates backup objects from the PostgreSQL PVCs, but does not make this single-Mac environment disaster-recovery ready. A Mac or host-disk failure can affect the Kubernetes lab and its Garage backup destination together.

## 10. Official references

- [CloudNativePG 1.31 backup documentation](https://cloudnative-pg.io/docs/1.31/backup/)
- [CloudNativePG current backup documentation and native Barman deprecation notice](https://cloudnative-pg.io/documentation/current/backup/)
- [Barman Cloud CNPG-I Plugin documentation](https://cloudnative-pg.io/plugin-barman-cloud/docs/intro/)
- [Barman Cloud Plugin object-store providers](https://cloudnative-pg.io/plugin-barman-cloud/docs/object_stores/)
- [Garage documentation](https://garagehq.deuxfleurs.fr/documentation/)
- [Garage quick start](https://garagehq.deuxfleurs.fr/documentation/quick-start/)
- [Garage Docker image](https://hub.docker.com/r/dxflrs/garage)
- [Docker documentation](https://docs.docker.com/)
