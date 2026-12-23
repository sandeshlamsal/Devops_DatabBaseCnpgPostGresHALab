# Garage + Barman Cloud: PostgreSQL Backup Implementation Log

**Status (updated 23 December 2026):** Manual physical backup completed and independently verified in Garage; isolated restore completed and application data matched. Daily ScheduledBackup configured, first execution pending; PITR not tested.  
**Last updated:** 23 December 2026  
**Scope:** Current lab implementation and evidence only. Production recommendations are separated below.

> This is the chronological execution record. Earlier entries preserve what was known at the time and are superseded where noted by the 23 December 2026 completion update at the end. A started backup is not a completed backup, and an uploaded WAL file alone is not a recoverable PostgreSQL backup.

## 1. Current lab topology

- Mac: Intel/x86_64, VMware Fusion, Docker Desktop.
- Garage: `dxflrs/garage:v2.6.0`, container `garage-s3`.
- Garage S3 endpoint: `http://172.16.204.1:3900`.
- Bucket: `cnpg-backups`; region configured for the workload: `garage`.
- K3s server: `172.16.204.133`; workers: `.134`, `.135`, `.136`.
- CNPG operator: `1.31.0`.
- Barman Cloud CNPG-I plugin: `0.16.0`.
- PostgreSQL cluster: `postgres-ha`, namespace `postgres-db`, 3 instances.
- Current primary at the latest check: `postgres-ha-2`.
- Dedicated Kubernetes Secret: `garage-s3-credentials` in `postgres-db`.
- ObjectStore: `garage-store` in `postgres-db`.

Garage is a single node on the same physical Mac as the VMs. This is a learning destination, not independent disaster recovery or storage HA.

## 2. Execution timeline and evidence

### Step 1 — Deploy and smoke-test Garage

**Implemented and verified before this log.**

Garage v2.6.0 runs in Docker with persistent host directories for metadata and object data. The S3 endpoint is published on the VMware-facing Mac address. The bucket `cnpg-backups` exists.

The Mac AWS CLI smoke test previously passed upload, download, byte comparison, and delete. A Kubernetes Pod test also passed authenticated upload, read-back, content comparison, and delete using Garage credentials.

### Step 2 — Install and register Barman Cloud CNPG-I plugin

**Implemented and verified.**

- Plugin version: `0.16.0`.
- Plugin deployment: `barman-cloud` in `cnpg-system`, observed ready 1/1.
- Plugin service: `barman-cloud`, ClusterIP `10.43.49.68:9090`.
- cert-manager: `1.22.0`; plugin Issuer and client/server certificates observed Ready.
- Plugin CRD: `objectstores.barmancloud.cnpg.io`.
- Plugin sidecar: `plugin-barman-cloud` observed running in each PostgreSQL pod.
- CNPG plugin name: `barman-cloud.cloudnative-pg.io`.

### Step 3 — Create Garage ObjectStore and credentials reference

**Implemented and verified.**

ObjectStore resource: `postgres-db/garage-store`.

Important configuration values (secret data intentionally omitted):

| Field | Value |
|---|---|
| Destination | `s3://cnpg-backups/postgres-ha` |
| Endpoint | `http://172.16.204.1:3900` |
| Addressing style | `path` |
| WAL compression | `gzip` |
| Data compression | `gzip` |
| Credential Secret | `garage-s3-credentials` |
| Secret keys | `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY`, `REGION` |

The Secret's values must never be printed or committed. The plugin configuration on the CNPG cluster enables `barman-cloud.cloudnative-pg.io`, marks it as the WAL archiver, and references the Barman object name `garage-store`.

### Step 4 — Verify WAL archiving from PostgreSQL

**Implemented and verified on 23 December 2026.**

Primary-side PostgreSQL query:

```sql
SELECT archived_count,
       last_archived_wal,
       last_archived_time,
       failed_count,
       last_failed_wal,
       last_failed_time
FROM pg_stat_archiver;
```

Observed result:

| Metric | Observed value |
|---|---|
| `archived_count` | 10 |
| `last_archived_wal` | `000000020000000000000010` |
| `last_archived_time` | `2026-12-23 04:36:42.424499+00` |
| `failed_count` | 6 |
| `last_failed_time` | `2026-12-23 04:36:20.574346+00` |

