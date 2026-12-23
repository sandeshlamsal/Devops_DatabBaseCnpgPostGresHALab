# VMware Fusion K3s Three-Server Embedded-etcd HA Plan

**Status: PLANNED — not yet implemented or tested.**  
**Last updated:** 2026-12-23 UTC  
**Scope:** Evolve the current VMware Fusion K3s lab from one SQLite-backed server to three K3s server nodes using embedded etcd, while preserving the existing three-worker CloudNativePG PostgreSQL deployment.

> This is a lab implementation plan, not a claim that the cluster currently has control-plane HA. The three server VMs will still share one physical Intel MacBook Pro and therefore one physical failure domain.

## 1. Objectives

1. Learn and demonstrate K3s control-plane HA using three K3s server nodes.
2. Use K3s-managed embedded etcd as the Kubernetes datastore, with three voting members and a majority quorum of two.
3. Tolerate one unavailable etcd member while the other two can maintain quorum.
4. Preserve the existing three PostgreSQL worker nodes and CloudNativePG cluster throughout the migration.
5. Establish safe, evidence-based backup, migration, validation, and rollback/recovery procedures.
6. Distinguish Kubernetes control-plane quorum from PostgreSQL replication and database backup/DR.

## 2. Verified baseline (2026-12-22)

### Host

| Resource | Observed value |
|---|---:|
| Physical host | Intel MacBook Pro |
| RAM | 32 GiB |
| Logical CPU | 12 |
| VMware Fusion running VMs | 4 |
| Host memory pressure | Initial inventory: 84% system-wide free-memory percentage; follow-up live capture: 77%; `top` showed ~3.75 GiB compressor footprint and ~20–23 MiB unused |
| Host storage | 932 GiB filesystem capacity; available space not re-measured in this update |

The macOS memory-pressure output is a point-in-time snapshot, not a capacity guarantee. Measure again while all VMs and PostgreSQL workloads are active.

### Current VMware VMs

VMware NAT network: `172.16.204.0/24`.

| Current VM / Kubernetes node | IP | Role | Current guest RAM | Current vCPU |
|---|---|---|---:|---:|
| Existing K3s server / `master` | `172.16.204.133` | K3s server, control plane | ~5.2 GiB | 2 |
| `k3s-worker1` | `172.16.204.134` | Worker / CNPG | ~5.2 GiB | 2 |
| `k3s-worker2` | `172.16.204.135` | Worker / CNPG | ~5.2 GiB | 2 |
| `k3s-worker3` | `172.16.204.136` | Worker / CNPG | ~5.2 GiB | 2 |

All four nodes were `Ready` when inspected. K3s version: `v1.37.4+k3s1`. Ubuntu: 26.04.1 LTS. Each VM has a 30 GB virtual disk and a 28 GiB guest root filesystem. The last inventory showed approximately 5.2 GiB RAM configured per guest. Across four VMs, this is 8 vCPU, approximately 20.8 GiB guest RAM, and 120 GB nominal virtual disk. The 8-vCPU allocation is about 67% of the host's 12 logical CPUs; guest RAM allocation is about 65% of the host's 32 GiB. Available host disk was not re-measured in this update.

### Follow-up live host / Docker capacity observation (22 December 2026, 23:14 CST)

A later read-only snapshot with four VMware VMs, Docker Desktop, Garage, three kind containers, the three-instance source database, and the one-instance restore cluster active is documented in [Mac, VMware, Docker, and K3s Resource Sizing Snapshot](mac-vmware-docker-resource-sizing.md). Key observations: Docker containers used ~1.91 GiB; Garage used ~21 MiB; Docker container CPU samples varied, with the kind control-plane the largest consumer; macOS CPU idle was ~85.8% in two samples; swap used was 3,230.25 MiB of 4,096 MiB (~78.9%); guest available RAM was 3.6–4.2 GiB and guest load averages were low. Because swap usage is substantial and no sustained swap trend or full Docker Linux VM memory figure was captured, the six-VM expansion remains gated. These figures are snapshots, not a sustained benchmark or additive host-memory accounting.

### Datastore

The server contains:

```text
/var/lib/rancher/k3s/server/db/state.db
```

This confirms the current single-server cluster uses the SQLite datastore. The target is K3s embedded etcd. Do not confuse this planned K3s datastore with the separate standalone etcd logical-quorum learning exercise documented elsewhere; that exercise must remain independent and must never be attached to the K3s datastore.

### CloudNativePG / PostgreSQL

At inventory time:

