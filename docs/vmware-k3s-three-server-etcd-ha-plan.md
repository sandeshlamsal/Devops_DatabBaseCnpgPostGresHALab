# VMware Fusion K3s Three-Server Embedded-etcd HA Plan

**Status: CORE IMPLEMENTATION COMPLETE — validation and recovery tests remain.**  
**Last updated:** 2026-12-24 UTC — updated with completed three-member embedded-etcd migration, HAProxy backend validation, and snapshot inspection  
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

## 3.1 Updated topology decision — reuse the existing three database workers

**Design decision (23 December 2026):** the preferred lab topology is now to convert the existing `master`, `k3s-worker1`, and `k3s-worker2` VMs into the three K3s server / embedded-etcd members. Keep `k3s-worker3` as a K3s agent. This supersedes the earlier six-VM proposal in Section 3 for this lab; do not create two additional VMs unless a later capacity review explicitly changes the decision.

| Existing VM | IP | Planned K3s role | PostgreSQL eligibility |
|---|---|---|---|
| `master` | `172.16.204.133` | Server + etcd voter 1 | Not currently in the CNPG worker pool |
| `k3s-worker1` | `172.16.204.134` | Server + etcd voter 2 | Keep `lab-role=postgres-worker` |
| `k3s-worker2` | `172.16.204.135` | Server + etcd voter 3 | Keep `lab-role=postgres-worker` |
| `k3s-worker3` | `172.16.204.136` | Agent | Keep `lab-role=postgres-worker` |

The three PostgreSQL instances must remain eligible to schedule across worker1, worker2, and worker3. K3s server nodes are not automatically dedicated/unschedulable; do not add control-plane taints or remove the PostgreSQL labels as part of this plan. Confirm actual taints, labels, resource requests, system-pod placement, and CNPG anti-affinity before converting either worker. A three-server topology that silently removes worker1 or worker2 from the CNPG eligible pool would change the database design and is not accepted.

**Resource gate:** all four existing VMs are configured at 2 vCPU and 6 GiB RAM, while the master K3s service was observed using approximately 2.7 GiB (peak approximately 2.8 GiB). Node metrics are point-in-time and differ in scope from systemd process memory. The Mac host has 32 GiB RAM and observed substantial compressor and swap use. Reusing existing VMs avoids adding guest memory, but it does not prove that 6 GiB per VM is sufficient after worker1/worker2 become servers. Before conversion, collect fresh sustained host and guest memory/CPU samples, review per-node allocatable/requests and actual pod placement, and define a resource adjustment/rollback plan. Do not reduce guest RAM or change scheduling without a separate measured decision.

## 3.2 Stable Kubernetes API and registration endpoint — HAProxy + Keepalived

The three API servers need a stable endpoint that does not depend on the current `master` IP. The chosen design direction is a virtual IP (VIP) managed by Keepalived across the three server VMs, with HAProxy running on all three server VMs and forwarding TCP traffic to the K3s API listeners on the three servers.

**Proposed addressing (not yet verified or configured):**

| Item | Proposed value | Status |
|---|---|---|
| VIP | `172.16.204.130` | Candidate only; confirm outside DHCP/static reservations and check for conflicts before use |
| DNS name | `k3s-api.lab` | Optional lab name; requires consistent resolution on Mac and all VMs |
| HAProxy frontend | `VIP:6444` | Proposed external client/registration port |
| K3s API backends | `172.16.204.133:6443`, `.134:6443`, `.135:6443` | Existing/planned server API listeners |

**Port separation is intentional:** HAProxy will listen on the VIP at TCP 6444 and forward to each K3s API server on TCP 6443. This avoids trying to bind HAProxy and the local K3s API server to the same TCP port on a server VM. The final port and TLS configuration must be validated before deployment. Add the VIP (and DNS name if used) to the K3s server TLS SAN configuration on all servers before clients use the endpoint. The endpoint URL for agents, joining servers, and the Mac kubeconfig will use the VIP and frontend port, for example `https://172.16.204.130:6444`.

