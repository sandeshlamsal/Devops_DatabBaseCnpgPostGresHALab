# Phase 0 — Baseline, Capacity, and Data-Protection Checkpoint

**Evidence date:** 23 December 2026 (UTC unless stated otherwise).  
**Environment:** VMware Fusion lab on one Intel Mac; K3s kubeconfig `$HOME/.kube/k3s-vmware.yaml`.  
**Status:** **PARTIAL — baseline, backup execution, isolated restore, and PITR verified; independent off-Mac DR remains outstanding.**  
**Safety:** All checks recorded here were read-only except the previously documented temporary SQL transaction (rolled back). No worker or VM was intentionally stopped, no source PVC was changed, and HA-02 was not executed or authorized.

This document records observed Phase 0 evidence. It does not convert planned capabilities into implemented features.

## 1. Purpose and exit gate

Phase 0 establishes the live cluster state, recoverability evidence, storage failure boundary, and host capacity before considering a disruptive primary-worker outage.

The Phase 0 exit gate is not yet met. A one-time ScheduledBackup execution, isolated physical restore, and timestamp-targeted PITR have completed and been verified. WAL continuity remains partial, no recurring ScheduledBackup is installed, and independent off-host DR remains untested. The cluster/backup state must be refreshed immediately before any disruptive test. Explicit user approval for HA-02 is a separate requirement.

## 2. Checkpoint 1 — Kubernetes and CNPG baseline

**Result: PASS at the time captured.**

Commands used:

```bash
KCFG="$HOME/.kube/k3s-vmware.yaml"
kubectl --kubeconfig="$KCFG" config current-context
kubectl --kubeconfig="$KCFG" get nodes -o wide
kubectl --kubeconfig="$KCFG" get cluster -n postgres-db postgres-ha
kubectl --kubeconfig="$KCFG" get pods -n postgres-db -o wide
```

Observed:

- The VMware kubeconfig was explicitly supplied. The Mac's default kubectl context is not a reliable indicator of the VMware cluster (the default context was named `default`; the local default context may target kind).
- Four K3s nodes were `Ready`:
  - `master` — `172.16.204.133`
  - `k3s-worker1` — `172.16.204.134`
  - `k3s-worker2` — `172.16.204.135`
  - `k3s-worker3` — `172.16.204.136`
- Source Cluster `postgres-db/postgres-ha` reported 3 instances, 3 ready, and healthy.
- Source PostgreSQL Pods were `2/2 Running`:
  - `postgres-ha-1` on worker1, 0 restarts.
  - `postgres-ha-2` on worker2, 1 restart.
  - `postgres-ha-3` on worker3, 0 restarts.
- The restore test Pod `postgres-restore-test-1` was `2/2 Running` on worker1.
- `cnpg-client-test` was running; `garage-s3-connectivity-test` was `Completed`.

A separate HA-04 transaction through the RW Service created a temporary table, inserted/read a row, and rolled the transaction back. The recorded transaction time was 23 December 2026 05:47:39 UTC. This was a temporary transaction, not a persistent application-table authorization test.

**Interpretation:** This is a point-in-time healthy baseline, not a guarantee of current health. Re-run the checks immediately before any failure exercise.

## 3. Checkpoint 2 — Scheduled backup, backup resource, and CNPG status

**Result: MANUAL BACKUP PASS; ONE-TIME SCHEDULED EXECUTION PASS; NO RECURRING SCHEDULE CURRENTLY INSTALLED.**

Observed ScheduledBackup `postgres-ha-daily`:

- Schedule: `0 0 2 * * *` (02:00 UTC daily).
- Target: `prefer-standby`.
- Method: plugin; plugin name `barman-cloud.cloudnative-pg.io`.
- **Earlier pre-execution snapshot:** its status showed `lastCheckTime: 2026-12-23T04:49:08Z`; no scheduled Backup resource had yet been observed at that point. The one-time trigger and completed Backup are documented below.

Manual Backup:

- Resource: `postgres-ha-first-manual`.
- Phase: `completed`.
- Backup ID: `20261223T044243`.
- Backup metadata and base archive were subsequently independently listed in Garage.

CNPG status at the captured check:

- Source cluster healthy, 3/3.
- Primary: `postgres-ha-3`; promotion time recorded as 05:35:54 UTC.
- Timeline: 3; current WAL `00000003000000000000001A`, LSN `0/1A000000`.
- Replicas `postgres-ha-1` and `postgres-ha-2` were streaming asynchronously.
- Reported replication lag was zero at that snapshot.
- Barman Cloud plugin version: 0.16.0.
- First Point of Recoverability and Last Successful Backup both reported 22 December 2026 22:42:49 CST.
- Working WAL archiving was reported OK, with zero WALs waiting.
- Last archived WAL was `000000030000000000000019` at `2026-12-23T05:55:54.852236Z`.
- A timeline-history archive attempt for `00000003.history` had failed at `2026-12-23T05:35:53.772193Z`; later timeline-3 WAL objects uploaded successfully.