The Barman sidecar logged execution of `barman-cloud-wal-archive` against the Garage endpoint and then logged:

```text
Archived WAL file
walName=.../000000020000000000000010
```

The six failures were recorded before the successful archive event; a later check still showed `failed_count=6`. Continue monitoring this counter; do not assume future archiving remains healthy without checking it.

### Step 5 — Independently verify the WAL object in Garage

**Implemented and verified on 23 December 2026.**

The first Mac AWS CLI listing attempt failed with `AccessDenied: No such key` because the Mac's shared AWS credentials file supplied an access-key ID that Garage did not recognize. This was a client credential mismatch, not proof that the plugin upload failed.

The Garage key list showed separate Garage keys for the default access key and `cnpg-barman-cloud`. To list objects with the same identity used by the plugin, the Mac shell temporarily exported the values from the Kubernetes Secret into environment variables. Secret values were not printed.

The recursive listing then returned:

```text
2026-12-22 22:36:42  16493
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000010.gz
```

This independently confirms that the compressed WAL object exists in the Garage bucket. The shell exports are temporary to that terminal session; do not paste, log, or commit credential values.

### Step 6 — Recheck cluster health and archiver statistics

**Implemented and verified on 23 December 2026, before the manual base backup.**

Observed CNPG status:

```text
postgres-ha   3 instances   3 ready   Cluster in healthy state   primary postgres-ha-2
```

All three PostgreSQL pods were `2/2 Running`, with zero restarts at inspection. The primary archiver statistics remained `archived_count=10` and `failed_count=6`.

### Step 7 — Inspect Backup API and plugin configuration schema

**Implemented and verified.**

The installed `backups.postgresql.cnpg.io` CRD serves `v1`. `kubectl explain backup.spec` confirmed that `method` supports `plugin`, and `pluginConfiguration.name` is required.

No Backup resources existed before the first manual backup was created.

### Step 8 — Create first manual plugin-based base backup

**Started; completion not yet verified.**

Created resource:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: postgres-ha-first-manual
  namespace: postgres-db
spec:
  cluster:
    name: postgres-ha
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
```

Apply command used:

```bash
cat <<EOF | sudo -n kubectl apply -f -
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: postgres-ha-first-manual
  namespace: postgres-db
spec:
  cluster:
    name: postgres-ha
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
EOF
```

Kubernetes accepted the resource. Initial status:

| Field | Initial observation |
|---|---|
| Backup name | `postgres-ha-first-manual` |
| Cluster | `postgres-ha` |
| Method | `plugin` |
| Initial phase | `started` |
| Instance selected | `postgres-ha-1` |
| PostgreSQL major version | 19 |
| Event | `Backup started` |

**Important:** `started` does not mean the backup completed or that the base-backup object is present in Garage. Do not create a duplicate backup, delete the resource, or restart PostgreSQL pods while this operation is in progress.

## 3. Immediate next actions

Proceed in this order; update this log only after observing the relevant output.

1. Monitor `postgres-ha-first-manual` with `kubectl get backup`, `kubectl describe backup`, and the `plugin-barman-cloud` logs on the selected instance.
2. Wait for the Backup phase to become `completed`. If it fails, capture the Backup status/events and relevant plugin logs before changing anything.
3. Re-list `s3://cnpg-backups/postgres-ha` using the workload credentials and verify the base-backup objects in addition to the already verified WAL object.
4. Record the backup name/ID, completion time, object key(s), object size(s), and any reported backup metadata.
5. Only after manual backup completion and object verification, configure a ScheduledBackup.
6. Restore to a separate disposable CNPG cluster. Do not overwrite `postgres-ha`.
7. Perform PITR to a known marker time and verify application data, then record observed recovery point and elapsed recovery time.

## 4. Operational commands

Run from the Mac; these commands inspect state and do not mutate the cluster.

### Backup status and details

```bash
ssh k3s-server '
sudo -n kubectl get backup postgres-ha-first-manual -n postgres-db -o wide
sudo -n kubectl describe backup postgres-ha-first-manual -n postgres-db
'
```