**Proxy/VIP placement:**
- Install HAProxy and Keepalived on each of the three K3s server VMs; no additional proxy VM is proposed.
- Keepalived manages one active VIP owner at a time. Configure peer communication using a VMware-network-compatible VRRP mode; validate whether unicast VRRP is required/appropriate on the VMware NAT network and whether protocol 112 is permitted. Do not assume multicast VRRP works.
- HAProxy runs on all three servers and checks the three API backends. Configure backend health checks and avoid forwarding to an unhealthy API listener.
- Keepalived health tracking must withdraw or move the VIP if the local HAProxy process or local host fails. Validate the exact health-check behavior; a running Keepalived process alone is not sufficient.
- Reserve the VIP in the network plan and verify it is unused from the Mac and all nodes before assigning it. Do not assume `.130` is available.
- Verify routes, firewall rules, DNS/hosts resolution, TCP reachability, and certificate validation from Mac and every K3s node.

**Failure-domain and design limitations:** the VIP/proxy services share the same three VMs and the same physical Mac as the K3s servers. This removes dependence on one server IP for ordinary server-level failures, but it does not protect against loss of the Mac, VMware virtual network, or shared host storage. Keepalived/VRRP and HAProxy failures must be tested separately from etcd quorum.

**Endpoint validation tests (planned, not executed):**

| Test | Action | Acceptance evidence |
|---|---|---|
| API-ENDPOINT-01 | All three API backends healthy; connect through VIP | TLS validation succeeds; API responds through VIP; backend health shows all three available |
| API-ENDPOINT-02 | Stop/disable HAProxy on current VIP owner | Health tracking moves VIP; clients reconnect through the same endpoint |
| API-ENDPOINT-03 | Make current VIP owner unavailable | VIP is acquired by another proxy host; endpoint recovers without client URL changes |
| API-ENDPOINT-04 | Make one K3s API backend unavailable | HAProxy marks only that backend unhealthy; API remains reachable through remaining healthy servers |
| API-ENDPOINT-05 | Restore failed proxy/server | VIP ownership and backend health return to expected state; no duplicate VIP ownership |
| API-ENDPOINT-06 | Validate agents and Mac kubeconfig | Agents and kubectl use VIP endpoint, not the individual master IP |

Record timestamps, VIP ownership, HAProxy backend state, API response, TLS verification, agent reconnect behavior, and Kubernetes/CNPG health for each test. Do not mark the endpoint HA based only on a successful curl or ping.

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

### Phase 2 — Back up K3s and prepare the existing server candidates

- [ ] Follow the K3s version-specific backup procedure for the current SQLite datastore, including the required server data and configuration.
- [ ] Securely preserve the K3s server token and required configuration outside Git.
- [ ] Verify that the backup is readable and document restore steps.
- [ ] Reuse existing VMs `master`, `k3s-worker1`, and `k3s-worker2` as server candidates; do not create additional VMs under the current design.
- [ ] Confirm their existing stable hostnames/IPs, time synchronization, disk capacity, SSH access, and host firewall rules.
- [ ] Confirm connectivity among the three server candidates, worker3, Mac, and the proposed VIP before making changes.
- [ ] Verify candidate VIP availability and VMware NAT/VRRP behavior; the proposed VIP is not yet allocated.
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

**Current status (23 December 2026 UTC):** the control-plane expansion and HAProxy/Keepalived endpoint remain planned only. The current four-VM topology is still one SQLite-backed K3s server plus three agents; no server conversion, VIP allocation, proxy installation, or endpoint migration has been performed. The observed cluster is still one SQLite-backed K3s server plus three workers; no new server VMs have been created and no datastore conversion has been performed. The PostgreSQL backup/recovery prerequisite has advanced: a manual base backup and separate-cluster restore are verified, but the Garage destination is still on the same Mac, the first scheduled backup is pending, PITR and measured RPO/RTO are not complete, and independent DR is not established.

## 10. References