### One-time scheduled-backup execution test — PASS (23 December 2026)

The ScheduledBackup was temporarily patched for a near-term test:

- Temporary schedule: `0 58 11 * * *` (11:58:00 UTC on 23 December 2026).
- `backupOwnerReference` was changed from `self` to `cluster` before execution so the Backup resource would remain owned by the PostgreSQL Cluster after deleting the temporary ScheduledBackup.
- The ScheduledBackup status subsequently reported `lastCheckTime` and `lastScheduleTime` as `2026-12-23T11:58:00Z`, with next schedule time `2026-12-24T11:58:00Z`.
- CNPG created Backup resource `postgres-ha-daily-20261223115800`, method `plugin`, cluster `postgres-ha`, phase `completed`.
- The temporary ScheduledBackup `postgres-ha-daily` was deleted after the backup completed.
- A subsequent read-only listing showed both `postgres-ha-daily-20261223115800` and `postgres-ha-first-manual` still present with phase `completed`; no ScheduledBackup resources remained in `postgres-db`.

**Result: PASS.** The scheduled trigger created a completed Backup resource, and changing ownership to `cluster` preserved that resource after schedule deletion. This verifies the CNPG scheduling path and Backup CR lifecycle; it does not independently prove PITR, full object completeness, or off-host disaster recovery.

The temporary patch was:

```bash
kubectl --kubeconfig="$KCFG" patch scheduledbackup postgres-ha-daily \
  -n postgres-db --type=merge \
  -p '{"spec":{"schedule":"0 58 11 * * *","backupOwnerReference":"cluster"}}'
```

No recurring ScheduledBackup is currently installed; the temporary resource was deleted after the successful test.

## 4. Checkpoint 3 — WAL archiver observation

**Result: PARTIAL — subsequent WAL uploads verified; the two-snapshot archiver sample alone did not show new activity.**

Two `pg_stat_archiver` snapshots on the primary, approximately 60 seconds apart, were identical:

- `archived_count = 6`
- `last_archived_wal = 000000030000000000000019`
- `last_archived_time = 2026-12-23 05:55:54.852236+00`
- `failed_count = 1`
- `last_failed_wal = 00000003.history`
- `last_failed_time = 2026-12-23 05:35:53.772193+00`

No new WAL was archived during that one-minute sample and the failure counter did not increase. This alone is not evidence of a continuing archive failure: there may have been no newly completed segment during the interval.

Garage logs and the S3 listing later confirmed successful uploads of timeline-3 WAL segments ending in `0016`, `0017`, `0018`, and `0019`, at approximately five-minute intervals from 05:40:54Z through 05:55:54Z. The timeline history object was also present.

**Limit:** this verifies the presence of selected archived objects, not sustained WAL continuity over a defined interval or a PITR restore using that interval. Keep WAL continuity/PITR as separate tests.

## 5. Checkpoint 4 — Mac host and Garage capacity

**Result: PASS for the observed point-in-time capacity snapshot; continue monitoring.**

Garage container:

- Container: `garage-s3`.
- Image: `dxflrs/garage:v2.6.0`.
- S3 endpoint: `http://172.16.204.1:3900`.
- Admin API was bound to localhost port 3903; Garage RPC was on container port 3901.
- Container was Up; observed usage was approximately 20.8 MiB RAM and 0.02% CPU.
- Garage logs showed successful PUTs for timeline-3 WAL objects.

Other Docker containers observed running included `kind-control-plane`, `kind-worker`, and `kind-worker2`. They are unrelated to the VMware K3s cluster and were not stopped or modified.

Mac snapshot:

- Physical RAM: 32 GiB.
- Filesystem capacity: 932 GiB.
- Disk available in the captured snapshot: approximately 600 GiB (35% used).
- Memory pressure reported 77% free.
- Swap allocation was approximately 5,120 MiB total, with about 3,886.5 MiB used in the first sample and about 3,822.5 MiB used in a later sample.

CPU/swap interval sample (approximately 60 seconds):

| Metric | Before | After |
|---|---:|---:|
| Swap-ins | 50,503,114 pages | 50,503,754 pages |
| Swap-outs | 52,110,612 pages | 52,110,612 pages |
| Swap-in delta | — | 640 pages (~2.5 MiB at 4 KiB/page) |
| Swap-out delta | — | 0 pages |