### Barman sidecar logs

The initial backup was assigned to `postgres-ha-1`; confirm the selected instance in the Backup status before using its pod name.

```bash
ssh k3s-server '
sudo -n kubectl logs postgres-ha-1 -n postgres-db \
  -c plugin-barman-cloud --since=10m --tail=100
'
```

### Cluster health and archiver counters

```bash
ssh k3s-server '
sudo -n kubectl get cluster postgres-ha -n postgres-db
sudo -n kubectl get pods -n postgres-db -o wide
sudo -n kubectl exec -n postgres-db postgres-ha-2 -c postgres -- \
  psql -U postgres -d postgres -x -c "
    SELECT archived_count, last_archived_wal, last_archived_time,
           failed_count, last_failed_wal, last_failed_time
    FROM pg_stat_archiver;
  "
'
```

### List Garage objects

Use the current terminal's temporary AWS environment variables populated from the Kubernetes Secret. Do not echo them.

```bash
aws s3 ls s3://cnpg-backups/postgres-ha/ \
  --endpoint-url http://172.16.204.1:3900 \
  --recursive
```

If the terminal session has ended, re-export credentials securely from the Kubernetes Secret; never print the Secret or place its values in command history.

## 5. Implementation checklist

- [x] Garage v2.6.0 deployed with persistent host data paths.
- [x] Bucket `cnpg-backups` created.
- [x] Authenticated S3 Pod smoke test passed (upload/read/compare/delete).
- [x] cert-manager 1.22.0 installed; plugin certificates observed Ready.
- [x] Barman Cloud CNPG-I plugin 0.16.0 installed and sidecars running.
- [x] Dedicated Secret reference `garage-s3-credentials` created for plugin credentials.
- [x] ObjectStore `garage-store` created.
- [x] Plugin enabled on `postgres-ha` as WAL archiver.
- [x] WAL archive success logged by Barman.
- [x] WAL object independently listed in Garage.
- [x] Cluster healthy 3/3 at pre-base-backup check.
- [x] Backup CRD schema inspected; plugin method confirmed.
- [x] First manual Backup resource created.
- [ ] First manual Backup reaches `completed`.
- [ ] Base-backup objects independently verified in Garage.
- [ ] ScheduledBackup created and observed.
- [ ] Restore into separate disposable cluster succeeds.
- [ ] PITR test succeeds.
- [ ] RPO/RTO observations recorded.
- [ ] Independent off-Mac copy/failure domain evaluated.

## 6. Lab facts versus production guidance

### Implemented lab facts

- Garage is a single-node service on the same Mac as the K3s VMs.
- The Garage S3 endpoint uses HTTP on the private VMware network.
- Garage replication factor is 1.
- PostgreSQL uses three instances with asynchronous replication.
- WAL archive upload and one WAL object have been verified.
- The first plugin-based manual Backup resource has been created and initially reported `started`; completion and base-backup object verification remain pending.
- No restore or PITR test has yet been demonstrated.

### Production guidance — not implemented in this lab

- Use independently operated or managed object storage in a separate failure domain.
- Enable TLS for S3 traffic and apply network restrictions.
- Use workload identity or a managed secret system and least-privilege credentials.
- Define retention, immutability/object-lock, lifecycle, monitoring, alerting, and credential rotation.
- Run scheduled backups and regularly test restores/PITR.
- Define and measure RPO/RTO; asynchronous database replication does not guarantee zero data loss.
- Keep at least one protected backup copy outside the database host and its physical failure domain.

## 7. Related design document

See [PostgreSQL backups: S3 object storage with Garage](postgres-s3-object-storage-minio-design.md) for architecture, component roles, security notes, and production-versus-lab considerations.


## 8. Completion update — 23 December 2026 UTC

This addendum supersedes the earlier pending status in Steps 8 and 3. The complete reproducible procedure, manifests, commands, verification output, troubleshooting, and production comparison are now in the [step-by-step backup and restore runbook](postgres-garage-barman-cloud-backup-restore-runbook.md).

### 8.1 Manual base backup completed

The Backup resource postgres-db/postgres-ha-first-manual reached phase completed using method plugin and plugin barman-cloud.cloudnative-pg.io.

