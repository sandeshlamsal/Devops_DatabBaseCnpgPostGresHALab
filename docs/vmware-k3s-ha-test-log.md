# VMware Fusion K3s + CloudNativePG HA Test Log

> **Scope:** This document records the newer VMware Fusion lab. It is separate from the earlier Multipass lab history already documented in the repository README. Only observed results are marked PASS; planned tests are not represented as completed.

## Lab environment

| Item | Verified value |
|---|---|
| Host | Intel MacBook Pro; all VMs share this one physical host |
| Hypervisor | VMware Fusion |
| VM operating system | Ubuntu 26.04.1 LTS |
| Kubernetes distribution | K3s |
| Kubernetes version | v1.37.4+k3s1 |
| Container runtime | containerd 2.3.8-k3s1 |
| CNPG namespace | `postgres-db` |
| CNPG cluster | `postgres-ha` |
| PostgreSQL instances | 3 |
| PostgreSQL image | `ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie` |
| Storage | 5 GiB per instance, `local-path`, RWO |
| Replication mode | Asynchronous (`sync_state=async`) |

### VM and Kubernetes node mapping

| VM | Kubernetes node | IP |
|---|---|---|
| K3s server | `master` | `172.16.204.133` |
| Worker 1 | `k3s-worker1` | `172.16.204.134` |
| Worker 2 | `k3s-worker2` | `172.16.204.135` |
| Worker 3 | `k3s-worker3` | `172.16.204.136` |

All four VMs run on the same Mac. This lab can demonstrate Kubernetes node and PostgreSQL instance behavior, but it does **not** provide physical-host, availability-zone, or site-level high availability.

### Current resource sizing and workload footprint (22 December 2026)

Host and VM sizing observed for the active VMware lab:

| Resource | Value |
|---|---:|
| Mac host | Intel MacBook Pro |
| Host CPU / memory | 12 logical CPUs / 32 GiB RAM |
| Host filesystem capacity | 932 GiB |
| VM count | 4 |
| Per-VM allocation | 2 vCPU, approximately 5.2 GiB RAM, 30 GB virtual disk |
| Guest root filesystem | 28 GiB per VM |
| Aggregate VM allocation | 8 vCPU, approximately 20.8 GiB RAM, 120 GB nominal virtual disk |

The VM allocation is approximately 67% of host logical CPU count and 65% of host RAM. These are configured guest allocations, not dedicated physical CPU reservations or measured host consumption. Keep host headroom for macOS, VMware, Docker/Garage, and other processes. Available host disk was not re-measured as part of this snapshot.

Current PostgreSQL footprint:

- Source Cluster `postgres-ha`: 3 instances, 5 GiB local-path PVC each; 100m CPU / 256 MiB memory requests and 1 CPU / 1 GiB limits per instance.
- Isolated recovery Cluster `postgres-restore-test`: 1 instance with a separate 5 GiB local-path PVC.
- Source and restore PVC requests total 20 GiB while both clusters exist.
- Garage v2.6.0 is a single-node service on the same Mac, replication factor 1; its reported 931.5 GiB capacity is not an independent storage failure domain.

**Sizing interpretation:** a follow-up live host capture recorded approximately 85.8% CPU idle in two samples, Docker container memory of about 1.91 GiB (Garage ~21 MiB; kind containers ~1.89 GiB), and host swap usage of 3.23 GiB out of 4 GiB (78.9%). macOS reported 77% system-wide free-memory percentage; `top` reported about 3.75 GiB in the compressor. The K3s guests each showed 3.6–4.2 GiB available memory and low load averages. These differently scoped metrics are not additive. The swap allocation warrants trend monitoring even though CPU and guest-level snapshots look comfortable. Do not add the two planned K3s servers until swap trend, host pressure under sustained backup/restore workload, and free disk are rechecked. The proposed six-VM design targets approximately 19–19.5 GiB RAM but allocates 12 vCPU across a 12-logical-CPU host. See the [complete resource sizing record](mac-vmware-docker-resource-sizing.md).

### Current backup and restore status (23 December 2026 UTC)

- Manual plugin-based physical backup `postgres-ha-first-manual` completed; backup ID `20261223T044243`.
- Backup metadata, base data archive, and WAL objects were independently listed in Garage.
- Separate Cluster `postgres-restore-test` restored successfully and reached healthy 1/1.
- PostgreSQL version, database list, application table names, and exact rows/timestamps in `ha_lab_test` and `ha_failover_test` matched the source.
- One-time ScheduledBackup execution completed successfully; the temporary schedule was deleted afterward, so no recurring ScheduledBackup is currently installed.
- PITR passed at `2026-12-23T12:11:45Z` using before/after marker validation. Measured RPO/RTO and independent off-Mac DR remain unverified; Garage remains on the same Mac.

## HA-01 — Worker 1 outage and recovery

**Result: PASS**

### Objective

Validate how the CNPG cluster responds when a worker hosting a PostgreSQL replica becomes unavailable, confirm that the primary remains writable, and verify that the returning worker's PostgreSQL instance rejoins as a replica.

### State before the test

The three-instance cluster was healthy:

