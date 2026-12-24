# Master HA, Resilience, Backup, and Disaster-Recovery Test Plan

**Document role:** Authoritative test plan for the current VMware Fusion lab.  
**Last reconciled:** 24 December 2026 UTC.  
**Current platform:** One Intel Mac host, seven VMware Fusion VMs (three K3s servers, three workers, one HAProxy VM), three-member embedded-etcd K3s control plane, CloudNativePG 1.31.0, PostgreSQL 19.0.  
**Status rule:** A test is PASS only when its acceptance evidence has been observed and recorded. Planned, configured, or expected behavior is not a pass.

> This is a learning-lab plan. All seven VMs and the Garage object store share one physical Mac failure domain. The current setup is not production-grade physical HA or independent DR. The foundation milestone was closed on 24 December 2026; see the [foundation closeout](../lab-foundation-closeout-2026-12-24.md).

## 1. Source-of-truth documents

| Subject | Authoritative document |
|---|---|
| Current VMware node inventory, baseline, and executed HA evidence | [VMware K3s + CNPG HA test log](../vmware-k3s-ha-test-log.md) |
| Phase 0 baseline, host capacity, Garage S3 verification, and PVC/PV evidence | [Phase 0 checkpoint](../phase-0-baseline-capacity-data-protection-checkpoint.md) |
| HA-04 client reconnection procedure and evidence | [HA-04 client reconnection runbook](../ha-04-client-reconnection-runbook.md) |
| Manual backup, Garage, Barman Cloud, and restore procedure | [Garage + Barman Cloud backup/restore runbook](../postgres-garage-barman-cloud-backup-restore-runbook.md) |
| Host, VMware, Docker, and guest resource measurements | [Resource sizing snapshot](../mac-vmware-docker-resource-sizing.md) |
| Three-server embedded-etcd migration design | [Three-server K3s embedded-etcd plan](../vmware-k3s-three-server-etcd-ha-plan.md) |
| Isolated logical etcd quorum exercise | [etcd quorum logical lab](../etcd-quorum-logical-lab.md) |
| Garage/Barman implementation history | [Garage + Barman Cloud implementation log](../postgres-garage-barman-cloud-implementation-log.md) |

The repository README is the navigation and high-level status page. This document owns the current test IDs, execution order, and acceptance criteria. Detailed runbooks own exact procedures and command output.

## 2. Current implemented baseline

### 2.1 VMware and Kubernetes

| Component | Current verified state |
|---|---|
| Physical host | Intel MacBook Pro, 12 logical CPUs, 32 GiB RAM |
| Hypervisor | VMware Fusion |
| VMs | Six Ubuntu 26.04.1 LTS Kubernetes VMs plus one HAProxy VM |
| K3s servers | `master` .133, `k3s-server2` .137, `k3s-server3` .138; three embedded-etcd voting members |
| Workers | `k3s-worker1` .134, `k3s-worker2` .135, `k3s-worker3` .136 |
| Per-VM configured resources | 2 vCPU, approximately 5.2 GiB RAM, 30 GB virtual disk |
| K3s | v1.37.4+k3s1 |
| Container runtime | containerd 2.3.8-k3s1 |
| HAProxy | `k3s-api-lb`, 172.16.204.140; single VM |\n| Final Kubernetes state | Six of six nodes Ready at 24 December closeout |\n| Physical failure domains | One Mac host; no independent host, rack, AZ, or site |

### 2.2 CloudNativePG and PostgreSQL

- CNPG operator 1.31.0 is installed with two replicas, leader election, and required hostname anti-affinity. OP-HA-01 controlled leader-Pod deletion and recovery passed; this does not provide Kubernetes control-plane HA.
- Source Cluster: `postgres-db/postgres-ha`, PostgreSQL 19.0, three instances.
- The source cluster was verified healthy at 3/3 Ready.
- Replication is asynchronous; zero RPO is not established.
- Each instance has a separate 5 GiB node-local `local-path` PVC.
- K3s now uses three embedded-etcd voting members; the one-server outage and recovery test K3S-QUORUM-01 passed. See the VMware test log for direct quorum and endpoint evidence.
- The latest recorded controlled promotion moved the primary from worker2 to worker3 and advanced the PostgreSQL timeline from 2 to 3. Confirm live roles before any future failure test; do not assume the primary remains on worker3.