CPU idle was approximately 78% in one sample and 85% in the other. Load averages were approximately 2.7–3.4. Swap allocation fell by about 64 MiB between snapshots.

**Assessment:** These samples did not show active swap thrashing or CPU saturation. The four-VM lab plus Garage had headroom at the time measured. This is not sufficient evidence to add two more K3s server VMs: retain the four-VM topology and recheck under sustained backup/restore workload before increasing allocations.

## 6. Checkpoint 5 — Garage node, bucket, keys, and S3 API

**Result: PASS for Garage health and S3 object listing using the Garage-configured local credential.**

Garage status reported:

- One healthy node, version 2.6.0.
- Reported capacity 931.5 GiB; DataAvail approximately 600.1 GiB (64.4%).
- One node only; replication factor 1. This is not object-store HA and shares the Mac failure domain.

Bucket `cnpg-backups`:

- 16 objects.
- Total reported size 4.5 MB (4.2 MiB).
- Global alias `cnpg-backups`.
- Bucket website access disabled.
- Bucket permissions showed the `cnpg-barman-cloud` key with RW access and the Garage default key with RWO access.

The first AWS CLI listing attempt failed with AccessDenied because the CLI was using a key from the Mac's shared AWS credentials file that did not match either Garage key. The credential source was `~/.aws/credentials`; do not copy credential values into documentation or chat.

A subsequent read-only S3 listing using a temporary, command-scoped credential override sourced from `~/garage-s3/.env` succeeded. It listed:

- Manual backup `20261223T044243`: `backup.info` and `data.tar.gz`.
- Timeline-2 WAL objects and the partial segment.
- Timeline-history object `00000003.history.gz`.
- Timeline-3 WAL objects ending `0016` through `0019`.
- WAL objects under the restore-test prefix.

This independently confirms object visibility through Garage's S3 API. It does not by itself prove PITR or independent disaster recovery.

**Credential safety:** no secret values belong in this document. The local AWS credentials file was observed with mode 0644; a recommendation was made to set it to mode 0600. The change was not confirmed in the evidence supplied, so do not record it as completed. Do not rotate Garage keys or change the CNPG Kubernetes Secret as part of this Phase 0 checkpoint.

## 7. Checkpoint 6 — PostgreSQL PVC/PV and node-local storage mapping

**Result: PASS — node affinity and backing paths verified.**

All four PVCs were Bound, each 5 GiB, RWO, Filesystem mode, StorageClass `local-path`. Each corresponding PV had reclaim policy `Delete` and required node affinity to exactly one worker.

| Claim | Pod | Worker affinity | PV backing path |
|---|---|---|---|
| `postgres-ha-1` | `postgres-ha-1` | `k3s-worker1` | `/var/lib/rancher/k3s/storage/pvc-bdb21fb5-4f7d-47c8-a367-aa6cfbd842c8_postgres-db_postgres-ha-1` |
| `postgres-ha-2` | `postgres-ha-2` | `k3s-worker2` | `/var/lib/rancher/k3s/storage/pvc-d6abc882-0fe7-484a-8448-5e0d7b72675e_postgres-db_postgres-ha-2` |
| `postgres-ha-3` | `postgres-ha-3` | `k3s-worker3` | `/var/lib/rancher/k3s/storage/pvc-097a4092-48f7-48c9-9808-29b20118dd6e_postgres-db_postgres-ha-3` |
| `postgres-restore-test-1` | `postgres-restore-test-1` | `k3s-worker1` | `/var/lib/rancher/k3s/storage/pvc-d82a8342-b4f8-4904-83e8-95c596c32945_postgres-db_postgres-restore-test-1` |

The PVs use `.spec.local.path`, not a shared network filesystem. The source PostgreSQL instances are distributed across three workers, but each data volume is local to its assigned worker. The restore-test volume is also on worker1.

**Operational implications:**

1. PostgreSQL streaming replication provides database-level copies on separate workers; it does not make a local PV portable.
2. If a worker is unavailable, its local PV cannot simply be mounted on another worker. Recovery of the original instance depends on the worker and its local disk returning, or on a separate restore/recovery workflow.
3. The `Delete` reclaim policy means PVC deletion can result in backing data deletion by the provisioner. Never delete source PVCs/PVs as part of HA-02.
4. The restore test is a useful separate logical database restore, but its storage is still on the same worker and physical Mac failure domain.

**Conclusion:** this lab has database-level replication and backup/restore evidence, but it does not have storage-level HA.

## 8. Phase 0 status and remaining gates