| Instance | Node | Role before outage |
|---|---|---|
| `postgres-ha-1` | `k3s-worker1` | Replica |
| `postgres-ha-2` | `k3s-worker2` | Primary |
| `postgres-ha-3` | `k3s-worker3` | Replica |

The cluster reported 3/3 Ready. The primary's read/write Service was `postgres-ha-rw`.

### Procedure and observed behavior

1. The `k3s-worker1` VM was intentionally powered off.
2. Kubernetes reported worker1 as `NotReady`.
3. The PostgreSQL Pod `postgres-ha-1` remained in `Terminating` while its node was unavailable.
4. CloudNativePG continued with `postgres-ha-2` as the primary on worker2; `postgres-ha-3` remained a replica.
5. The read/write Service endpoint was observed at `10.42.2.4:5432`, matching the primary Pod `postgres-ha-2`.
6. A test write was executed against the primary over TCP using the application password from Kubernetes Secret `postgres-ha-app`. The first local-socket attempt encountered PostgreSQL peer authentication; a subsequent TCP attempt initially had a shell-quoting issue. The corrected heredoc-based SQL command succeeded.
7. The test table `ha_failover_test` was created if absent and a row was inserted.

Successful SQL result:

```text
CREATE TABLE
INSERT 0 1

 id | test_name         | created_at
----+-------------------+-------------------------------
  1 | worker1-down-test | 2026-12-22 01:30:12.582563+00
(1 row)
```

8. Worker1 was powered back on. SSH connectivity returned and the `k3s-agent` service was active.
9. Kubernetes reported all four nodes Ready again.
10. CloudNativePG recreated/recovered `postgres-ha-1` on worker1 as a replica. The cluster returned to 3/3 Ready, with `postgres-ha-2` remaining primary.

### Post-recovery verification

Observed PostgreSQL Pod placement and state:

| Pod | Node | Role | Status |
|---|---|---|---|
| `postgres-ha-1` | `k3s-worker1` | Replica | Running, Ready 1/1 |
| `postgres-ha-2` | `k3s-worker2` | Primary | Running, Ready 1/1 |
| `postgres-ha-3` | `k3s-worker3` | Replica | Running, Ready 1/1 |

The primary's `pg_stat_replication` query showed both replicas in `streaming` state with asynchronous replication:

```text
 application_name | client_addr | state     | sync_state | sent_lsn   | write_lsn  | flush_lsn  | replay_lsn
------------------+-------------+-----------+------------+------------+------------+------------+------------
 postgres-ha-3    | 10.42.4.6   | streaming | async      | 0/0F000118 | 0/0F000118 | 0/0F000118 | 0/0F000118
 postgres-ha-1    | 10.42.1.6   | streaming | async      | 0/0F000118 | 0/0F000118 | 0/0F000118 | 0/0F000118
```

The matching LSN values were observed at query time and confirmed that both replicas had caught up to the primary at that point.

### Conclusion

The worker1 outage and recovery exercise passed:

- Kubernetes detected the unavailable worker.
- The primary on worker2 remained active.
- The read/write Service pointed to the primary.
- A test write succeeded while worker1 was down.
- Worker1 returned and its PostgreSQL instance rejoined as a replica.
- The cluster returned to 3/3 Ready with both replicas streaming.

**This was a replica-worker outage test, not a primary-worker outage test.** The test did not establish a measured RTO; no precise outage-to-recovery duration was captured.

## Important limitations and interpretation

1. **Asynchronous replication:** `sync_state=async` means a commit acknowledged by the primary is not guaranteed to have reached a standby at the instant of a sudden primary failure. Zero RPO has not been demonstrated.
2. **Node-local storage:** each instance uses a 5 GiB `local-path` PVC. A Pod restart with its original volume is not equivalent to moving that data to another worker. Worker-loss behavior must be interpreted separately from Pod deletion/recreation.
3. **Single physical failure domain:** all four VMs are hosted on one Mac. A Mac, host OS, or host-storage failure takes down the entire lab.
4. **Independent DR not proven:** local Garage backup/restore and PITR passed, but Garage shares the Mac failure domain. No off-Mac destination or independent restore has been tested.
5. **No measured RTO:** the test established recovery behavior but did not collect timestamps adequate to calculate a defensible RTO.

## Test execution tracker

| Test | Scenario | Status |
|---|---|---|
| HA-01 | Worker1 outage while hosting a replica; primary remains writable; worker recovery and replica rejoin | **PASS** |
| HA-02 | Outage of the worker hosting the primary at test time | **NOT RUN** |
| HA-03 | Controlled primary switchover from worker2 to worker3 | **PASS** |
| HA-04 | New client reconnection and temporary read/write transaction through `postgres-ha-rw` | **PASS** |
| OP-HA-01 | Two CNPG operator replicas, hard hostname anti-affinity, controlled leader-pod deletion and leader-election recovery | **PASS** |
| BAK-01 | Manual physical backup completed and objects independently listed | **PASS** |
| SCH-01 | One-time ScheduledBackup execution | **PASS** — completed Backup ID `20261223T115801`; temporary schedule deleted; no recurring schedule remains |
| WAL-01 | Sustained WAL archival across a measured interval | **PARTIAL / NOT ACCEPTED** — selected objects exist; continuity not proven |
| PITR-01 | Isolated point-in-time recovery at `2026-12-23T12:11:45Z` | **PASS** — before-target marker present; after-target marker absent |
| RPO/RTO-01 | Measure data-loss window and recovery duration | **NOT RUN** |
| DR-01 | Independent off-Mac backup destination / failure domain | **NOT RUN** — Garage is on the same Mac |
| DR-02 | Restore to a separate cluster from the local Garage backup | **PASS** |
| DR-03 | Compare restored database and selected application data | **PASS** (client connectivity not tested) |