### 2.3 Backup and restore

- Garage v2.6.0 runs as a single-node Docker service on the Mac with replication factor 1.
- Barman Cloud CNPG-I plugin v0.16.0 and cert-manager 1.22.0 are installed.
- ObjectStore `garage-store` is configured and WAL objects were observed in Garage.
- Manual physical backup `postgres-ha-first-manual` completed; backup ID `20261223T044243`.
- Separate Cluster `postgres-restore-test` restored successfully and reached 1/1 healthy.
- Source and restored database/table inventory and selected exact rows/timestamps matched.
- A one-time ScheduledBackup trigger completed as Backup `postgres-ha-daily-20261223115800`, backup ID `20261223T115801`; the temporary ScheduledBackup was deleted afterward. No recurring schedule is currently installed.
- PITR-01 passed at `2026-12-23T12:11:45Z` in isolated Cluster `postgres-pitr-test` using before/after marker validation.
- Sustained WAL continuity remains PARTIAL / NOT ACCEPTED; measured RPO/RTO and independent off-Mac DR are NOT RUN.

## 3. Current VMware test register

| Test ID | Scenario | Status | Evidence / boundary |
|---|---|---|---|
| HA-01 | Worker1 outage while hosting a replica; primary remains active; worker and replica recover | **PASS** | Worker1 returned, replica rejoined, cluster returned to 3/3, both replicas streamed. No measured RTO. |
| HA-02 | Abrupt outage of the worker currently hosting the PostgreSQL primary | **NOT RUN** | Must use live primary placement at execution time. Local-path storage makes this a disruptive node/storage recovery exercise. |
| HA-03 | Controlled primary switchover from worker2 to worker3 | **PASS** | Promotion completed, timeline 2 → 3, former primary and other standby rejoined and caught up; cluster returned to 3/3. |
| HA-04 | New client connection through `postgres-ha-rw` after promotion; identity check and temporary write/read/rollback | **PASS** | Client reached the promoted primary and transaction rolled back. This is a new connection, not survival of an existing TCP session. |
| APP-01 | Persistent application-table write/read using the intended application role and grants | **NOT VERIFIED** | Separate from HA-04's temporary-table transaction. Do not claim application authorization workflow complete. |
| BAK-01 | Manual physical backup to Garage | **PASS** | Backup completed and metadata, base archive, and WAL objects were independently listed. |
| REST-01 | Restore backup to a separate CNPG Cluster | **PASS** | `postgres-restore-test` reached healthy 1/1. |
| REST-02 | Compare restored database and selected application data with source | **PASS** | Database/table inventory and exact selected rows/timestamps matched. |
| SCH-01 | One-time ScheduledBackup execution | **PASS** | Backup `postgres-ha-daily-20261223115800`, backup ID `20261223T115801`, reached completed; temporary schedule subsequently deleted. No recurring schedule remains. |
| WAL-01 | Sustained WAL archival and recoverability across a measured interval | **PARTIAL / NOT ACCEPTED** | Individual WAL objects were observed; sustained continuity and restore use of the interval are not proven. |
| PITR-01 | Point-in-time restore to a selected timestamp/LSN boundary | **PASS** | Isolated `postgres-pitr-test` restored to `2026-12-23T12:11:45Z`; before-target marker present, after-target marker absent, recovery completed. This proves the tested point only. |
| RPO/RTO-01 | Measure data-loss window and recovery duration | **NOT RUN** | No defensible measured RPO/RTO currently exists. |
| DR-01 | Restore from an independent off-Mac failure domain | **NOT RUN** | Garage is on the same Mac and has replication factor 1. |
| OP-HA-01 | Two CNPG operator replicas, hard hostname anti-affinity, controlled leader-Pod deletion and leader-election recovery | **PASS** | Lease holder changed to the surviving operator; transitions increased to 2; replacement Pod restored 2/2 Ready on separate nodes; all three PostgreSQL clusters remained healthy. See the [VMware HA test log](../vmware-k3s-ha-test-log.md#op-ha-01--cnpg-operator-high-availability-and-leader-failover). |
| K3S-QUORUM-01 | Three embedded-etcd voters; one-server outage, two-member quorum, API/CNPG availability, server recovery | **PASS** | Direct health checks showed committed proposals on both surviving members during outage and all three after recovery; all six nodes Ready at closeout. See VMware test log. |
| ST-HA-01 | Storage recovery after worker or storage-device failure | **NOT RUN** | Current `local-path` volumes are node-local; no independent storage HA is implemented. |

Historical Multipass test IDs and results are not interchangeable with these VMware test IDs. They remain in the README as historical learning evidence.

## 4. Execution order and gates

### Phase 0 — Baseline, capacity, and data-protection gate

**Purpose:** establish a safe baseline before disruptive tests or adding VMs.

**Latest recorded outcome (23 December 2026): PARTIAL.** The overall foundation milestone was subsequently closed on 24 December after the three-server embedded-etcd migration and K3S-QUORUM-01 outage/recovery test passed. This does not change the Phase 0 data-protection limitations: WAL continuity remains partial, no recurring ScheduledBackup is installed, and independent off-Mac DR remains untested. The read-only baseline, Garage S3 object listing, host capacity sample, and PVC/PV node-affinity mapping were completed. Manual backup, isolated physical restore, one-time ScheduledBackup execution, and PITR-01 are verified. WAL continuity remains partial, no recurring ScheduledBackup is installed, and independent off-Mac DR is untested; therefore the Phase 0 exit gate remains not met.

Detailed commands, evidence, limitations, and observed values are recorded in the [Phase 0 checkpoint](../phase-0-baseline-capacity-data-protection-checkpoint.md). Key findings:

- All four K3s nodes were Ready; source Cluster `postgres-ha` was healthy 3/3 at the captured snapshot. Primary was `postgres-ha-3` on worker3 at that time; re-discover live roles before any test.
- Manual backup `postgres-ha-first-manual` completed (backup ID `20261223T044243`). Separate restore Cluster `postgres-restore-test` restored successfully.
- Garage v2.6.0 was healthy as a single node; `cnpg-backups` contained 16 objects (4.5 MB). A temporary command-scoped Garage credential override enabled successful S3 object listing. The earlier AccessDenied was caused by the local AWS CLI using a different credential source/key; no CNPG Secret change was needed.
- Selected timeline-3 WAL objects and the timeline history object were present. A later isolated PITR test passed for one target timestamp, but selected objects and one successful PITR do not establish sustained WAL continuity across a defined interval.
- Mac capacity samples showed 77% free memory pressure, low CPU load, approximately 2.5 MiB swap-ins over a 60-second sample, and no swap-outs during that sample. Keep the four-VM topology; do not infer that two additional VMs are safe from one snapshot.
- Source PVCs are 5 GiB RWO `local-path` volumes with required node affinity to their individual workers. PV reclaim policy is `Delete`. Restore-test PVC is on worker1. This is node-local storage, not storage HA; preserve source PVCs.
- HA-04's temporary SQL transaction was rolled back; it did not test persistent application-table authorization.

Required remaining checks:

1. Reconcile the remaining WAL continuity evidence and define a measured observation interval; do not infer continuity from selected objects.
2. Recheck current node/cluster health, primary and replica placement, replication state, and PVC/PV mapping immediately before any disruptive test.
3. Recheck host memory pressure, swap trend, CPU/load, and free disk.
4. Confirm no backup, restore, upgrade, storage migration, or unrelated maintenance is active.
5. Confirm VMware console access and a worker recovery procedure.

**Exit gate:** current cluster state is understood, a fresh successful backup is available, host capacity is acceptable for the selected test, and no unrelated maintenance is in progress. If any condition is unclear, stop and investigate before failure injection.

**Safety:** completion of Phase 0 documentation does not authorize HA-02. The user must explicitly approve the specific disruptive action before a worker/VM is stopped or powered off.

### Phase 1 — Complete backup and recovery evidence

1. Verify WAL archival continuously over a defined interval and document any gaps/errors; the existing PITR pass validates one point, not a sustained recovery window.
2. Define and measure backup duration, restore duration, and the observed data-loss boundary; do not label unmeasured values as RPO/RTO.
3. Decide whether to install a recurring ScheduledBackup after reviewing cadence/retention; the previous temporary schedule was removed.
4. Document Garage's same-Mac limitation and plan an independent copy before claiming DR.

**Exit gate:** backup execution and a point-in-time restore are evidenced; WAL continuity is demonstrated across a defined interval and used in a recovery validation; recovery duration/data-loss observations are recorded; and the same-host limitation is explicit. Independent off-Mac DR remains a separate later gate.

### Phase 2 — HA-02 primary-worker outage

**Purpose:** test the database and Kubernetes response when the worker hosting the current primary becomes unavailable.

**Critical preconditions:**

- Re-discover the primary and its worker immediately before the test. The current primary can change after a switchover or failover.
- Confirm 3/3 healthy source cluster, both replicas streaming, and a fresh successful backup.
- Record which PV/PVC is bound to the primary and its node affinity. A local-path volume is not portable to another worker.
- Ensure no backup, restore, upgrade, storage migration, or other failure test is active.
- Agree on an explicit VM power-off and recovery procedure before execution.
- Have console access to VMware and a way to restore the worker.
- Use disposable marker data and capture timestamps. Never assume asynchronous replication has zero data loss.

**Execution outline (not an instruction to run now):**

1. Capture baseline cluster health, primary identity, RW Service EndpointSlice, replication LSNs, and a marker transaction.
2. Record the exact time the primary worker is made unavailable.
3. Observe Kubernetes node state, Pod state, CNPG conditions, promotion decision, RW Service endpoint changes, and client-visible behavior.
4. Do not force promotion or delete PVCs to make the test appear successful.
5. Restore the worker using the agreed VMware procedure.
6. Observe the original local volume and PostgreSQL instance recovery/rejoin behavior.
7. Verify cluster health, replication catch-up, marker data, and application connectivity.
8. Record manual intervention, outage duration, data-loss evidence, and unresolved conditions.

**Acceptance criteria:** a single worker outage is detected; a writable primary is established only according to CNPG's supported behavior; RW Service points to the actual primary; the returning worker and its data recover safely; cluster returns to 3/3; data checks pass; limitations and measured timings are recorded.

**Abort conditions:** cluster not 3/3 before test; no recent verified backup; unexpected PVC/PV mapping; insufficient host capacity; active backup/restore or maintenance; unclear VM recovery path; or any sign of an existing data-integrity issue.

### Phase 3 — Client and application behavior

- Keep HA-04's current scope: a new connection after controlled switchover.
- Add a separately instrumented application/client test for connection loss, bounded retry/backoff, transaction safety, and reconnection after an unplanned failover.
- Verify the intended application role can perform only the required persistent table operations through the RW Service.
- Verify read-only access through the `-ro` Service separately.
- Do not equate a successful TCP connection or temporary-table transaction with application authorization, pooler behavior, or existing-session continuity.

### Phase 4 — Operator and control-plane availability (operator and etcd foundation tests completed)

1. Complete Phase 0 capacity gates before creating additional VMs.
2. CNPG operator HA is implemented and OP-HA-01 passed: two replicas, leader election, hard hostname anti-affinity, controlled leader deletion, Lease handover, replacement Pod, and healthy database clusters were observed. See the [VMware HA test log](../vmware-k3s-ha-test-log.md#op-ha-01--cnpg-operator-high-availability-and-leader-failover).
3. Separately migrate K3s from its current single SQLite server to the planned three-server embedded-etcd topology using the dedicated migration plan; this remains planned and is not implemented.
4. Verify three etcd voters, quorum of two, API availability after one server loss, and clean member recovery.

Operator redundancy and Kubernetes API/etcd availability are different failure domains and must be tested independently.

### Phase 5 — Storage resilience

1. Evaluate storage systems against host resources, operational complexity, failure domains, durability, and recovery behavior.
2. Do not migrate live PostgreSQL PVCs until a backup and rollback plan is verified.
3. Start with disposable volumes and test provisioning, attachment, node loss, detach/reattach, and data integrity.
4. Keep one independent data volume per PostgreSQL instance; never mount one writable PostgreSQL data directory simultaneously into multiple instances.
5. Test worker loss separately from storage-system loss.

### Phase 6 — Independent disaster recovery

1. Define target RPO/RTO before selecting the architecture.
2. Copy backups and WAL to a genuinely independent host/account/site or region.
3. Build a separate recovery environment and document its prerequisites.
4. Restore or promote the recovery cluster without depending on the original Mac.
5. Validate application connectivity and data consistency.
6. Measure RPO/RTO and document failback and split-brain prevention.
7. Repeat the exercise after remediation.

A backup job, object listing, or same-Mac restore is not proof of independent DR.

## 5. Evidence required for every test

Record the following for every execution:

- Test ID, date/time, operator, and exact lab version.
- Objective, scope, preconditions, and explicit safety/abort checks.
- Baseline Kubernetes nodes, CNPG health, primary/replica roles, PVC/PV mapping, and relevant endpoints.
- Exact commands and sanitized output; never record credential values or decoded Secrets.
- Start, detection, impact, recovery, and completion timestamps with timezone.
- PostgreSQL timeline/LSN, replication state/lag, and marker-data results where applicable.
- Client-visible interruption and reconnect behavior.
- Manual actions, unexpected restarts, errors, and recovery steps.
- Result: PASS, FAIL, BLOCKED, NOT RUN, or PARTIAL.
- What the evidence proves and what it does not prove.
- Runbook/document updated and follow-up issue.

## 6. Lab safety and interpretation rules

- One failure scenario at a time. Do not combine primary, worker, control-plane, and storage failures.
- Do not run destructive tests until the user explicitly chooses to execute that test and confirms the planned failure action.
- Never delete source-cluster PVCs or source PostgreSQL data as a shortcut.
- Do not use commands copied from historical Multipass sections against the current VMware environment.
- Always select `$HOME/.kube/k3s-vmware.yaml` for Mac-side VMware kubectl commands; the default Mac context may be kind.
- Keep credentials out of terminal transcripts, screenshots, commits, and documentation.
- Asynchronous replication does not guarantee zero RPO.
- Node-local `local-path` storage is not portable storage HA.
- All VMs and Garage share one physical Mac failure domain.
- Production guidance must be labelled as design guidance, not as an implemented lab capability.

## 7. Deferred follow-on work (not required to close the foundation milestone)

1. Continue documentation consistency checks against the verified lab evidence; the README, test plan, Phase 0 checkpoint, VMware test log, and backup/restore runbook have been reconciled for the current backup/PITR results.
2. Measure WAL continuity over a defined interval and record gaps/errors; existing selected-object checks and the single PITR pass do not prove sustained continuity.
3. Establish defensible recovery measurements (backup duration, restore duration, and observed data-loss boundary) before assigning RPO/RTO values.
4. CNPG operator HA and controlled leader failover (OP-HA-01) and three-server embedded-etcd quorum/outage recovery (K3S-QUORUM-01) are validated. The foundation closeout is documented; future work is limited to the separately tracked gaps and should not be treated as prerequisites to the completed foundation milestone.
5. Evaluate storage HA and independent off-Mac DR as separate failure-domain workstreams.
6. HA-02 remains a separately gated disruptive test. Do not execute it unless the user explicitly approves the specific primary-worker outage after fresh prechecks.


### PITR-01 — Point-in-time recovery — PASS (23 December 2026 UTC)

- Target: `2026-12-23T12:11:45Z`.
- Before-target marker `pitr-marker-20261223-1212utc` was present at `12:11:44.324934+00`.
- After-target marker `pitr-after-target-20261223` was committed at `12:13:19.591136+00` and was absent from the restored database.
- WAL `00000003000000000000001B` was archived; Garage object size was 16,638 bytes.
- New isolated Cluster `postgres-pitr-test` reached healthy 1/1; `pg_is_in_recovery()=f`.
- Final inventory: source `postgres-ha` 3/3 healthy; `postgres-restore-test` 1/1 healthy; `postgres-pitr-test` 1/1 healthy. All five 5 GiB PVCs were Bound.

The detailed procedure, actual output, interpretation, and safety/cleanup notes are in the backup/restore runbook. No cluster was deleted. Independent off-Mac DR remains NOT RUN.