| Check | Status | Remaining action |
|---|---|---|
| K3s node and source CNPG health | PASS at captured snapshot | Recheck immediately before any test |
| Manual physical backup | PASS | Retain backup evidence |
| Isolated restore | PASS (separate restore runbook) | Keep restore evidence; decide whether restore cluster remains running |
| Garage health and S3 object listing | PASS | Same-Mac, single-node limitation remains |
| WAL archive objects / continuity | PARTIAL / NOT ACCEPTED | Selected objects and one PITR target are verified; demonstrate continuity across a defined interval and validate recovery using that interval |
| PVC/PV node affinity | PASS | Preserve all source PVCs |
| Host capacity snapshot | PASS at captured interval | Recheck before disruptive test or adding VMs |
| Scheduled-backup execution | PASS (one-time) | Backup `postgres-ha-daily-20261223115800`, ID `20261223T115801`, reached Completed; temporary schedule removed. No recurring ScheduledBackup is installed. |
| PITR-01 | PASS | Target `2026-12-23T12:11:45Z`; before-target marker present and after-target marker absent in isolated Cluster `postgres-pitr-test` |
| RPO/RTO measurement | NOT RUN | Record timestamps and measured data-loss/recovery duration; no defensible values exist yet |
| Independent off-Mac DR | NOT RUN | Requires a separate failure domain and restore test |

### HA-02 remains blocked

Do not execute HA-02 until all of the following are true:

- Recheck all K3s nodes and the source Cluster at 3/3 healthy.
- Identify the live primary and worker immediately before the test; do not assume the previously observed primary is still current.
- Confirm both replicas are streaming and capture current replication LSNs.
- Verify a fresh successful backup; the one-time scheduled execution test is complete, but do not assume a recurring schedule is active (the temporary ScheduledBackup was deleted).
- Confirm primary PVC/PV and node affinity, and preserve all source PVCs.
- Confirm host capacity, no concurrent backup/restore/maintenance, VMware console access, and an agreed worker recovery procedure.
- Obtain explicit user approval for the specific disruptive action.

The user's earlier authorization to perform read-only Phase 0 checks is not authorization to stop or power off a VM.

## 9. Production guidance — separate from implemented lab facts

The current implementation is a single-host lab. For production-grade resilience, evaluate independent compute and storage failure domains, redundant object storage or an external S3 service, off-site backup/WAL copies, tested PITR, explicit RPO/RTO targets, and a recovery environment that does not depend on the original host. These are design recommendations only; they are not implemented by the current lab.


### PITR-01 — Point-in-time recovery — PASS (23 December 2026 UTC)

- Target: `2026-12-23T12:11:45Z`.
- Before-target marker `pitr-marker-20261223-1212utc` was present at `12:11:44.324934+00`.
- After-target marker `pitr-after-target-20261223` was committed at `12:13:19.591136+00` and was absent from the restored database.
- WAL `00000003000000000000001B` was archived; Garage object size was 16,638 bytes.
- New isolated Cluster `postgres-pitr-test` reached healthy 1/1; `pg_is_in_recovery()=f`.
- Final inventory: source `postgres-ha` 3/3 healthy; `postgres-restore-test` 1/1 healthy; `postgres-pitr-test` 1/1 healthy. All five 5 GiB PVCs were Bound.

The detailed procedure, actual output, interpretation, and safety/cleanup notes are in the backup/restore runbook. No cluster was deleted. Independent off-Mac DR remains NOT RUN.


## PITR-01 — Point-in-time recovery to 2026-12-23T12:11:45Z

**Result: PASS — recovery boundary verified by database contents (23 December 2026 UTC).**

### Purpose and safety

Restore the source physical backup and archived WAL to a timestamp between two known marker transactions. Recovery was performed into a new Cluster, `postgres-pitr-test`, with its own 5 GiB PVC. The source `postgres-ha` and the existing `postgres-restore-test` were not modified or deleted.

### Preconditions and observed archive evidence

- Source `postgres-ha` was healthy, 3/3, with primary `postgres-ha-3`.
- Before-target marker: `pitr-marker-20261223-1212utc`, timestamp `2026-12-23 12:11:44.324934+00`.
- Target: `2026-12-23T12:11:45Z`.
- After-target marker: `pitr-after-target-20261223`, timestamp `2026-12-23 12:13:19.591136+00`.
- The after-target transaction switched WAL to LSN `0/1B0001A0`.
- Source `pg_stat_archiver` reported `archived_count=8`, last archived WAL `00000003000000000000001B`, last archived time `2026-12-23 12:13:20.790354+00`, `failed_count=1`, and last failed WAL `00000003.history`.
- Garage independently listed `postgres-ha/postgres-ha/wals/0000000300000000/00000003000000000000001B.gz`, size 16,638 bytes, last modified `2026-12-23T12:13:20.551Z`.
- The one historical timeline-history failure did not prevent subsequent timeline-3 WAL archival or this PITR recovery.