Do not infer that a test passed from a planned procedure or from results belonging to the earlier Multipass lab.

## HA-03 — Controlled primary switchover

**Result: PASS — controlled role transition, not an unplanned node failure.**

### Objective

Promote a healthy standby deliberately, confirm CNPG changes the primary role and read/write endpoint, and verify the former primary becomes a standby.

### Pre-test state

- Kubernetes nodes: 4/4 Ready.
- CNPG Cluster `postgres-ha`: healthy, 3/3 instances.
- Primary: `postgres-ha-2` on `k3s-worker2`.
- Standbys: `postgres-ha-1` on worker1 and `postgres-ha-3` on worker3.
- Both standbys were streaming asynchronously; sent/write/flush/replay LSNs were caught up at the captured baseline.
- WAL archiving was operating before the switchover.

### Promotion command

The Mac used the dedicated VMware kubeconfig. The kubeconfig points to the SSH-tunneled API endpoint at 127.0.0.1:16443; do not use the default Mac kubectl context, which is the separate kind cluster.

```bash
KCFG="$HOME/.kube/k3s-vmware.yaml"

kubectl cnpg promote postgres-ha postgres-ha-3 \
  -n postgres-db \
  --kubeconfig "$KCFG"
```

The CNPG plugin initially logged a transient unhealthy transition and then reported that `postgres-ha-3` would be promoted. This transient message was followed by a healthy cluster; it is recorded as transition behavior, not a failed final result.

### Observed result

- New primary: `postgres-ha-3` on worker3.
- Former primary `postgres-ha-2` and `postgres-ha-1` became asynchronous standbys.
- Timeline advanced from 2 to 3.
- Promotion time reported: `2026-12-23 05:35:54 +0000 UTC`.
- Current LSN at verification: `0/1600E8C0`.
- Both replicas caught up to the new primary at the sampled LSN.
- All three PostgreSQL Pods were 2/2 Running.
- `postgres-ha-2` recorded one restart during the transition; the cluster subsequently returned to healthy 3/3.

At the transition boundary, CNPG/Barman status briefly showed a timeline-history archive event. The subsequent Barman status reported WAL archiving OK and zero waiting. Selected timeline-3 WAL objects were later observed, but this test does not establish sustained archival continuity over a defined interval.

### Acceptance criteria

| Check | Result |
|---|---|
| Requested standby promoted | PASS |
| Timeline advanced 2 → 3 | PASS |
| Former primary returned as standby | PASS |
| Other standby remained/rejoined as standby | PASS |
| Cluster healthy 3/3 after transition | PASS |
| Both replicas caught up at sampled LSN | PASS |
| Unplanned worker outage tested | NO — separate HA-02 |

### Conclusion

The planned switchover passed. This demonstrates CNPG-managed role transition and replica reconfiguration. It does not prove automatic failover after an abrupt primary-worker loss, zero RPO, or physical HA.

## HA-04 — Client reconnection through the read/write Service

**Result: PASS — new connection and transactional write/read verified.**

Detailed reproducible procedure, secret-safe Pod manifest, permission fix, SQL checks, and troubleshooting are in [HA-04 client reconnection runbook](ha-04-client-reconnection-runbook.md).

### Observed result

| Field | Verified value |
|---|---|
| Service | `postgres-ha-rw` |
| Service ClusterIP / port | `10.43.83.40:5432` |
| EndpointSlice endpoint after promotion | `10.42.4.8` |
| Connected PostgreSQL server IP | `10.42.4.8` |
| `pg_is_in_recovery()` | `false` |
| Database / role | `app` / `app` |
| Password-file ownership / mode | UID 26, GID 102, mode 0600 |
| Temporary transaction | BEGIN, CREATE TEMP TABLE, INSERT 1, SELECT row, ROLLBACK |

The test used `PGHOST=postgres-ha-rw`, port 5432, database `app`, and the existing CNPG application Secret. The secret's `pgpass` entry matched host, port, database, and user. An initial attempt failed because the mounted/copied password file was not readable by the non-root PostgreSQL client. The final init-container copy corrected ownership to UID 26/GID 102 and mode 0600. No secret values were printed.

The SQL transaction created a temporary table, inserted and selected one row, then rolled back. It left no persistent table or row.

### Interpretation and boundary

This proves a **new** client connection after the switchover was routed through the RW Service to the promoted primary and could execute a transaction. It does not test whether an already-established TCP session survives promotion; such sessions should be expected to disconnect and application clients should reconnect with retry/backoff behavior.

#### Production architecture comparison

A production design should place Kubernetes workers and storage across independent failure domains, use storage with documented durability and recovery characteristics, define replication policy from explicit RPO/RTO requirements, and store verified backups outside the primary cluster's failure domain. Where site recovery is required, maintain a separate region or independent recovery environment and regularly test restoration.

