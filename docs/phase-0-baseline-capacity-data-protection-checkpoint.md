# Phase 0 — Baseline, Capacity, and Data-Protection Checkpoint

**Evidence date:** 23 December 2026 (UTC unless stated otherwise).  
**Environment:** VMware Fusion lab on one Intel Mac; K3s kubeconfig `$HOME/.kube/k3s-vmware.yaml`.  
**Status:** **PARTIAL — baseline, Garage object visibility, storage mapping, and scheduled-backup execution verified; PITR and independent DR remain outstanding.**  
**Safety:** All checks recorded here were read-only except the previously documented temporary SQL transaction (rolled back). No worker or VM was intentionally stopped, no source PVC was changed, and HA-02 was not executed or authorized.

This document records observed Phase 0 evidence. It does not convert planned capabilities into implemented features.

## 1. Purpose and exit gate

Phase 0 establishes the live cluster state, recoverability evidence, storage failure boundary, and host capacity before considering a disruptive primary-worker outage.

The Phase 0 exit gate is not yet met. A one-time scheduled-backup execution has completed and been verified, but PITR and independent off-host DR remain untested. The cluster/backup state must be refreshed immediately before any disruptive test. Explicit user approval for HA-02 is a separate requirement.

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
- At the captured check, its status showed `lastCheckTime: 2026-12-23T04:49:08Z`; no scheduled Backup resource had yet been observed.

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
| WAL archive objects | PARTIAL | Verify sustained continuity and use in PITR |
| PVC/PV node affinity | PASS | Preserve all source PVCs |
| Host capacity snapshot | PASS at captured interval | Recheck before disruptive test or adding VMs |
| Scheduled-backup execution | PASS | One-time scheduled run created a Completed Backup CR; temporary schedule removed. Verify the backup's object set and retain PITR as a separate test |
| PITR | NOT RUN | Execute as a separate isolated recovery test |
| Independent off-Mac DR | NOT RUN | Requires a separate failure domain |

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