- CNPG cluster: `postgres-ha`, namespace `postgres-db`.
- Three instances, all Ready; cluster status healthy.
- Primary reported by CNPG: `postgres-ha-2`.
- Pods were placed on workers 1, 2, and 3 respectively.
- Existing PostgreSQL storage uses `local-path` PVCs (node-local storage).
- Replication has previously been observed as asynchronous.

Preserve the three workers and their PostgreSQL placement during the control-plane migration. Re-check the primary, replica state, PVCs, and replication immediately before and after each maintenance stage. Do not assume the primary remains `postgres-ha-2`.

A manual plugin-based physical backup (`20261223T044243`) completed and its metadata, data archive, and WAL objects were independently listed in Garage. A separate one-instance recovery Cluster (`postgres-restore-test`) became healthy, and the application rows/timestamps matched the source. This is verified backup-and-restore evidence, but Garage remains a single-node service on the same Mac (replication factor 1); it is not an independent backup failure domain. The first scheduled backup, PITR, and measured RPO/RTO remain pending.

## 3. Target topology

### Planned six-VM layout

| VM | Kubernetes role | vCPU | Initial RAM target | Notes |
|---|---|---:|---:|---|
| Existing server, `172.16.204.133` | K3s server 1 + etcd voter 1 | 2 | 3 GiB | Convert existing SQLite cluster only after backups and prechecks |
| New server 2 | K3s server 2 + etcd voter 2 | 2 | 2.5–3 GiB | New Ubuntu VM, unique stable IP and hostname |
| New server 3 | K3s server 3 + etcd voter 3 | 2 | 2.5–3 GiB | New Ubuntu VM, unique stable IP and hostname |
| Worker 1, `172.16.204.134` | K3s agent / CNPG | 2 | 3.5 GiB | Preserve node-local database storage |
| Worker 2, `172.16.204.135` | K3s agent / CNPG | 2 | 3.5 GiB | Preserve node-local database storage |
| Worker 3, `172.16.204.136` | K3s agent / CNPG | 2 | 3.5 GiB | Preserve node-local database storage |
| **Total** | **3 servers + 3 workers** | **12** | **~19–19.5 GiB** | Starting allocation; validate under workload |

The current four VMs each have approximately 5.2 GiB RAM. Do not leave all six VMs at that allocation: it would reserve roughly 31.2 GiB before macOS and VMware overhead on a 32 GiB host. Resize only after recording a healthy baseline and understanding VMware's shutdown requirements.

The 12-vCPU total is a virtual allocation across 12 logical host cores, not a guarantee of dedicated CPU capacity. Monitor CPU contention and memory pressure during PostgreSQL load and failure tests. Do not add a separate load-balancer VM until capacity is measured; a lightweight HAProxy endpoint may be introduced as a later design step.

### Control-plane quorum

- Voting members: 3 embedded-etcd members, one per K3s server.
- Required majority: 2.
- One member unavailable: quorum can remain.
- Two members unavailable: no majority; the cluster cannot commit etcd changes.
- A leader is one of the three voters, not an additional fourth member.

All three server VMs remain on the same physical Mac. This demonstrates multi-VM control-plane behavior but not host-level or site-level HA.

## 4. Migration guardrails

1. Do not start the SQLite-to-etcd conversion until K3s datastore backup and PostgreSQL recovery prerequisites are met.
2. Do not delete or overwrite the existing SQLite database as a migration shortcut.
3. Do not uninstall/reinstall K3s or reset the cluster without a reviewed recovery plan.
4. Keep the three existing worker nodes and CNPG data volumes intact.
5. Do not print or commit K3s tokens, kubeconfig credentials, Kubernetes Secret values, passwords, private keys, or certificates.
6. Record the actual K3s configuration and ensure settings required on all server nodes match. Never copy secrets into Git.
7. Do not taint the server nodes or change CNPG scheduling until system workloads and PostgreSQL placement have been checked.
8. Treat all destructive operations as explicit, separately reviewed steps. The inventory and planning stages are read-only.

## 5. Phased implementation plan

### Phase 0 — Baseline and preflight (next)

- [ ] Capture current K3s server configuration with secret values redacted.
- [ ] Confirm the exact K3s service arguments and datastore mode without exposing tokens.
- [ ] Record node labels, taints, pod placement, system workloads, StorageClasses, PVCs, and PVs.
- [ ] Record CNPG primary, replica status, replication mode, PVC bindings, and current database test evidence.
- [x] Capture an initial live host CPU/memory, Docker container, VMware process, and guest-resource snapshot with the four VMware VMs and current database workloads active; follow-up swap trend and sustained-load measurements remain pending.
- [ ] Confirm VMware snapshots/backups are available as an additional VM recovery aid (not a substitute for database backup).
- [ ] Confirm stable IP allocation and unique hostnames for the two new servers.