The VMware lab is a learning environment. Its results are useful for understanding CNPG behavior but are not evidence of production-grade infrastructure HA or disaster recovery.


### PITR-01 — Point-in-time recovery — PASS (23 December 2026 UTC)

- Target: `2026-12-23T12:11:45Z`.
- Before-target marker `pitr-marker-20261223-1212utc` was present at `12:11:44.324934+00`.
- After-target marker `pitr-after-target-20261223` was committed at `12:13:19.591136+00` and was absent from the restored database.
- WAL `00000003000000000000001B` was archived; Garage object size was 16,638 bytes.
- New isolated Cluster `postgres-pitr-test` reached healthy 1/1; `pg_is_in_recovery()=f`.
- Final inventory: source `postgres-ha` 3/3 healthy; `postgres-restore-test` 1/1 healthy; `postgres-pitr-test` 1/1 healthy. All five 5 GiB PVCs were Bound.

The detailed procedure, actual output, interpretation, and safety/cleanup notes are in the backup/restore runbook. No cluster was deleted. Independent off-Mac DR remains NOT RUN.


### WAL-01 — Short-window WAL archiving check (23 December 2026 UTC)

**Result: PARTIAL / NOT ACCEPTED — forced WAL switch did not produce a confirmed archive during the observation.**

This short check was used to close the immediate validation session; it is not a substitute for the originally planned 30-minute continuity observation.

#### Baseline and second sample

The same primary, `postgres-ha-3`, was current at both samples. Cluster health remained 3/3.

| Metric | Baseline | Second sample |
|---|---:|---:|
| Capture time (UTC) | 12:24:31.425320 | 12:26:50.997521 |
| `archived_count` | 9 | 9 |
| `last_archived_wal` | `00000003000000000000001C` | `00000003000000000000001C` |
| `last_archived_time` | 12:18:20.725751 | 12:18:20.725751 |
| `failed_count` | 1 | 1 |
| `last_failed_wal` | `00000003.history` | `00000003.history` |

#### Forced WAL switch and final sample

Command executed on the current primary:

```sql
SELECT pg_switch_wal();
```

Actual result:

```text
 pg_switch_wal
---------------
 0/1D000000
(1 row)
```

The final archiver sample at 12:30:04.700083 UTC still reported:

```text
 archived_count |    last_archived_wal     |      last_archived_time       | failed_count | last_failed_wal
----------------+--------------------------+-------------------------------+--------------+------------------
              9 | 00000003000000000000001C | 2026-12-23 12:18:20.725751+00 |            1 | 00000003.history
(1 row)
```

#### Interpretation

- The PostgreSQL WAL segment switch command succeeded and returned LSN `0/1D000000`.
- The archiver statistics did not advance in the subsequent sample. No successful archive of the newly switched segment was confirmed by `pg_stat_archiver`.
- The failure counter did not increase; the previously recorded failure remains `00000003.history` at 05:35:53.772193 UTC.
- The source cluster remained healthy 3/3 and the primary remained `postgres-ha-3`.
- This evidence does not establish that the switched WAL reached Garage. Do not infer successful upload from the WAL switch result alone.

#### Conclusion and follow-up

The short-window check is **not accepted as a WAL archival progress pass**. The result is inconclusive about the cause; archive/plugin logs and Garage object listing for the newly switched segment would be needed to diagnose it. Sustained WAL continuity, recovery-window coverage, RPO, and RTO remain unproven. Keep WAL-01 **PARTIAL / NOT ACCEPTED** and RPO/RTO-01 **NOT RUN**. No cleanup or cluster changes were performed as part of this check.

## OP-HA-01 — CNPG operator high availability and leader failover

**Result: PASS — two replicas scheduled on separate nodes; controlled leader deletion triggered lease handover and replacement.**

### Objective

Verify that the CNPG operator runs with two replicas, uses leader election, schedules replicas on different Kubernetes nodes, and recovers leadership when the active operator Pod is deliberately deleted. Confirm the database clusters remain healthy.

### Preconditions and safety

- VMware kubeconfig selected explicitly: `$HOME/.kube/k3s-vmware.yaml`.
- Namespace: `cnpg-system`; Lease: `db9c8771.cnpg.io`.
- Deployment had two ready replicas and both Pods were healthy before the test.
- The active Lease holder was checked before deletion. The guarded command below deletes only the expected current leader Pod; it does not delete a PostgreSQL Pod, PVC, or database cluster.
- This was an operator-process interruption only. It was not a K3s server, worker-node, PostgreSQL-primary, or storage failure test.

### Configuration verified before failover

- Deployment `cnpg-controller-manager`: 2/2 Ready.
- Two operator Pods were on `k3s-worker1` and `k3s-worker2`.
- Webhook EndpointSlice had both operator Pod IPs.
- Leader election was enabled; the Lease was renewing.
- Required pod anti-affinity used topology key `kubernetes.io/hostname` and selector `app.kubernetes.io/name=cloudnative-pg`.
- Both PostgreSQL source and recovery clusters were healthy before the interruption.

### Exact failure command

