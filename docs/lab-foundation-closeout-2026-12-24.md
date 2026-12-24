# Lab Foundation Closeout — VMware K3s, CloudNativePG, PostgreSQL HA/DR

**Closeout date:** 24 December 2026 UTC  
**Status:** **FOUNDATION PHASE CLOSED — baseline infrastructure and the documented foundation tests are complete.** This is a milestone closeout, not a claim that every HA, storage, backup-continuity, or disaster-recovery objective is complete.  
**Repository:** [Devops_DatabBaseCnpgPostGresHALab](https://github.com/sandeshlamsal/Devops_DatabBaseCnpgPostGresHALab)

## 1. Executive summary

This lab began as a local Kubernetes/PostgreSQL infrastructure exercise on Multipass and evolved to VMware Fusion to provide more explicit control over VM resources, virtual disks, networking, and failure injection.

The foundation now includes:

- A six-node K3s cluster with **three server/embedded-etcd voting members** and **three workers**.
- CloudNativePG (CNPG) operator high availability with two operator replicas and leader election.
- A three-instance PostgreSQL 19.0 cluster managed by CNPG.
- A Garage S3-compatible object store and Barman Cloud integration for physical backup and WAL archive exercises.
- Verified PostgreSQL backup, isolated restore, selected-data comparison, and one tested point-in-time recovery.
- Verified PostgreSQL worker-replica failure/recovery, controlled switchover, new-client reconnection, operator leader recovery, and K3s one-server etcd quorum outage/recovery.

The foundation phase is closed because the core platform has been built, migrated, and exercised with repeatable evidence. The remaining items are explicitly recorded as follow-on work rather than being represented as completed capabilities.

## 2. Current lab architecture

### Physical host and hypervisor

- One Intel MacBook Pro host.
- macOS 15.8.1 (host version recorded during lab setup).
- 12 logical CPUs and 32 GiB RAM.
- VMware Fusion; all guest VMs share this one physical host and its underlying storage/network failure domains.
- The lab also runs a local Docker-based Garage service on the Mac.

### VMware VM inventory

| VM / Kubernetes node | Address | Role | State at closeout |
|---|---:|---|---|
| master | 172.16.204.133 | K3s server, embedded-etcd voter | Ready |
| k3s-worker1 | 172.16.204.134 | K3s worker | Ready |
| k3s-worker2 | 172.16.204.135 | K3s worker | Ready |
| k3s-worker3 | 172.16.204.136 | K3s worker | Ready |
| k3s-server2 | 172.16.204.137 | K3s server, embedded-etcd voter | Ready |
| k3s-server3 | 172.16.204.138 | K3s server, embedded-etcd voter | Ready |
| k3s-api-lb | 172.16.204.140 | HAProxy TCP load balancer for Kubernetes API | Running |

Kubernetes nodes: **6/6 Ready** at the final recorded check. VMware inventory showed **7 VMs running**.

### Kubernetes platform

- Ubuntu Server 26.04.1 LTS guests.
- K3s v1.37.4+k3s1.
- containerd 2.3.8-k3s1.
- Three K3s server nodes use embedded etcd; each is a voting member (not a learner).
- Three worker nodes host the PostgreSQL workload.
- HAProxy 3.2.25 is configured with TCP checks and backends on the three K3s API server addresses.
- The API load balancer is a single VM; no redundant HAProxy/VRRP pair is implemented.

### CloudNativePG and PostgreSQL

- CNPG operator image/version 1.31.0.
- Two operator replicas with leader election and node spreading/anti-affinity; OP-HA-01 leader recovery test passed.
- Source Cluster: namespace `postgres-db`, name `postgres-ha`.
- PostgreSQL 19.0, three instances, 5 GiB PVC per instance.
- Storage class: `local-path`; volumes are node-local RWO, not shared or independently replicated storage.
- PostgreSQL replication is asynchronous.
- Last verified cluster status: Healthy, 3/3 Ready.
- Primary at the final outage/recovery checks: `postgres-ha-2` on worker2. This is a point-in-time observation; always discover current primary and placement before a future test.
- Read/write, read-only, and read service endpoints are provided by CNPG.

### Backup and object storage

- Garage v2.6.0, single-node Docker service on the Mac.
- Garage S3 API endpoint used by CNPG: `http://172.16.204.1:3900`.
- CNPG ObjectStore: `postgres-db/garage-store`.
- Barman Cloud CNPG-I plugin v0.16.0.
- Garage replication factor: 1.
- Garage, the Kubernetes VMs, and the Mac preservation directory share one physical Mac failure domain. This is useful for learning backup mechanics, but it is not independent/off-site DR.
- Credentials are stored outside this document. No access keys, passwords, tokens, or decoded Secret data belong in repository documentation.

## 3. Platform migration and control-plane foundation

### SQLite to three-member embedded etcd

The original K3s server used SQLite. The lab preserved the existing cluster and migrated the control plane in place to embedded etcd rather than rebuilding Kubernetes or recreating the PostgreSQL workload.

Documented migration evidence includes:

- Pre-migration SQLite archive created, listed, and SHA-256 fingerprinted.
- Existing master configuration preserved before migration.
- Master initialized the embedded-etcd datastore.
- Server2 and server3 joined using the same K3s version and became voting members.
- Direct etcd membership/status evidence showed three members, all non-learners.
- Direct endpoint health checks showed committed proposals on all three endpoints.
- Existing Kubernetes resources and the CNPG PostgreSQL cluster remained in service.

The SQLite archive checksum was recorded as:

`d0e75ec1b9e7cbae47f1a9be75c8da11c304ab360b47d33183029c4019c33693`

The archive was not restore-tested. Do not describe the archive checksum/listing as proof of a successful SQLite restore.

### K3s automatic etcd snapshots

Observed K3s defaults on the servers:

- Schedule: `0 */12 * * *` (00:00 and 12:00 UTC).
- Retention: five snapshots per server.
- Default location: `/var/lib/rancher/k3s/server/db/snapshots`.

A snapshot was listed on each server, identified as BoltDB, and SHA-256 fingerprinted. This is file-level verification only. An isolated etcd snapshot restore has **not** been performed. Snapshot copy verification to Mac preservation storage remains pending in the test log.

## 4. Completed foundation tests

Only observed results are marked PASS. PASS means the documented test's acceptance criteria were met; it does not imply untested production properties.

| Test ID | Scenario | Result | What was demonstrated |
|---|---|---|---|
| HA-01 | Worker1 outage while hosting a PostgreSQL replica | **PASS** | Primary stayed active; worker/replica returned; CNPG recovered to 3/3. |
| HA-03 | Controlled PostgreSQL primary switchover | **PASS** | Promotion completed, timeline advanced from 2 to 3, replicas rejoined/caught up. |
| HA-04 | New client reconnect through CNPG RW service after switchover | **PASS** | New connection reached the active primary and completed a temporary write/read/rollback. Does not prove existing TCP session survival. |
| OP-HA-01 | CNPG operator leader-Pod deletion/recovery | **PASS** | Two operator replicas, leader election/Lease handover, replacement Pod, database clusters remained healthy. |
| BAK-01 | Manual physical backup to Garage | **PASS** | CNPG backup completed; metadata/base archive and WAL objects were inspected. |
| REST-01 | Restore to a separate CNPG cluster | **PASS** | Isolated restore cluster reached 1/1 healthy. |
| REST-02 | Compare source and restored database/data | **PASS** | Database/table inventory and selected exact rows/timestamps matched. |
| SCH-01 | One-time ScheduledBackup execution | **PASS** | Temporary schedule produced a completed Backup resource; schedule was removed afterward. No recurring schedule remains. |
| PITR-01 | Point-in-time recovery | **PASS** | Isolated PITR cluster recovered to `2026-12-23T12:11:45Z`; before-target marker was present and after-target marker absent. This proves the tested target only. |
| K3S-MIG-01..04 | SQLite preservation and three-server embedded-etcd migration/join | **PASS** | Archive/checksum and migration/join evidence recorded; archive restore not tested. |
| K3S-ETCD-01..03 | Three voting members, endpoint health, sampled Raft status | **PASS** | Three non-learner members and successful committed proposals observed. |
| K3S-API-01 | Kubernetes API readiness across three servers | **PASS** | Direct API readiness checks returned `ok` on the three-server control plane. |
| K3S-LB-01 | HAProxy configuration/backend/API path | **PASS with warning** | Config check, backend TCP checks, and authenticated kubectl through .140 passed; transient reload stall was recorded. HAProxy remains a single point of failure. |
| K3S-SNAP-01 | Automatic etcd snapshot defaults/schedule | **PASS** | Schedule, retention, and default path verified. |
| K3S-SNAP-02 | Snapshot listing, BoltDB identification, SHA-256 | **PASS — file-level only** | One snapshot per server fingerprinted; semantic validity/restore not proven. |
| K3S-QUORUM-01 | Graceful one-server outage and recovery | **PASS** | Server3 powered off; two voters committed proposals; surviving APIs returned `ok`; five nodes stayed Ready; CNPG stayed 3/3. Server3 powered on and automatically returned Ready; all three endpoints then passed health. |

### K3S-QUORUM-01 detailed result

During the outage:

- The three-member membership list remained present; all three entries were voting members (`IS LEARNER=false`).
- The health check deliberately targeted only the surviving master (.133) and server2 (.137).
- Both endpoints successfully committed proposals.
- Master and server2 Kubernetes API readiness checks returned `ok`.
- Server3 was NotReady; the other five Kubernetes nodes were Ready.
- CNPG `postgres-ha` remained Healthy 3/3, with primary `postgres-ha-2`.
- All three PostgreSQL Pods remained Running and Ready with zero restarts.

Recovery:

- Server3 was powered on through VMware Fusion.
- An immediate sample still showed NotReady while the guest/K3s were starting.
- No K3s service restart, etcd reset, member removal, rejoin command, or cluster rebuild was performed.
- Later VMware inventory showed Server3 running; Kubernetes reported all six nodes Ready.
- Final direct etcd health checks against .133, .137, and .138 all reported successful committed proposals.
- CNPG remained Healthy 3/3.

This proves one-of-three voter outage tolerance and automatic member recovery in this lab. It does not prove tolerance of two simultaneous server losses.

## 5. Current test status and explicit gaps

| Test / capability | Status at closeout | Boundary |
|---|---|---|
| HA-02 — outage of worker hosting the current PostgreSQL primary | **NOT RUN** | Separate disruptive database/storage recovery test; requires explicit approval and fresh prechecks. |
| APP-01 — persistent application-role/table authorization workflow | **NOT VERIFIED** | HA-04 used a temporary transaction; persistent app authorization is separate. |
| WAL-01 — sustained WAL continuity over a measured interval | **PARTIAL / NOT ACCEPTED** | Selected WAL objects were observed; continuous gap-free archive/recovery window is not established. |
| RPO/RTO measurements | **NOT RUN** | Do not claim numerical RPO/RTO; no defensible measurements captured. |
| Recurring ScheduledBackup | **NOT CONFIGURED** | Only a one-time schedule execution was tested; temporary ScheduledBackup was removed. |
| K3S-SNAP-03 — copy snapshots to preservation storage and compare checksums | **PENDING** | Snapshot copy/checksum comparison is not evidenced as complete. |
| K3S-RESTORE-01 — isolated etcd snapshot restore | **NOT RUN** | Do not restore over the live cluster. |
| K3S-QUORUM-02 — two-voter loss/no quorum | **NOT RUN — intentionally excluded** | Do not perform this destructive boundary test against the live cluster. |
| K3S-LB-02 — HAProxy VM outage/redundant API endpoint failover | **NOT RUN** | HAProxy is a single VM and single point of failure. |
| ST-HA-01 — independent storage HA | **NOT RUN** | PostgreSQL PVCs use node-local local-path storage. |
| DR-01 — independent off-Mac restore/recovery | **NOT RUN** | Garage and the cluster share the Mac failure domain; Garage replication factor is 1. |
| Existing PostgreSQL TCP session survival during failover | **NOT PROVEN** | HA-04 proves a new client connection only. |
| Two physical host / site / AZ failure tolerance | **NOT IMPLEMENTED / NOT TESTED** | All VMs run on one physical Mac. |

## 6. Foundation design decisions and lessons

1. **Separate server and worker roles.** Three K3s server/etcd VMs provide a voting control plane; three workers host CNPG PostgreSQL instances.
2. **Three voters, not two.** Three-member etcd has a quorum of two and can tolerate one member outage. Two simultaneous member losses remove quorum.
3. **Preserve state during datastore migration.** The existing SQLite-backed cluster was migrated rather than rebuilt; preservation evidence and remaining restore limitations are documented.
4. **Operator HA is not control-plane HA.** CNPG operator replicas/leader election were tested independently from K3s embedded-etcd quorum.
5. **Database HA is not storage HA.** CNPG has three PostgreSQL instances, but local-path volumes remain node-local.
6. **Backup success is not DR.** Manual backup, isolated restore, and one PITR target passed, but same-Mac Garage does not protect against Mac/host loss.
7. **Do not infer zero data loss.** PostgreSQL replication is asynchronous; WAL continuity and measured RPO/RTO remain outstanding.
8. **Keep evidence scoped.** A passing test proves only its defined scenario; new-client reconnection does not prove old TCP session survival, and file hashes do not prove restore validity.

## 7. Safety and operating rules carried forward

- Preserve the current healthy baseline; do not reset etcd, rebuild K3s, or delete PostgreSQL source PVCs as a shortcut.
- Before any disruptive test, re-check all nodes, etcd membership/health, CNPG status, current primary, replication state, PVC/PV mapping, backup freshness, host capacity, and console recovery access.
- One failure scenario at a time. Never combine control-plane, worker, database-primary, and storage failure injection.
- Obtain explicit approval for each destructive or downtime-causing action.
- Do not test two-voter loss on the live three-member cluster.
- Keep credentials, tokens, passwords, private keys, and decoded Secrets out of logs and documentation.
- Use the VMware-specific kubeconfig on the Mac; do not assume the default kubectl context targets this lab.
- Keep implemented lab facts separate from production recommendations.

## 8. Foundation closeout decision

**The foundation phase is closed as of 24 December 2026.** The lab has a functioning VMware-based K3s control plane with three embedded-etcd voters, three workers, CNPG operator HA, a healthy three-instance PostgreSQL cluster, a tested Garage/Barman backup path, isolated restore/PITR evidence, and a completed one-server etcd quorum outage/recovery test.

Closing the foundation phase does not close the larger HA/DR roadmap. The outstanding items in Section 5 remain explicitly open and should be handled as separate future workstreams with their own prechecks, approvals, runbooks, and test evidence.

No additional failure injection or infrastructure changes are required to close this foundation milestone. Preserve the current healthy cluster as the baseline.

## 9. Related documents

- [README and project navigation](../README.md)
- [VMware K3s + CNPG HA test log](vmware-k3s-ha-test-log.md)
- [Master HA/DR test plan](test-plan/master-ha-dr-test-plan.md)
- [Phase 0 baseline/capacity/data-protection checkpoint](phase-0-baseline-capacity-data-protection-checkpoint.md)
- [Garage/Barman Cloud backup and restore runbook](postgres-garage-barman-cloud-backup-restore-runbook.md)
- [Three-server K3s embedded-etcd migration plan](vmware-k3s-three-server-etcd-ha-plan.md)
- [Resource sizing snapshot](mac-vmware-docker-resource-sizing.md)