| Field | Verified result |
|---|---|
| Backup ID | 20261223T044243 |
| Backup name | backup-20261223044242 |
| Timeline | 2 |
| PostgreSQL major version | 19 |
| Online | true |
| Begin LSN / WAL | 0/11004778 / 000000020000000000000011 |
| End LSN / WAL | 0/120000E0 / 000000020000000000000012 |
| Start / completion | 2026-12-23T04:42:43Z / 2026-12-23T04:42:49Z |
| Plugin | 0.16.0 |

Plugin logs reported Completed barman-cloud-backup and Backup completed.

### 8.2 Independent Garage object verification

Using the workload credentials referenced by Kubernetes Secret postgres-db/garage-s3-credentials, the recursive Garage listing returned five objects (approximately 4.0 MiB total):

~~~text
postgres-ha/postgres-ha/base/20261223T044243/backup.info
postgres-ha/postgres-ha/base/20261223T044243/data.tar.gz
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000010.gz
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000011.gz
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000012.gz
~~~

The base-backup metadata and data archive and the listed WAL objects were independently visible in Garage.

### 8.3 Scheduled backup configured

Created postgres-db/postgres-ha-daily with:
- Schedule: 0 0 2 * * * (daily at 02:00:00 UTC).
- Cluster: postgres-ha.
- Method: plugin.
- Plugin: barman-cloud.cloudnative-pg.io.
- Target: prefer-standby.
- backupOwnerReference: self.

At final evidence capture, lastCheckTime was present but no scheduled Backup had completed. First execution was due by 2026-12-24T02:00:00Z. Treat the first scheduled run as pending until a generated Backup resource reaches completed.

### 8.4 Isolated restore completed

Created a separate one-instance Cluster postgres-db/postgres-restore-test using backup ID 20261223T044243, ObjectStore garage-store, and external Barman serverName postgres-ha.

The restore Cluster included the Barman plugin in spec.plugins with enabled=true and isWALArchiver=false. This was necessary because omitting the plugin declaration caused CNPG to report PodSpec volume drift (the plugins volume was removed). The corrected restore Cluster reached healthy state with one Ready instance, postgres-restore-test-1.

### 8.5 Data comparison passed

Both source postgres-ha-2 and restored postgres-restore-test-1 reported PostgreSQL 19.0 and pg_is_in_recovery()=false. Both listed databases app, postgres, template1 and application tables public.ha_lab_test and public.ha_failover_test.

The exact row values and timestamps matched:

- ha_lab_test: id 1, message CNPG replication test, created_at 2026-12-21 20:48:52.186907+00.
- ha_failover_test: id 1, test_name worker1-down-test, created_at 2026-12-22 01:30:12.582563+00.

Final status capture showed source cluster healthy 3/3, restore cluster healthy 1/1, manual Backup completed, ObjectStore present, and all four PostgreSQL Pods 2/2 Running with zero restarts.

### 8.6 Updated implementation checklist

- [x] Garage S3 endpoint and authenticated Kubernetes Pod object operations verified.
- [x] cert-manager and Barman Cloud plugin installed and healthy.
- [x] ObjectStore garage-store created and source plugin configured for WAL archiving.
- [x] At least one WAL archive uploaded and independently listed in Garage.
- [x] Manual physical backup completed.
- [x] Backup metadata and data archive independently listed in Garage.
- [x] Daily ScheduledBackup resource configured.
- [x] Separate one-instance restore Cluster healthy.
- [x] Application table rows and timestamps matched source.
- [ ] First scheduled backup execution completed and verified.
- [ ] PITR to a selected timestamp tested.
- [ ] RPO/RTO measured.
- [ ] Independent off-Mac backup copy/failure domain evaluated.

### 8.7 Scope and limitations

Garage remains a single node with replication factor 1 on the same physical Mac as the VMs. Its endpoint uses HTTP on the private VMware network. The source PostgreSQL cluster uses asynchronous replication. Sustained WAL continuity, scheduled backup execution, PITR, measured RPO/RTO, and independent-site recovery remain unverified. See the runbook for the explicit separation between lab facts and production guidance.