The current holder was first read and compared with the expected Pod name. Deletion proceeded only if the Lease holder identity began with that Pod name:

```bash
KCFG="$HOME/.kube/k3s-vmware.yaml"
NS="cnpg-system"
LEADER="cnpg-controller-manager-84db77468c-plgrl"

HOLDER=$(kubectl --kubeconfig="$KCFG" get lease db9c8771.cnpg.io \
  -n "$NS" -o jsonpath='{.spec.holderIdentity}')

echo "Current Lease holder: $HOLDER"

case "$HOLDER" in
  "${LEADER}_"*)
    echo "Deleting confirmed operator leader: $LEADER"
    kubectl --kubeconfig="$KCFG" delete pod "$LEADER" -n "$NS"
    ;;
  *)
    echo "ABORT: Expected leader does not match current Lease holder."
    exit 1
    ;;
esac
```

### Expected behavior

- The surviving operator replica acquires the Lease after the previous leader stops renewing it.
- Lease holder identity changes and `leaseTransitions` increments.
- The Deployment creates a replacement Pod.
- Two operator replicas return to Ready on distinct nodes.
- The PostgreSQL clusters remain healthy.

### Actual command output — guarded deletion

```text
Current Lease holder: cnpg-controller-manager-84db77468c-plgrl_c86760eb-819c-4a80-ace0-10c6d2317811
Deleting confirmed operator leader: cnpg-controller-manager-84db77468c-plgrl
pod "cnpg-controller-manager-84db77468c-plgrl" deleted from cnpg-system namespace
```

### Exact verification command

```bash
echo "===== OPERATOR DEPLOYMENT ====="
kubectl --kubeconfig="$KCFG" get deployment cnpg-controller-manager \
  -n "$NS"

echo
echo "===== OPERATOR PODS ====="
kubectl --kubeconfig="$KCFG" get pods -n "$NS" -o wide

echo
echo "===== LEADER LEASE ====="
kubectl --kubeconfig="$KCFG" get lease db9c8771.cnpg.io \
  -n "$NS" -o yaml

echo
echo "===== DATABASE CLUSTERS ====="
kubectl --kubeconfig="$KCFG" get clusters -A
```

### Actual verification output

```text
===== OPERATOR DEPLOYMENT =====
NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
cnpg-controller-manager   2/2     2            2           40h

===== OPERATOR PODS =====
NAME                                       READY   STATUS    RESTARTS   AGE    IP           NODE
barman-cloud-5699545794-brp5t              1/1     Running   0          8h     10.42.2.6    k3s-worker2
cnpg-controller-manager-84db77468c-rj78f   1/1     Running   0          4m9s   10.42.1.18   k3s-worker1
cnpg-controller-manager-84db77468c-zvncx   1/1     Running   0          30s    10.42.0.13   master

===== LEADER LEASE =====
spec:
  acquireTime: "2026-12-23T12:39:46.208919Z"
  holderIdentity: cnpg-controller-manager-84db77468c-rj78f_f5abdc55-e0f1-4ec5-b451-0a08c0437902
  leaseDurationSeconds: 15
  leaseTransitions: 2
  renewTime: "2026-12-23T12:40:12.542020Z"

===== DATABASE CLUSTERS =====
NAMESPACE     NAME                    AGE     INSTANCES   READY   STATUS                     PRIMARY
postgres-db   postgres-ha             40h     3           3       Cluster in healthy state   postgres-ha-3
postgres-db   postgres-pitr-test      24m     1           1       Cluster in healthy state   postgres-pitr-test-1
postgres-db   postgres-restore-test   7h43m   1           1       Cluster in healthy state   postgres-restore-test-1
```

### Interpretation

- The original leader Pod `...plgrl` was deleted after its Lease identity was confirmed.
- The surviving operator `...rj78f` on worker1 became Lease holder.
- `leaseTransitions` increased to 2, confirming leadership changed from the prior holder.
- The Deployment recreated the second replica as `...zvncx` on `master`.
- The two operator replicas ended on different nodes (`k3s-worker1` and `master`), satisfying the configured hard hostname anti-affinity.
- The source database cluster remained healthy at 3/3; both isolated recovery clusters remained healthy at 1/1.
- The Barman Cloud plugin Pod remained running on worker2.

### Cleanup / rollback

No cleanup was required. The Deployment controller recreated the deleted operator Pod and restored 2/2 Ready. No database Pods, PVCs, Secrets, or cluster resources were changed. The two-replica configuration and anti-affinity remain enabled.

### Result and limitations

**PASS.** This validates CNPG operator replica scheduling and leader-election recovery for deletion of the active operator Pod. It does not prove resilience to loss of the Kubernetes API server, loss of the K3s server, multiple node failures, or physical-host failure. The operator replicas and all VMs still share one physical Mac failure domain. K3s remains a single-server SQLite-backed cluster; control-plane HA is a separate planned exercise.



---

## K3s control-plane migration — SQLite to three-member embedded etcd (24 December 2026 UTC)

**Result: CORE MIGRATION PASS.** This is the detailed execution record for the K3s control-plane work. It does not replace the PostgreSQL HA/DR test results above.

### Topology as tested