**Exit criteria:** a reviewed baseline, sufficient host headroom, and a documented recovery path before any change.

### Phase 1 — Prove PostgreSQL backup and recovery

- [ ] Configure an independent off-Mac backup destination, separate from the worker VM's local-path volumes and the Mac's physical failure domain.
- [x] Create and verify a PostgreSQL base backup (manual Barman Cloud backup completed; ID `20261223T044243`).
- [x] Verify WAL archiving and independently list WAL objects in Garage; sustained continuity monitoring remains pending.
- [x] Restore into a separate disposable recovery Cluster; `postgres-restore-test` reached healthy 1/1 and the application rows/timestamps matched the source.
- [ ] Verify the first scheduled backup execution reaches `completed`.
- [ ] Perform PITR and measure backup duration, WAL archive delay, restore duration, and observed RPO/RTO.
- [x] Document the asynchronous replication limitation: a commit acknowledged by the primary may not yet have reached a standby at failure time.

**Exit criteria:** a successful restore is demonstrated, and the backup destination is independent of the source Mac failure domain. The restore evidence is now present; the independent destination and scheduled/PITR measurements are still outstanding, so this phase remains partial.

### Phase 2 — Back up K3s and prepare the new server VMs

- [ ] Follow the K3s version-specific backup procedure for the current SQLite datastore, including the required server data and configuration.
- [ ] Securely preserve the K3s server token and required configuration outside Git.
- [ ] Verify that the backup is readable and document restore steps.
- [ ] Create two Ubuntu server VMs in VMware Fusion.
- [ ] Assign unique hostnames and stable IPs on the existing VMware network.
- [ ] Configure time synchronization, disk capacity, SSH access, and host firewall rules.
- [ ] Confirm connectivity among all three planned server nodes and from workers to the intended API/registration endpoint.
- [ ] Record final CPU/RAM allocation and host pressure before proceeding.

**Exit criteria:** three prepared server VMs, validated networking, and recoverable K3s and PostgreSQL backups.

### Phase 3 — Convert the existing K3s server to embedded etcd

- [ ] Review current K3s version documentation and exact supported SQLite-to-embedded-etcd conversion procedure.
- [ ] Confirm all server-wide critical configuration values and flags are consistent with the intended three-server design.
- [ ] Schedule a controlled maintenance window; this changes the Kubernetes control plane.
- [ ] Convert the existing server to initialize the embedded-etcd cluster using the documented K3s procedure.
- [ ] Verify the API server, datastore health, and first etcd member before joining another server.
- [ ] Verify existing workers reconnect and CNPG remains healthy.

**Exit criteria:** one K3s server operating with embedded etcd and existing workloads recovered. Do not proceed if PostgreSQL or worker state is degraded.

### Phase 4 — Join server 2 and server 3

- [ ] Join server 2 to the existing K3s embedded-etcd cluster using the secure server token and documented join procedure.
- [ ] Verify two healthy etcd members and API operation.
- [ ] Join server 3.
- [ ] Verify all three server nodes and all three etcd members are healthy.
- [ ] Confirm quorum is 2 of 3.
- [ ] Confirm the original three worker agents are Ready and CNPG is 3/3 healthy.
- [ ] Verify PostgreSQL read/write connectivity and replication after the change.

**Exit criteria:** three K3s servers, three etcd voters, three existing workers, and healthy PostgreSQL.

### Phase 5 — Stable API endpoint and scheduling review

- [ ] Design a stable API/registration endpoint for clients and agents (for example, a TCP load balancer in front of the three API servers).
- [ ] Add the endpoint to the K3s TLS SAN configuration before clients rely on it.
- [ ] Validate endpoint health checks and failover behavior.
- [ ] Review whether control-plane nodes should be schedulable or dedicated; do not taint them until system and workload placement implications are understood.
- [ ] Keep CNPG constrained to the existing PostgreSQL worker pool unless a separate, tested scheduling change is approved.

Three server nodes alone do not automatically give clients a stable endpoint. The endpoint design is a separate requirement.

### Phase 6 — Failure and recovery tests

Run one controlled test at a time, capture timestamps and command output, and verify PostgreSQL after every test.