### Commands used

Marker transactions were executed against the source primary using `psql`. The after-target marker command was:

```bash
KCFG="$HOME/.kube/k3s-vmware.yaml"
kubectl --kubeconfig="$KCFG" exec -i -n postgres-db postgres-ha-3 \
  -c postgres -- psql -U postgres -d app -X -v ON_ERROR_STOP=1 <<'SQL'
INSERT INTO public.lab_pitr_markers (marker_id, note)
VALUES (
    'pitr-after-target-20261223',
    'Must NOT appear in the PITR restore targeted at 12:11:45 UTC'
)
RETURNING marker_id, created_at, note;

SELECT pg_switch_wal() AS switched_to_lsn;
SQL
```

The isolated recovery Cluster was created with:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-pitr-test
  namespace: postgres-db
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie
  storage:
    storageClass: local-path
    size: 5Gi
  plugins:
    - name: barman-cloud.cloudnative-pg.io
      enabled: true
      isWALArchiver: false
      parameters:
        barmanObjectName: garage-store
  bootstrap:
    recovery:
      source: postgres-ha
      recoveryTarget:
        targetTime: "2026-12-23T12:11:45Z"
  externalClusters:
    - name: postgres-ha
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: garage-store
          serverName: postgres-ha
YAML
```

Apply and validate:

```bash
kubectl --kubeconfig="$KCFG" apply -f - <<'YAML'
# The Cluster manifest shown above
YAML

KUBECONFIG="$KCFG" kubectl cnpg status postgres-pitr-test -n postgres-db

kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  postgres-pitr-test-1 -c postgres -- \
  psql -U postgres -d app -X -c "
SELECT pg_is_in_recovery() AS is_in_recovery;
SELECT marker_id, created_at, note
FROM public.lab_pitr_markers
ORDER BY created_at;
"
```

### Actual observed output

After-target marker insertion and WAL switch:

```text
         marker_id          |          created_at           |                             note
----------------------------+-------------------------------+--------------------------------------------------------------
 pitr-after-target-20261223 | 2026-12-23 12:13:19.591136+00 | Must NOT appear in the PITR restore targeted at 12:11:45 UTC
(1 row)

INSERT 0 1
 switched_to_lsn
-----------------
 0/1B0001A0
(1 row)
```

Archive verification:

```text
 archived_count |    last_archived_wal     |      last_archived_time       | failed_count | last_failed_wal
----------------+--------------------------+-------------------------------+--------------+------------------
              8 | 00000003000000000000001B | 2026-12-23 12:13:20.790354+00 |            1 | 00000003.history
(1 row)

Key: postgres-ha/postgres-ha/wals/0000000300000000/00000003000000000000001B.gz
LastModified: 2026-12-23T12:13:20.551Z
Size: 16638
```

CNPG recovery status:

```text
Cluster Summary
Name:                     postgres-db/postgres-pitr-test
Primary instance:         postgres-pitr-test-1
Status:                   Cluster in healthy state
Instances:                1
Ready instances:          1
```

PITR boundary query:

```text
 is_in_recovery
----------------
 f
(1 row)

          marker_id           |          created_at           |              note
------------------------------+-------------------------------+---------------------------------
 pitr-marker-20261223-1212utc | 2026-12-23 12:11:44.324934+00 | PITR recovery validation marker
(1 row)
```

The after-target marker is absent from the restored result.

Final cross-cluster health check:

```text
NAME                    INSTANCES   READY   STATUS                     PRIMARY
postgres-ha             3           3       Cluster in healthy state   postgres-ha-3
postgres-pitr-test      1           1       Cluster in healthy state   postgres-pitr-test-1
postgres-restore-test   1           1       Cluster in healthy state   postgres-restore-test-1
```

All five PostgreSQL PVCs were Bound at 5 GiB. The source and earlier restore clusters remained healthy.

### Interpretation, cleanup, and result

The restored database contains the transaction committed before the requested target and excludes the transaction committed after it. `pg_is_in_recovery()=f` confirms the restored instance completed recovery and was promoted. **PITR-01 PASS.**

No cleanup was performed. Keep `postgres-pitr-test` and `postgres-restore-test` as evidence until the user explicitly requests cleanup. Independent off-Mac DR remains untested; Garage is a single-node service on the same Mac.