| Node | IP | Role |
|---|---|---|
| master | 172.16.204.133 | K3s server / etcd voter |
| k3s-server2 | 172.16.204.137 | K3s server / etcd voter |
| k3s-server3 | 172.16.204.138 | K3s server / etcd voter |
| k3s-worker1 | 172.16.204.134 | K3s agent |
| k3s-worker2 | 172.16.204.135 | K3s agent |
| k3s-worker3 | 172.16.204.136 | K3s agent |
| k3s-api-lb | 172.16.204.140 | HAProxy TCP load balancer |

All VMs are hosted by the same Intel Mac / VMware Fusion environment.

### Pre-migration preservation

- Archive: `~/K3s-Lab-Preservation-20261224/k3s-sqlite-pre-etcd-20261224.tar.gz`.
- SHA-256: `d0e75ec1b9e7cbae47f1a9be75c8da11c304ab360b47d33183029c4019c33693`.
- Archive listing and checksum passed.
- Master config backup: `/etc/rancher/k3s/config.yaml.pre-etcd`.
- The archive is integrity-checked but has not been restored in a recovery drill.

### Conversion and server membership

The existing K3s master was converted using the K3s embedded-etcd initialization path with `cluster-init: true`. The original cluster was retained; this was not a clean cluster rebuild. Server2 and server3 joined the existing cluster using the same K3s version and securely stored server token. Both were observed as learners during join, applied the etcd snapshot, and became voting members.

K3s version on all three servers: `v1.37.4+k3s1`.

### Kubernetes / application checks

- All six Kubernetes nodes reported Ready.
- Direct API `/readyz` checks against .133, .137 and .138 returned `ok`.
- CNPG `postgres-db/postgres-ha` remained healthy 3/3; latest primary observed during migration validation was `postgres-ha-2`.
- Existing worker agents and PostgreSQL volumes were preserved; no database rebuild or restore was performed.

### Direct etcd test evidence

etcdctl 3.7.4 was used with verified binary checksum and K3s CA/client TLS credentials. TLS verification was not bypassed.

| Endpoint | Member ID | Leader | Learner | Term | Raft index | Applied index |
|---|---|---:|---:|---:|---:|---:|
| .133 | `6776bd806704ee4` | yes | no | 2 | 6941 | 6941 |
| .137 | `8c6d4a03db18f25a` | no | no | 2 | 6941 | 6941 |
| .138 | `4afcb81df6b8a9e1` | no | no | 2 | 6941 | 6941 |

All three endpoint health checks succeeded, including committed proposals. Three voting members imply a majority quorum of two. This was a healthy-state membership and health test, not an injected outage test.

### HAProxy endpoint test

HAProxy 3.2.25 on .140 was configured with TCP round-robin backends .133:6443, .137:6443, and .138:6443. Config validation passed and service returned to active after reload. TCP checks to all three backends succeeded. An authenticated one-off kubectl command through `https://172.16.204.140:6443` returned all six Kubernetes nodes Ready. Existing kubeconfig was not changed.

Reload journal recorded a 111 ms traffic-processing stall / blocked stream on old worker PID 3767. The old worker stopped its proxy and exited code 0; new worker PID 6292 remained and systemd reported active. Record as a transient reload warning; no persistent outage was demonstrated. HAProxy remains a single VM and single point of failure; no Keepalived/VIP failover is implemented.

### etcd snapshot schedule and file verification

On all three servers, `k3s server --help` confirmed the same defaults, with no snapshot overrides found in `/etc/rancher/k3s/config.yaml`:

- Automatic snapshots enabled (disable flag default false).
- Cron schedule: `0 */12 * * *` (00:00 and 12:00 UTC).
- Reconcile interval: 10 minutes.
- Retention: five local snapshots per server.
- Default directory: `/var/lib/rancher/k3s/server/db/snapshots` (using the default data directory).
- All three server clocks were UTC, NTP active and synchronized.

Observed snapshots created at the 12:00 UTC schedule:

| Server | Snapshot | Size | Created UTC |
|---|---|---:|---|
| .133 | `etcd-snapshot-master-1798113604` | 8,966,176 bytes | 12:00:04 |
| .137 | `etcd-snapshot-k3s-server2-1798113600` | 8,921,120 bytes | 12:00:00 |
| .138 | `etcd-snapshot-k3s-server3-1798113605` | 8,925,216 bytes | 12:00:05 |

A first wildcard check failed because the non-root SSH shell expanded the glob before sudo; the corrected root-context `find -exec` check succeeded. `file` identified all three as BoltDB databases. SHA-256:

| Server | SHA-256 |
|---|---|
| .133 | `f3f363d2ae86ff4b9b3c6d7a0aef6acc3ade2349fd7ce5697bbe0182bb1b6ab5` |
| .137 | `b184f172e6f397ca974e0a5841bcedd4ace4e1ad11a7f9691e6d68dc7ad0bcb0` |
| .138 | `0f97b817f185e5730715df2fd76afd5fccbab5c23f8482550982e94108f63dfb` |

The checks prove file identification and fingerprinting only. They do not prove snapshot semantic consistency or restore success. The snapshots have not yet been confirmed copied to Mac preservation storage; the copy command was supplied, but its result is pending.

### K3s test tracker