| Test ID | Scenario | Expected result |
|---|---|---|
| K3S-ETCD-01 | All three servers healthy | All voters healthy; quorum 2/3 |
| K3S-ETCD-02 | Stop one follower/server | Two voters retain quorum; API writes continue after any transient disruption |
| K3S-ETCD-03 | Stop current etcd leader | Remaining two elect a leader; brief API retry/interruption may occur |
| K3S-ETCD-04 | Restore failed server | Original member rejoins and cluster returns to three healthy voters |
| K3S-ETCD-05 | Two voters unavailable | No quorum; new etcd writes cannot commit |
| K3S-ETCD-06 | Restore second failed server | Quorum returns; verify data and API health |
| K3S-ETCD-07 | Worker/CNPG regression check | Three workers Ready; CNPG healthy; PostgreSQL write/read and replication verified |

Do not intentionally test two-server loss until one-server failure and recovery have passed and backups are verified. Never erase etcd member data or force-reinitialize a cluster during these tests.

## 6. Networking and security checklist

At minimum, plan and restrict the following paths:

- TCP 6443: K3s API access and server/agent communication to the API endpoint.
- TCP 2379 and 2380: embedded-etcd client/peer communication between server nodes, as required by K3s.
- UDP 8472: K3s Flannel VXLAN between nodes if using the default VXLAN backend.
- TCP 10250: kubelet access as required by the cluster.
- SSH: administrative access, restricted to the management network.

Confirm the actual CNI and K3s networking configuration before applying firewall rules. Do not expose etcd ports to untrusted networks. Use stable addresses, time synchronization, and secure token handling.

## 7. Risks and limitations

- **Single physical host:** Mac failure, host power loss, or host storage failure can take down all six VMs and all three etcd voters.
- **Memory pressure:** 32 GiB RAM is workable for this small lab with reduced VM allocations, but PostgreSQL load and six guest OS instances can increase pressure. Monitor before and during each phase.
- **CPU contention:** 12 vCPUs allocated across 12 logical cores leaves little oversubscription headroom.
- **Node-local PostgreSQL storage:** local-path volumes are tied to their worker node. A control-plane migration must not be mistaken for storage HA.
- **Asynchronous replication:** a primary failure can lose recently acknowledged transactions that had not reached a standby.
- **No proven DR yet:** backup CRDs and archive configuration do not prove independent backup and successful restore.
- **API endpoint:** multiple API servers do not by themselves create a stable client endpoint.
- **No zero downtime guarantee:** etcd leader elections and API endpoint transitions may cause brief interruptions.

## 8. Lab versus production

| Concern | Planned VMware lab | Production target |
|---|---|---|
| K3s control plane | 3 server VMs | 3+ servers across independent physical failure domains |
| etcd quorum | 2 of 3 | 2 of 3, with resilient network and storage |
| Physical placement | One Intel Mac | Separate hosts / racks / availability zones as appropriate |
| PostgreSQL storage | Existing local-path volumes | Durable, supported storage with failure-domain design |
| PostgreSQL replication | Current async CNPG replication unless deliberately changed | RPO-driven sync/async design |
| Backup/DR | Independent destination and tested restore to be implemented | Off-host/off-site backups, WAL retention, routine restore exercises |
| API endpoint | To be designed and tested | Redundant stable endpoint and monitoring |

## 9. Completion tracker

- [ ] Phase 0 — baseline and preflight
- [ ] Phase 1 — PostgreSQL backup/recovery proof (manual backup and isolated restore passed; independent destination, schedule, PITR, and RPO/RTO remain)
- [ ] Phase 2 — K3s backup and two new server VMs
- [ ] Phase 3 — SQLite to embedded-etcd conversion
- [ ] Phase 4 — three-server membership and quorum verified
- [ ] Phase 5 — stable API endpoint and scheduling review
- [ ] Phase 6 — one-member failure, leader failure, two-member loss, and recovery tests

**Current status (23 December 2026 UTC):** the control-plane expansion remains planned only. The observed cluster is still one SQLite-backed K3s server plus three workers; no new server VMs have been created and no datastore conversion has been performed. The PostgreSQL backup/recovery prerequisite has advanced: a manual base backup and separate-cluster restore are verified, but the Garage destination is still on the same Mac, the first scheduled backup is pending, PITR and measured RPO/RTO are not complete, and independent DR is not established.

## 10. References

- [K3s — High Availability with Embedded etcd](https://docs.k3s.io/datastore/ha-embedded)
- [K3s — Requirements](https://docs.k3s.io/installation/requirements)
- [K3s — Server Configuration Reference](https://docs.k3s.io/reference/server-config/)
- [K3s — Datastore](https://docs.k3s.io/datastore)
- [CloudNativePG — Backup](https://cloudnative-pg.io/documentation/current/backup/)
- [CloudNativePG — Recovery](https://cloudnative-pg.io/documentation/current/recovery/)