- [K3s — High Availability with Embedded etcd](https://docs.k3s.io/datastore/ha-embedded)
- [K3s — Requirements](https://docs.k3s.io/installation/requirements)
- [K3s — Server Configuration Reference](https://docs.k3s.io/reference/server-config/)
- [K3s — Datastore](https://docs.k3s.io/datastore)
- [CloudNativePG — Backup](https://cloudnative-pg.io/documentation/current/backup/)
- [CloudNativePG — Recovery](https://cloudnative-pg.io/documentation/current/recovery/)


---

## 10. Implementation update — SQLite to three-member embedded etcd (24 December 2026 UTC)

**Implementation status: CORE MIGRATION COMPLETE.** This section supersedes earlier planned/not-yet-implemented status statements above. The three-server embedded-etcd control plane is now implemented and directly verified. Snapshot restore, controlled member-failure testing, and independent host/site recovery remain untested.

### 10.1 As-built topology

| VM / node | IP | Current role | Evidence |
|---|---|---|---|
| `master` | `172.16.204.133` | K3s server + etcd voter | Direct etcd member/status/health checks |
| `k3s-server2` | `172.16.204.137` | K3s server + etcd voter | Direct etcd member/status/health checks |
| `k3s-server3` | `172.16.204.138` | K3s server + etcd voter | Direct etcd member/status/health checks |
| `k3s-worker1` | `172.16.204.134` | K3s agent / PostgreSQL eligible worker | Kubernetes node Ready |
| `k3s-worker2` | `172.16.204.135` | K3s agent / PostgreSQL eligible worker | Kubernetes node Ready |
| `k3s-worker3` | `172.16.204.136` | K3s agent / PostgreSQL eligible worker | Kubernetes node Ready |
| `k3s-api-lb` | `172.16.204.140` | Separate HAProxy TCP load balancer | Backend checks and authenticated kubectl request |

This is the actual six-node Kubernetes topology. It differs from the earlier Section 3.1 proposal to convert worker1 and worker2 into K3s servers. The existing three database workers remain agents and retain their database-worker role. The HAProxy VM is an additional VM; it is not a Keepalived/VIP pair and is a single point of failure.

### 10.2 SQLite pre-migration preservation

- SQLite pre-etcd archive on Mac: `~/K3s-Lab-Preservation-20261224/k3s-sqlite-pre-etcd-20261224.tar.gz`.
- SHA-256: `d0e75ec1b9e7cbae47f1a9be75c8da11c304ab360b47d33183029c4019c33693`.
- Archive listing and checksum were verified.
- Original master configuration was preserved as `/etc/rancher/k3s/config.yaml.pre-etcd`.
- The SQLite archive has **not** been restore-tested. Preserve it; do not treat checksum/archive integrity as proof of a tested rollback.

### 10.3 SQLite-to-etcd conversion and server joins

1. Existing master configuration was updated with `cluster-init: true`; TLS SAN entries include `.137`, `.138`, and `.140`. The systemd service supplies master node IP `.133` and its TLS SAN.
2. Existing master K3s service was restarted using the documented K3s embedded-etcd conversion path. Existing Kubernetes state was retained; this was not a cluster rebuild or manual resource re-creation.
3. Embedded etcd data directory appeared at `/var/lib/rancher/k3s/server/db/etcd`.
4. Server2 and server3 were installed at the same K3s version and joined using the secure server token. Token file permissions were root-owned and mode 0600; secret values are intentionally not recorded.
5. Both joining servers were observed joining as learners, applying the etcd snapshot, becoming ready, and joining the voting membership.
6. No PostgreSQL data restore or PVC rebuild was performed as part of this control-plane migration.

### 10.4 Kubernetes and workload validation

- All six Kubernetes nodes reported `Ready`.
- Kubernetes API `/readyz` on each of the three server IPs returned `ok`.
- CNPG source Cluster `postgres-db/postgres-ha` remained healthy, 3/3 instances.
- At the latest recorded check, primary was `postgres-ha-2`; the cluster's primary can change in later operations, so re-query rather than assuming this remains current.
- Existing three worker agents and PostgreSQL PVCs were preserved.
- The migration did not validate a worker or server failure; no deliberate K3s server outage was performed.

### 10.5 Direct etcd membership, Raft, and health verification

The etcd client used for direct checks was etcdctl 3.7.4. The binary download checksum was verified. Client TLS used the K3s server CA and client certificate; TLS verification was not bypassed.

| Endpoint | Member ID | etcd version | Leader | Learner | Raft term | Raft index | Applied index |
|---|---|---|---|---|---:|---:|---:|
| `172.16.204.133:2379` | `6776bd806704ee4` | 3.7.4 | yes | no | 2 | 6941 | 6941 |
| `172.16.204.137:2379` | `8c6d4a03db18f25a` | 3.7.4 | no | no | 2 | 6941 | 6941 |
| `172.16.204.138:2379` | `4afcb81df6b8a9e1` | 3.7.4 | no | no | 2 | 6941 | 6941 |

All three endpoint health checks succeeded and reported successful committed proposals. All members reported the same term and Raft index/applied index in the captured sample. This proves a three-member voting set and healthy sampled replication; it does not prove behavior during a real member outage.

**Quorum interpretation:** three voters require two votes for majority. One member may be unavailable while the remaining two retain quorum. Two unavailable members remove quorum. This is the architecture-derived quorum property; a controlled failure test has not yet been run.

### 10.6 HAProxy API endpoint implementation

HAProxy runs on the separate VM `172.16.204.140`, version `3.2.25-0ubuntu0.26.04.2`. The backend was changed from the master-only backend to:

```haproxy
backend k3s_api_servers
    mode tcp
    balance roundrobin
    option tcp-check
    server master 172.16.204.133:6443 check
    server server2 172.16.204.137:6443 check
    server server3 172.16.204.138:6443 check
```

- Previous config preserved at `/etc/haproxy/haproxy.cfg.pre-etcd-ha-20261224`.
- `haproxy -c -f /etc/haproxy/haproxy.cfg` passed.
- HAProxy was reloaded and the service returned to `active`.
- TCP reachability to all three API backends on port 6443 succeeded.
- Unauthenticated `curl` to `/readyz` through the load balancer returned HTTP 401; this was correctly treated as an authentication response, not an authenticated readiness proof.
- Authenticated request `kubectl --server=https://172.16.204.140:6443 --request-timeout=10s get nodes -o wide` succeeded and returned all six Kubernetes nodes Ready. Existing kubeconfig was not modified.
- During reload, old HAProxy worker PID 3767 logged a 111 ms traffic-processing stall / one blocked stream. It then stopped the proxy and exited with code 0; the new worker PID 6292 and master PID 2328 remained, and systemd reported `active`. Record this as a transient reload warning; no persistent outage or configuration defect was demonstrated.
- **Limitation:** HAProxy is one VM. No Keepalived, VIP failover, or redundant proxy was implemented. Loss of `.140` removes this shared API endpoint even while etcd quorum may remain healthy. The direct server endpoints remain separate access paths.

### 10.7 Automatic etcd snapshot configuration and observed files

Read-only checks were run on all three servers. Each reports K3s `v1.37.4+k3s1`, synchronized UTC clock, and active NTP. No snapshot-related overrides were found in `/etc/rancher/k3s/config.yaml`.

The installed `k3s server --help` output on all three servers confirms these effective defaults:

| Setting | Default / observed state |
|---|---|
| Automatic snapshots | Enabled (`--etcd-disable-snapshots` default false) |
| Schedule | `0 */12 * * *` — every 12 hours at minute 0 |
| Reconcile interval | 10 minutes |
| Retention | 5 local snapshots per server |
| Directory | `${data-dir}/server/db/snapshots` |
| Clock | UTC; NTP active and synchronized |

Observed snapshot files:

| Server | Snapshot name | Bytes | Created UTC |
|---|---|---:|---|
| master | `etcd-snapshot-master-1798113604` | 8,966,176 | 2026-12-24 12:00:04 |
| server2 | `etcd-snapshot-k3s-server2-1798113600` | 8,921,120 | 2026-12-24 12:00:00 |
| server3 | `etcd-snapshot-k3s-server3-1798113605` | 8,925,216 | 2026-12-24 12:00:05 |

The timestamps align with the 12:00 UTC scheduled snapshot. `k3s etcd-snapshot ls` successfully listed the file on each node. It emitted `Unknown flag` warnings for server configuration entries while parsing config for the subcommand; the listing still succeeded. Do not interpret those warnings as snapshot corruption. The installed server help was used separately to confirm snapshot defaults.

### 10.8 Snapshot file identification and SHA-256

A first attempt to run `sudo file "$SNAP_DIR"/etcd-snapshot-*` and `sudo sha256sum "$SNAP_DIR"/etcd-snapshot-*` failed because the unprivileged SSH shell expanded the wildcard before `sudo`, while the directory is root-only. This was a command-shell expansion/permission issue, not a file failure.

The corrected root-context `find ... -exec` checks succeeded:

| Server | File identification | SHA-256 |
|---|---|---|
| master | BoltDB database | `f3f363d2ae86ff4b9b3c6d7a0aef6acc3ade2349fd7ce5697bbe0182bb1b6ab5` |
| server2 | BoltDB database | `b184f172e6f397ca974e0a5841bcedd4ace4e1ad11a7f9691e6d68dc7ad0bcb0` |
| server3 | BoltDB database | `0f97b817f185e5730715df2fd76afd5fccbab5c23f8482550982e94108f63dfb` |

These are independent snapshots, so matching hashes are not expected. `file` identification and SHA-256 calculation prove that the files can be read and fingerprinted; they do **not** prove etcd semantic consistency or successful restore.

### 10.9 Current acceptance tracker

| Test / checkpoint | Result | Evidence / limitation |
|---|---|---|
| SQLite pre-migration archive | PASS (integrity only) | SHA-256 and archive listing; restore not tested |
| SQLite → embedded-etcd conversion | PASS | Existing cluster state retained; etcd data directory created |
| Server2 join | PASS | Learner → voter; snapshot applied |
| Server3 join | PASS | Learner → voter; snapshot applied |
| Six-node Kubernetes readiness | PASS | All six nodes Ready |
| API readiness on three server IPs | PASS | `/readyz` returned `ok` |
| Three-member etcd membership | PASS | Three non-learner voters |
| Raft sampled consistency | PASS | Term 2, index/applied 6941 on all three |
| etcd endpoint health | PASS | Three endpoints; committed proposals succeeded |
| HAProxy config validation/reload | PASS with warning | Config check passed; transient 111 ms old-worker stall; service active afterward |
| Authenticated kubectl via HAProxy | PASS | All six nodes returned through `.140:6443` |
| Automatic snapshot defaults | PASS | Server help confirms defaults on all three |
| Local snapshot files on all three servers | PASS | Names, sizes and timestamps listed |
| Snapshot file type and SHA-256 | PASS (file-level only) | All identified as BoltDB; hashes recorded |
| Copy snapshots to Mac preservation folder | PENDING | Copy command supplied; successful copy/checksum comparison not yet reported |
| Snapshot semantic validation / restore | NOT RUN | No restore test |
| One etcd voter outage / quorum survival | NOT RUN | No server stop or failure injected |
| Two-voter loss / quorum boundary | NOT RUN | No failure injected; do not perform casually |
| HAProxy VM failure / redundant endpoint | NOT RUN | Single proxy VM; no VIP/Keepalived |
| Independent host/site recovery | NOT RUN | All VMs and local preservation storage share the Mac failure domain |

### 10.10 Remaining work and safety gates

1. Complete the Mac copy of the three snapshots and compare local SHA-256 values with the recorded remote values. Keep original VM snapshots untouched.
2. Use a separate, isolated recovery environment to test snapshot restore. Do not restore over the live etcd data directory or existing cluster.
3. Capture the exact K3s v1.37.4 restore procedure and prerequisites before the restore exercise.
4. Only after recoverability is established, plan a controlled one-voter outage test with explicit approval, maintenance window, and pre/post etcd + Kubernetes + CNPG checks.
5. Decide separately whether to implement redundant API load balancing. Current HAProxy VM `.140` is a single point of failure.
6. Continue to distinguish this control-plane HA from PostgreSQL HA, node-local storage limitations, and off-host/off-site disaster recovery.

### 10.11 Production guidance — separate from implemented lab facts

The current lab demonstrates a three-voter embedded-etcd control plane across three VMs, but all VMs share one Mac and its storage/network. Production guidance would require independent physical/availability-zone failure domains, redundant load-balancer infrastructure, off-cluster and off-site encrypted backups, restore drills, monitoring/alerting for snapshot age and failures, tested RPO/RTO, and documented recovery access. None of those production properties should be inferred from the current lab results.