| Test ID | Test | Result |
|---|---|---|
| K3S-MIG-01 | SQLite pre-migration archive checksum and archive listing | PASS — restore not tested |
| K3S-MIG-02 | Existing SQLite cluster converted to embedded etcd | PASS |
| K3S-MIG-03 | Server2 joined as etcd voter | PASS |
| K3S-MIG-04 | Server3 joined as etcd voter | PASS |
| K3S-API-01 | Six Kubernetes nodes Ready; direct API readiness on all three servers | PASS |
| K3S-ETCD-01 | Three voting members / no learners in sampled membership | PASS |
| K3S-ETCD-02 | Three endpoint health checks and committed proposals | PASS |
| K3S-ETCD-03 | Sampled Raft term/index/applied index agree | PASS |
| K3S-LB-01 | HAProxy config check, backend TCP checks, authenticated kubectl via .140 | PASS with transient reload warning |
| K3S-SNAP-01 | Automatic snapshot defaults and schedule verified on all servers | PASS |
| K3S-SNAP-02 | One local snapshot per server listed; BoltDB identification and SHA-256 | PASS — file-level only |
| K3S-SNAP-03 | Snapshot copied to Mac and checksum compared | PENDING |
| K3S-RESTORE-01 | Isolated embedded-etcd snapshot restore | NOT RUN |
| K3S-QUORUM-01 | Graceful one-voter outage; two-member quorum, API and CNPG availability; server3 recovery | PASS |
| K3S-QUORUM-02 | Two-voter loss / no-quorum boundary | NOT RUN — intentionally not tested on the live cluster |
| K3S-LB-02 | HAProxy VM outage and redundant endpoint failover | NOT RUN |

### Outstanding safety gates

1. Complete and verify the snapshot copies to the Mac preservation folder.
2. Review the exact K3s v1.37.4 restore procedure and run it only in an isolated recovery environment.
3. Do not restore over the live cluster or delete any existing etcd/SQLite backup.
4. Any additional server stop/failure injection requires an explicit test plan and user approval; do not test two-voter loss on the live cluster.
5. Record that all VMs, Garage, and Mac preservation storage share one physical host failure domain.



---

## K3S-QUORUM-01 — One-server outage and automatic recovery (24 December 2026 UTC)

**Result: PASS — one of three embedded-etcd voters was powered off; the two surviving voters retained quorum and continued committing proposals. Kubernetes API access and the three-instance CNPG PostgreSQL cluster remained available. The powered-off server was then started and automatically rejoined; all three etcd endpoints passed health checks.**

### Objective and topology

Validate the failure tolerance of the three-member K3s embedded-etcd control plane by taking one server offline while preserving the other two voters, Kubernetes API availability, and PostgreSQL workload health. Then restore the failed server without rebuilding the cluster or resetting its etcd state.

| Node | Address | Role |
|---|---|---|
| master | 172.16.204.133 | K3s server / etcd voter |
| k3s-server2 | 172.16.204.137 | K3s server / etcd voter |
| k3s-server3 | 172.16.204.138 | K3s server / etcd voter |
| k3s-worker1 | 172.16.204.134 | K3s worker |
| k3s-worker2 | 172.16.204.135 | K3s worker |
| k3s-worker3 | 172.16.204.136 | K3s worker |
| k3s-api-lb | 172.16.204.140 | HAProxy TCP load balancer |

All VMs run on one Intel Mac under VMware Fusion. This is VM-level failure testing within one physical-host failure domain.

### Preconditions

- Three etcd members had already joined as voting members; the baseline membership showed all three with `IS LEARNER=false`.
- Before the outage, all three etcd endpoints had passed health checks and committed proposals.
- All six Kubernetes nodes were Ready.
- CNPG `postgres-db/postgres-ha` was Healthy with 3/3 instances; primary was `postgres-ha-2`.
- The etcdctl 3.7.4 binary and TLS client credentials were available on master. TLS verification was enabled; no insecure TLS flags were used.

### Failure injection — graceful server3 power-off

Server3 was gracefully powered off from the Mac using VMware Fusion's `vmrun`:

```bash
"/Applications/VMware Fusion.app/Contents/Public/vmrun" \
  -T fusion stop \
  "$HOME/Virtual Machines.localized/Server3.vmwarevm/Server3.vmx" \
  soft
```

The VMware running-VM inventory no longer listed Server3. Kubernetes subsequently reported `k3s-server3` as `NotReady`; the other five nodes remained Ready.

### Direct etcd quorum evidence while server3 was offline

The membership query through the surviving cluster returned all three configured voting members (none was a learner). The offline server remained in membership; its `started` membership-table field is not by itself proof that its endpoint was reachable during the outage.

Observed member IDs:

| Member | ID | Learner |
|---|---|---:|
| master (.133) | `6776bd806704ee4` | false |
| k3s-server2 (.137) | `8c6d4a03db18f25a` | false |
| k3s-server3 (.138) | `4afcb81df6b8a9e1` | false |

The live health command intentionally targeted only the two surviving endpoints:

```bash
sudo -n /tmp/etcdctl-3.7.4/etcdctl \
  --endpoints=https://127.0.0.1:2379,https://172.16.204.137:2379 \
  --cacert=/var/lib/rancher/k3s/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/k3s/server/tls/etcd/client.crt \
  --key=/var/lib/rancher/k3s/server/tls/etcd/client.key \
  endpoint health
```

Actual output:

```text
https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 16.363872ms
https://172.16.204.137:2379 is healthy: successfully committed proposal: took = 20.485ms
```

Both surviving members successfully committed proposals. With three voting members, quorum is two; therefore the cluster retained quorum with server3 offline.

### Kubernetes API and PostgreSQL availability during outage

Direct API readiness checks against the two surviving servers both returned `ok`:

```text
===== MASTER API READY =====
ok
===== SERVER2 API READY =====
ok
```

Kubernetes node state during the outage:

| Node | State during outage |
|---|---|
| master (.133) | Ready |
| k3s-server2 (.137) | Ready |
| k3s-server3 (.138) | NotReady |
| k3s-worker1 (.134) | Ready |
| k3s-worker2 (.135) | Ready |
| k3s-worker3 (.136) | Ready |

CNPG state during the outage:

```text
NAME          AGE     INSTANCES   READY   STATUS                     PRIMARY
postgres-ha   2d18h   3           3       Cluster in healthy state   postgres-ha-2
```

All three PostgreSQL Pods remained Running and Ready with zero restarts:

| Pod | Ready | Status | Restarts | Node |
|---|---:|---|---:|---|
| postgres-ha-1 | 2/2 | Running | 0 | k3s-worker1 |
| postgres-ha-2 | 2/2 | Running | 0 | k3s-worker2 |
| postgres-ha-3 | 2/2 | Running | 0 | k3s-worker3 |

This test did not cause a PostgreSQL primary failover; the primary remained `postgres-ha-2`.

### Recovery — server3 powered back on

Server3 was powered on from the Mac:

```bash
"/Applications/VMware Fusion.app/Contents/Public/vmrun" \
  -T fusion start \
  "$HOME/Virtual Machines.localized/Server3.vmwarevm/Server3.vmx"
```

An immediate Kubernetes sample still showed server3 as NotReady while the guest and K3s were starting. No K3s service restart, etcd reset, member removal, rejoin command, or cluster rebuild was performed.

SSH to server3 was not available from the Mac during diagnosis (`Permission denied (publickey,password)`), so no remote guest journal output was collected. Recovery was verified from master through Kubernetes and direct etcd health checks.

Subsequent VMware inventory showed seven running VMs, including Server3. Kubernetes returned to six of six nodes Ready:

| Node | Address | Final state |
|---|---|---|
| master | .133 | Ready |
| k3s-server2 | .137 | Ready |
| k3s-server3 | .138 | Ready |
| k3s-worker1 | .134 | Ready |
| k3s-worker2 | .135 | Ready |
| k3s-worker3 | .136 | Ready |

CNPG remained Healthy 3/3 with primary `postgres-ha-2`.

Final direct etcd endpoint health command targeted all three server endpoints:

```bash
sudo -n /tmp/etcdctl-3.7.4/etcdctl \
  --endpoints=https://172.16.204.133:2379,https://172.16.204.137:2379,https://172.16.204.138:2379 \
  --cacert=/var/lib/rancher/k3s/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/k3s/server/tls/etcd/client.crt \
  --key=/var/lib/rancher/k3s/server/tls/etcd/client.key \
  endpoint health
```

Actual final output:

```text
https://172.16.204.133:2379 is healthy: successfully committed proposal: took = 16.276788ms
https://172.16.204.138:2379 is healthy: successfully committed proposal: took = 16.949512ms
https://172.16.204.137:2379 is healthy: successfully committed proposal: took = 17.149963ms
```

All three endpoints successfully committed proposals after recovery.

### Test result

| Acceptance check | Result |
|---|---|
| Three voting etcd members present before failure | PASS |
| One server powered off gracefully | PASS |
| Two surviving etcd voters retained quorum | PASS |
| Both surviving endpoints committed proposals | PASS |
| Master and server2 API `/readyz` returned `ok` | PASS |
| Five remaining Kubernetes nodes stayed Ready | PASS |
| CNPG remained Healthy 3/3; PostgreSQL Pods stayed Running | PASS |
| Server3 powered back on without reset or rebuild | PASS |
| All six Kubernetes nodes returned to Ready | PASS |
| All three etcd endpoints healthy after recovery | PASS |

**Overall: PASS.**

### Interpretation and boundaries

This validates one-server failure tolerance and automatic recovery of the three-member embedded-etcd cluster in this VMware lab. It demonstrates that two of three voting members can maintain quorum and commit proposals while one member is unavailable.

It does **not** demonstrate:
- Tolerance of two simultaneous etcd-server failures; a three-voter cluster requires two members for quorum.
- Physical-host, Mac, VMware datastore, or shared-network failure tolerance; all VMs share one physical host.
- HAProxy redundancy or failover; HAProxy remains one VM.
- Independent storage HA, off-host backup, or disaster recovery.
- A snapshot restore; the SQLite pre-migration archive and etcd snapshots have not been restore-tested in this exercise.

No cleanup was required. Server3 is back in service, all six Kubernetes nodes are Ready, all three etcd endpoints are healthy, and CNPG remains Healthy 3/3.

