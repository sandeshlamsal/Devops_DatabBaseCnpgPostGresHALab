> **Foundation closeout (24 December 2026 UTC):** The VMware Fusion foundation milestone is documented and closed. The active lab has three K3s server/embedded-etcd voters (master .133, server2 .137, server3 .138), three workers (.134–.136), and one HAProxy VM (.140), all on one Intel Mac. All six Kubernetes nodes were Ready at the final check. K3s v1.37.4+k3s1 was migrated in place from SQLite to three-member embedded etcd while preserving existing Kubernetes resources and PostgreSQL data. **K3S-QUORUM-01 PASS:** server3 was gracefully powered off; the two surviving voters committed proposals, both surviving API endpoints returned `ok`, five remaining nodes stayed Ready, and CNPG remained Healthy 3/3. Server3 was powered back on and automatically returned Ready without etcd reset, K3s service restart, or cluster rebuild; all three etcd endpoints then passed health checks. CNPG 1.31.0 manages PostgreSQL 19.0 Cluster `postgres-db/postgres-ha` (3/3 Ready; asynchronous replication; primary observed at final check: `postgres-ha-2`). PostgreSQL HA-01, HA-03, HA-04, OP-HA-01, manual backup, isolated restore/data comparison, one-time ScheduledBackup execution, and PITR-01 passed. HA-02 remains NOT RUN; WAL continuity is PARTIAL / NOT ACCEPTED; numerical RPO/RTO and independent off-Mac DR are NOT RUN. Garage v2.6.0 is single-node, replication factor 1, on the same Mac. PostgreSQL uses node-local `local-path` PVCs; storage HA is not implemented. See the [foundation closeout](docs/lab-foundation-closeout-2026-12-24.md) for the consolidated summary and explicit limitations.

## Current VMware HA and control-plane test status (24 December 2026 UTC)

| Test | Scenario | Verified status |
|---|---|---|
| HA-01 | Worker1 outage while hosting a replica; primary stayed active; worker and replica recovered | PASS |
| HA-02 | Outage of the worker hosting the primary at test time | NOT RUN |
| HA-03 | Controlled primary switchover from worker2 to worker3; timeline advanced 2 to 3; replicas rejoined and caught up | PASS |
| HA-04 | New PostgreSQL client connection through `postgres-ha-rw`, primary identity check, temporary-table insert/read/rollback | PASS |
| K3S-QUORUM-01 | Power off one of three etcd voters; verify two-member quorum, Kubernetes API and CNPG availability; power server3 on and verify full recovery | PASS |
| K3S-ETCD-REC-01 | Direct etcd endpoint health after server3 recovery (.133, .137, .138) | PASS |

HA-04 used a temporary client Pod and the existing `postgres-ha-app` Secret. The `pgpass` file was copied into an `emptyDir`, assigned to the PostgreSQL client UID/GID (26:102), and set to mode 0600. The test reached primary Pod IP `10.42.4.8`; no credential values were exposed. It proves reconnection by a new client after promotion, not continuity of an existing TCP session. See [HA-04 client reconnection runbook](docs/ha-04-client-reconnection-runbook.md) and the [VMware HA test log](docs/vmware-k3s-ha-test-log.md).

## Authoritative documentation index

Use these documents for current VMware implementation facts and future test execution. Older Multipass-era sections later in this README are retained as historical records and are not the current VMware test register.

| Area | Current source of truth |
|---|---|
| Current HA/DR test IDs, execution order, safety gates, and acceptance criteria | [Master HA/DR test plan](docs/test-plan/master-ha-dr-test-plan.md) |
| Phase 0 baseline, capacity, Garage S3, and storage checkpoint evidence | [Phase 0 checkpoint](docs/phase-0-baseline-capacity-data-protection-checkpoint.md) |
| Current VMware node inventory and executed HA evidence | [VMware HA test log](docs/vmware-k3s-ha-test-log.md) |
| Client reconnection after primary switchover | [HA-04 client reconnection runbook](docs/ha-04-client-reconnection-runbook.md) |
| Garage, Barman Cloud backup and isolated restore | [Backup/restore runbook](docs/postgres-garage-barman-cloud-backup-restore-runbook.md) |
| Host, VMware, Docker, and guest resource measurements | [Resource sizing snapshot](docs/mac-vmware-docker-resource-sizing.md) |
| Consolidated foundation milestone, current architecture, verified tests, limitations, and closeout decision | [Lab foundation closeout (24 December 2026)](docs/lab-foundation-closeout-2026-12-24.md) |
| Three-server K3s embedded-etcd migration/design history | [K3s three-server etcd HA plan](docs/vmware-k3s-three-server-etcd-ha-plan.md) and [foundation closeout](docs/lab-foundation-closeout-2026-12-24.md) |
| VMware VMnet, NAT/DHCP, host interfaces, candidate API VIP, and VRRP primer | [VMware networking primer](docs/vmware-networking-primer.md) |
| Isolated etcd quorum exercise (planned) | [Logical etcd quorum lab](docs/etcd-quorum-logical-lab.md) |
| Garage/Barman implementation history | [Backup implementation log](docs/postgres-garage-barman-cloud-implementation-log.md) |

**Foundation status:** CLOSED on 24 December 2026. No further failure injection or infrastructure changes are required for this milestone. Any future work is a separate phase: HAProxy outage/redundancy, sustained WAL continuity and measured recovery objectives, PostgreSQL HA-02 (only with fresh prechecks and explicit approval), independent storage HA, and off-Mac DR. The current tests do not establish tolerance of two simultaneous etcd voter losses or physical-host failure.


## Lab platform evolution: Multipass to VMware Fusion

This project **started on Multipass** to quickly create the initial Ubuntu VMs and build the first four-node K3s cluster. As the lab evolved toward more production-like infrastructure exercises, it **moved to VMware Fusion**. VMware Fusion provides more explicit per-VM hardware and networking configuration, including control over each VM's vCPU, memory, virtual disk, and network settings. This makes it easier to practice infrastructure sizing, node-level failure scenarios, and repeatable VM configuration.

**Current platform:** VMware Fusion on the Intel MacBook Pro. The active lab now uses three Ubuntu K3s server/etcd VMs, three Ubuntu worker VMs, and one HAProxy VM. The current VMware VM inventory, addresses, sizing, and verified HA test results are recorded in [`docs/vmware-k3s-ha-test-log.md`](docs/vmware-k3s-ha-test-log.md). The standalone etcd quorum exercise is also designed for the current VMware environment in [`docs/etcd-quorum-logical-lab.md`](docs/etcd-quorum-logical-lab.md).

**Historical record:** Multipass commands, VM addresses, resource allocations, and test outputs elsewhere in this README document the original build. They are retained as project history and must not be mistaken for the current VMware Fusion configuration. The move to VMware Fusion improves VM-level control, but all VMs still run on one physical Mac; this remains a learning lab, not production-grade physical HA.

## Current VMware Fusion sizing snapshot (verified 22 December 2026)

This is the active lab allocation, not the historical Multipass plan below.

### Mac host

| Resource | Observed value |
|---|---:|
| CPU | 12 logical CPU cores |
| Installed RAM | 32 GiB |
| Filesystem capacity | 932 GiB |
| Available disk | Not re-measured in this snapshot; check before adding VMs or expanding disks |

### Four active VMware VMs

| VM / node | Role | vCPU | Guest RAM | Virtual disk | Guest root filesystem |
|---|---|---:|---:|---:|---:|
| `master` (.133) | K3s server/control plane | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| `k3s-worker1` (.134) | K3s worker / CNPG | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| `k3s-worker2` (.135) | K3s worker / CNPG | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| `k3s-worker3` (.136) | K3s worker / CNPG | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| **Total** | **1 server + 3 workers** | **8** | **~20.8 GiB** | **120 GB** | **112 GiB** |

The current VM allocation represents about 67% of the host's 12 logical CPUs and 65% of its 32 GiB RAM. The remaining nominal 11.2 GiB of host RAM is needed by macOS, VMware, Docker/Garage, and other host processes; it is not a guaranteed free-memory figure. vCPU allocation is not dedicated physical CPU capacity. Recheck host memory pressure, CPU contention, and available disk before increasing the VM count.

### PostgreSQL and backup workload sizing

| Item | Current lab configuration |
|---|---|
| PostgreSQL source cluster | 3 instances; 5 GiB PVC each (15 GiB total requested) |
| Isolated restore cluster | 1 instance; 5 GiB PVC (5 GiB additional requested while retained) |
| PostgreSQL instance requests | 100m CPU and 256 MiB memory per instance |
| PostgreSQL instance limits | 1 CPU and 1 GiB memory per instance |
| Aggregate source-cluster requests | 300m CPU and 768 MiB memory |
| StorageClass | `local-path`, RWO; node-local, not storage HA |
| Garage | One Docker container on the Mac; replication factor 1; reported capacity 931.5 GiB (capacity report, not a separate reserved disk allocation) |

The four database PVCs request 20 GiB in total while the source and restore clusters coexist. Actual storage consumption is lower or higher depending on database growth and filesystem allocation. Garage shares the same physical Mac failure domain and must not be counted as independent DR capacity.

### Sizing assessment and next capacity gate

A follow-up live snapshot captured on 22 December 2026 at 23:14 CST (23 December UTC) measured Docker container usage at approximately 1.91 GiB, with Garage using about 21 MiB and the three kind containers using about 1.89 GiB. The Mac had 3.23 GiB of its 4 GiB swap allocation in use (78.9%); macOS reported 77% system-wide free-memory percentage, while `top` showed about 3.75 GiB in the compressor and 85.8% CPU idle in two samples. The four K3s guests showed 3.6–4.2 GiB available memory each and low load averages. These are point-in-time and differently scoped accounting views, not a complete additive memory budget. The host has CPU headroom in these samples, but swap occupancy requires trend monitoring. Keep the four-VM topology and Garage; do not add the two proposed server VMs until swap trend, sustained host pressure under backup/restore load, and free disk are rechecked. The proposed six-VM topology still allocates 12 vCPU across 12 host logical CPUs. See the [complete Mac/VMware/Docker sizing record](docs/mac-vmware-docker-resource-sizing.md).

## Latest live host and Docker sizing

The initial VM allocation inventory above is supplemented by a live Mac/VMware/Docker/K3s resource capture, including Docker kind containers, Garage, host CPU, swap, compressed memory, VMware process RSS, guest memory/load/disk, and PostgreSQL PVC requests: [Mac, VMware, Docker, and K3s Resource Sizing Snapshot](docs/mac-vmware-docker-resource-sizing.md). The snapshot is point-in-time and its memory accounting views must not be added together as if they were disjoint physical allocations.

## 1. Goals

The goal is to understand how a stateful database is operated on Kubernetes—not just how to deploy a PostgreSQL Pod.

We will practice:

- Kubernetes stateful workloads, PersistentVolumes (PV), PersistentVolumeClaims (PVC), and StorageClasses.
- PostgreSQL primary/standby architecture and streaming replication.
- CloudNativePG operator and declarative `Cluster` resources.
- Automatic failover, planned switchover, replica recovery, and service routing.
- Application connectivity to read/write and read-only PostgreSQL services.
- Database backup, WAL archiving, restore, and point-in-time recovery (PITR).
- GitOps deployment and change management with Argo CD.
- Monitoring, troubleshooting, and operational runbooks.

## 2. Technology stack

| Component | Purpose |
|---|---|
| macOS + VMware Fusion | Current VM platform; explicit per-VM CPU, memory, disk, and network settings |
| Multipass | Initial VM platform used for the first K3s build; historical configuration and commands retained |
| Ubuntu VMs | K3s server and worker nodes |
| K3s | Lightweight Kubernetes distribution |
| CloudNativePG | PostgreSQL Kubernetes operator |
| PostgreSQL | Relational database |
| Argo CD | GitOps continuous delivery |
| GitHub | Source of truth for manifests and documentation |
| Kubernetes StorageClass | Persistent storage for PostgreSQL instances |
| Prometheus + Grafana (later phase) | Metrics and dashboards |
| Garage v2.6.0 (current local S3 lab) / independent S3 (production design) | Backup and WAL archive destination |

Useful official references:

- [CloudNativePG 1.31.0 release notes (10 December 2026)](https://cloudnative-pg.io/releases/cloudnative-pg-1-31.0-released/)
- [CloudNativePG supported releases and Kubernetes compatibility](https://github.com/cloudnative-pg/cloudnative-pg/blob/main/docs/src/supported_releases.md)
- [CloudNativePG installation and upgrades](https://cloudnative-pg.io/documentation/current/installation_upgrade/)

- [CloudNativePG documentation](https://cloudnative-pg.io/documentation/)
- [CloudNativePG FAQ: why use an operator?](https://cloudnative-pg.io/docs/current/faq/)
- [CloudNativePG architecture](https://cloudnative-pg.io/docs/current/architecture/)
- [CloudNativePG installation](https://cloudnative-pg.io/documentation/current/installation_upgrade/)
- [CloudNativePG backup and recovery](https://cloudnative-pg.io/documentation/current/backup/)
- [K3s documentation](https://docs.k3s.io/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/)

## 3. Initial lab architecture (Multipass — historical)

The project originally used four Multipass VMs on the Intel MacBook Pro. This section records the initial design and host specifications from **19 December 2026**; it is not the current VMware Fusion VM inventory. The following host specifications were checked on **19 December 2026**:

| Mac host resource | Verified value |
|---|---:|
| CPU cores (`hw.ncpu`) | 12 |
| Installed memory (`hw.memsize`) | 34,359,738,368 bytes (32 GiB) |
| macOS filesystem capacity | 932 GiB |
| Available disk space at time of check | 642 GiB |

Disk availability changes as files are added or removed; recheck it before expanding the lab. These are the Mac host resources, not resources reserved exclusively for Multipass.

| VM | Role | Initial planning allocation |
|---|---|---:|
| `k3s-server` | K3s control plane | 2 vCPU, 3 GB RAM |
| `k3s-worker1` | Kubernetes worker | 2 vCPU, 4 GB RAM |
| `k3s-worker2` | Kubernetes worker | 2 vCPU, 4 GB RAM |
| `k3s-worker3` | Kubernetes worker | 2 vCPU, 4 GB RAM |

These are starting estimates, not fixed requirements. We will monitor actual CPU and memory use and adjust before deploying the database. Leave sufficient RAM and CPU for macOS and other applications.

### PostgreSQL cluster

The target PostgreSQL cluster will have **three instances**:

- One primary instance for writes.
- Two hot standby replicas for high availability and read-only workloads.
- One PostgreSQL instance scheduled on each of the three worker nodes, where possible.
- A dedicated PVC for each PostgreSQL instance.
- CloudNativePG-managed services for read/write and read-only connections.

Conceptual layout:

```text
Intel MacBook Pro (32 GB RAM)
└── Multipass
    ├── k3s-server (control plane)
    ├── k3s-worker1
    │   └── PostgreSQL instance (primary or standby)
    ├── k3s-worker2
    │   └── PostgreSQL instance (primary or standby)
    └── k3s-worker3
        └── PostgreSQL instance (primary or standby)

Kubernetes cluster
├── argocd namespace
│   └── Argo CD
└── postgres namespace
    ├── CloudNativePG operator
    ├── PostgreSQL Cluster resource (instances: 3)
    ├── PostgreSQL primary + 2 standby instances
    ├── PersistentVolumeClaims
    ├── Read/write service (-rw)
    └── Read-only service (-ro)
```

The primary can run on any of the three workers; its role is not permanently tied to worker1. CloudNativePG manages primary election and updates the read/write service when the primary changes.

## 4. Important HA and storage design notes

1. **Three database instances are not the same as three independent data centers.** All VMs run on one physical Mac, so a Mac failure takes down the entire lab.
2. CloudNativePG uses PostgreSQL streaming replication and manages primary/standby roles. It does not simply replicate a shared disk between Pods.
3. We will aim to distribute the three instances across different worker nodes and give each instance its own storage.
4. We will begin with the K3s default local-path StorageClass to learn PVC provisioning and persistence. Local-path storage is node-local; a worker failure can prevent a volume from being attached on another worker. Therefore, a database Pod failover test and a complete worker-loss recovery test are different scenarios.
5. We will document this storage limitation and later evaluate a distributed storage option such as Longhorn or an external storage service. We will not claim storage-level HA until it has been configured and tested.
6. The initial K3s control plane will be a single server for simplicity. This is not a highly available Kubernetes control plane.
7. We will check CloudNativePG's supported Kubernetes versions and installation guidance before selecting operator and PostgreSQL versions. Avoid copying an old version number from an earlier tutorial.

## 5. Implementation roadmap

We will implement one phase at a time and record the exact commands, configuration, test output, and troubleshooting in this repository.

### Phase 1 — Rebuild the Kubernetes lab

- [x] Check Multipass and available Mac resources.
- [x] Create the fourth Ubuntu VM (`k3s-worker3`).
- [x] Create `k3s-server`, `k3s-worker1`, and `k3s-worker2` Ubuntu 24.04 VMs.
- [x] Install K3s on the server VM.
- [x] Join `k3s-worker1`, `k3s-worker2`, and `k3s-worker3` to the cluster.
- [x] Verify the server and all three workers are `Ready`.
- [x] Record current VM addresses, allocations, and Kubernetes version.

### Phase 2 — Prepare Kubernetes storage and namespaces

- [x] Inspect available StorageClasses.
- [x] Confirm the K3s local-path provisioner is running.
- [x] Create the isolated `storage-test` namespace for the storage experiment.
- [x] Create the 1 GiB `postgres-storage-test` PVC in `storage-test`.
- [x] Create a test Pod that mounts the PVC to trigger `WaitForFirstConsumer` provisioning.
- [x] Verify the test Pod is `Running` and the PVC becomes `Bound`.
- [x] Write a test file and read it back through the mounted PVC.
- [x] Delete and manually recreate the standalone test Pod; verify the marker file persists on the same PVC.
- [x] Create and verify the application `postgres` namespace after the storage test is complete.
- [x] Document the initial node-local storage behavior and limitations.

### Phase 3 — Install CloudNativePG

- [x] Review CloudNativePG compatibility: operator 1.31.0 supports Kubernetes 1.37; record the official release and installation references.
- [x] Create and verify the `postgres` namespace (`Active`).
- [x] Confirm CNPG operator 1.31.0 is running in `cnpg-system` and its CRDs are registered.
- [x] Confirm the Kubernetes API recognizes the CNPG `Cluster` resource.
- [ ] Resolve the pre-existing `cnpg-default-monitoring` ConfigMap Helm ownership conflict before claiming Helm-managed installation. The operator is running, but Helm installation did not complete.

### Phase 4 — Deploy a three-instance PostgreSQL cluster

- [x] Apply the declarative CloudNativePG `Cluster` resource `postgres-ha` with three instances.
- [x] Configure 5Gi local-path storage per instance and worker placement using node selector plus required Pod anti-affinity.
- [x] Create database credentials using a Kubernetes Secret (credentials are not documented here).
- [x] Verify one primary and two asynchronous streaming standbys.
- [x] Inspect PVCs, Pods, Services, cluster status, and PostgreSQL replication status.

### Phase 5 — Connect and test an application

- [x] Create a temporary PostgreSQL client Pod and mount the existing application Secret read-only.
- [x] Connect as database user `app` through `postgres-ha-rw.postgres.svc.cluster.local`; verify the server is the primary and TLS 1.3 is active.
- [ ] Complete an application write/read test through `-rw`; the current attempt reached PostgreSQL but was denied by table/sequence privileges. Database authorization troubleshooting is not part of the infrastructure lab scope.
- [ ] Connect read-only queries through the read-only service (`-ro`).
- [ ] Verify an application test write is replicated to standby instances.

### Phase 6 — High availability and failover exercises (historical Multipass checklist)

> **Historical record:** The checkboxes below describe the original Multipass-era exercises and use the old HA numbering. They are not the current VMware test results. Use the [master HA/DR test plan](docs/test-plan/master-ha-dr-test-plan.md) and [VMware HA test log](docs/vmware-k3s-ha-test-log.md) for current status.

- [x] Record primary/standby roles and replication state before HA exercises.
- [x] Delete a standby Pod and verify its recreation/recovery (HA-02).
- [x] Delete the primary Pod and verify automatic promotion, replacement, and replicated post-failover write (HA-03 controlled retry; first attempt had unexplained instability).
- [x] Complete HA-05 controlled switchover core checks: both standbys streaming, new-primary write, read-back from both standbys, and final 3/3 instance status.
- [x] Verify the `-rw` Service selector, ClusterIP, port, current endpoint, and successful TLS client connection to the primary.
- [ ] Verify the `-rw` endpoint follows a controlled primary switchover and assess client reconnection.
- [ ] Stop a worker VM and observe Kubernetes scheduling, database health, and node-local storage behavior.
- [ ] Restore the worker and verify replica/storage recovery.
- [ ] Measure recovery time and assess data-loss exposure.

**Safety:** These are destructive lab exercises. Use disposable test data only. Never run failure tests against a production database.

### Phase 7 — Backup and recovery

- [x] Deploy Garage v2.6.0 in Docker on the Mac; create persistent metadata/data directories and bucket cnpg-backups.
- [x] Verify Mac-side and authenticated Kubernetes Pod S3 upload/download/content-check/delete operations.
- [x] Verify S3 endpoint reachability from all three K3s workers.
- [x] Store a dedicated least-privilege Garage key in Kubernetes Secret postgres-db/garage-s3-credentials; never commit or print secret values.
- [x] Install cert-manager 1.22.0 and Barman Cloud CNPG-I plugin 0.16.0; verify plugin Deployment and client/server certificates.
- [x] Create ObjectStore postgres-db/garage-store and configure postgres-ha to use the plugin for WAL archiving.
- [x] Verify successful WAL archive activity and independently list WAL objects in Garage (sustained continuity monitoring remains).
- [x] Complete manual plugin-based physical backup postgres-ha-first-manual; backup ID 20261223T044243.
- [x] Independently verify backup.info, data.tar.gz, and WAL objects in Garage.
- [x] Execute a one-time ScheduledBackup trigger and verify completed Backup `postgres-ha-daily-20261223115800` (backup ID `20261223T115801`); temporary ScheduledBackup removed afterward.
- [x] Restore backup into separate Cluster postgres-restore-test; verify healthy 1/1 primary.
- [x] Compare databases, application tables, and exact rows/timestamps with source; both test tables matched.
- [x] Verify one-time scheduled Backup reaches completed and its Garage objects are visible.
- [x] Perform isolated PITR to `2026-12-23T12:11:45Z`; before-target marker present and after-target marker absent.
- [ ] Establish sustained WAL continuity over a defined interval.
- [ ] Measure backup duration, WAL archive delay, restore duration, and observed RPO/RTO.
- [ ] Evaluate independent off-Mac backup copy and failure domain.
- [ ] Measure backup duration, WAL archive delay, restore duration, and observed RPO/RTO.
- [ ] Evaluate independent off-Mac backup copy and failure domain.

Detailed commands, manifests, troubleshooting, observed evidence, and lab-versus-production notes: [Garage + Barman Cloud backup and restore runbook](docs/postgres-garage-barman-cloud-backup-restore-runbook.md).
Implementation timeline: [Garage + Barman Cloud implementation log](docs/postgres-garage-barman-cloud-implementation-log.md).

### Phase 8 — GitOps with Argo CD

- [ ] Reinstall Argo CD in the K3s cluster.
- [ ] Organize operator installation and PostgreSQL manifests in Git.
- [ ] Connect this repository to Argo CD.
- [ ] Deploy the PostgreSQL configuration declaratively.
- [ ] Change a configuration through Git and observe reconciliation.
- [ ] Document safe handling of Secrets and credentials.

### Phase 9 — Monitoring and operations

- [ ] Install Prometheus and Grafana.
- [ ] Review CloudNativePG metrics and dashboards.
- [ ] Monitor primary/replica status, replication lag, storage, CPU, and memory.
- [ ] Create a basic operational troubleshooting guide.
- [ ] Document PostgreSQL upgrades and operator upgrade considerations.

## 6. Proposed repository structure

We will refine this structure as each phase is implemented:

```text
Devops_DatabBaseCnpgPostGresHALab/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── setup-guide.md
│   ├── troubleshooting.md
│   ├── failover-tests.md
│   ├── backup-and-restore.md
│   └── operations-runbook.md
├── multipass/
│   └── cloud-init/
├── kubernetes/
│   ├── namespaces/
│   ├── storage/
│   └── sample-app/
├── cloudnative-pg/
│   ├── operator/
│   ├── cluster/
│   └── backups/
├── argocd/
│   └── applications/
└── monitoring/
    ├── prometheus/
    └── grafana/
```

## 7. Success criteria

The lab is complete when we can demonstrate and document:

- Three PostgreSQL instances running on three different Kubernetes workers.
- One primary and two healthy standby replicas.
- Successful write and read-only connections through the appropriate services.
- Automatic primary failover after a controlled primary Pod failure.
- Successful planned switchover.
- Clear understanding of what happens when a worker and its local storage become unavailable.
- A verified backup and restore, including a PITR exercise.
- Argo CD managing the declarative configuration from this Git repository.
- Monitoring and a repeatable troubleshooting runbook.

## 8. Remote access from iPhone

We will reuse the remote-access approach from the previous Multipass K3s lab:

- iPhone and Mac connected to the same Tailscale network.
- SSH from iPhone to Mac using Termius.
- Run Multipass and Kubernetes commands on the Mac.
- Use SSH tunnels and Kubernetes port-forwarding for private dashboards or test services when needed.

The Mac must be powered on, awake, and connected to Tailscale. We will not expose the Kubernetes API, PostgreSQL, SSH, or dashboards directly to the public internet.

## 9. Lab operating principles

- Build and test incrementally; verify each phase before moving on.
- Keep manifests and documentation in Git.
- Never commit database passwords, private keys, kubeconfig files, or other credentials.
- Use disposable data for failure and recovery exercises.
- Capture actual command output and observed results; distinguish verified behavior from expected behavior.
- Check official documentation for version compatibility before upgrades or installation changes.
- Remember that this is a single-host learning environment, not production-grade HA or disaster recovery.

---

**Current backup/recovery status:** the one-time scheduled execution, separate-cluster physical restore, and isolated PITR test are complete and documented. No recurring ScheduledBackup is installed. WAL continuity is only partially evidenced; RPO/RTO and independent off-Mac DR remain unverified. See the authoritative [master test plan](docs/test-plan/master-ha-dr-test-plan.md) for the next execution sequence. Do not repeat completed restores or alter retained evidence clusters without an explicit cleanup decision.


## 10. Current build progress and verified configuration (19 December 2026)

This section records what has actually been created and verified so far. The values below are from the current lab session; do not treat planned resources as deployed.

### Mac host and Multipass

| Item | Verified value |
|---|---|
| Host | Intel MacBook Pro |
| CPU | 12 logical CPU cores |
| Installed RAM | 32 GiB |
| macOS filesystem | 932 GiB |
| Available disk at initial check | 642 GiB |
| Multipass | 1.17.2+mac (client and daemon matched) |

### VMs created so far

| VM | Current private IP | State | Allocation | K3s status |
|---|---|---|---|---|
| `k3s-server` | `192.168.252.5` | Running | 2 vCPU, 3 GB RAM, 20 GB disk | `Ready`, control plane |
| `k3s-worker1` | `192.168.252.6` | Running | 2 vCPU, 4 GB RAM, 20 GB disk | `Ready`, worker |
| `k3s-worker2` | `192.168.252.7` | Running | 2 vCPU, 4 GB RAM, 20 GB disk | `Ready`, worker |
| `k3s-worker3` | `192.168.252.8` | Running | 2 vCPU, 4 GB RAM, 20 GB disk | `Ready`, worker |

The K3s version reported by all four registered nodes is `v1.37.4+k3s1`. The server runs Ubuntu 24.04.5 LTS; the workers were launched from the Ubuntu 24.04 LTS image.

### Verified Kubernetes node output

The following was observed after worker 3 joined (full output also confirmed internal IPs and Ubuntu/container runtime details):

```text
NAME          STATUS   ROLES           VERSION
k3s-server    Ready    control-plane   v1.37.4+k3s1
k3s-worker1   Ready    <none>          v1.37.4+k3s1
k3s-worker2   Ready    <none>          v1.37.4+k3s1
k3s-worker3   Ready    <none>          v1.37.4+k3s1
```

The workers use the K3s server at `https://192.168.252.5:6443` to join. The K3s node token is stored on the server at `/var/lib/rancher/k3s/server/node-token`; retrieve it when needed and keep it secret. Never add the token to this repository, chat messages, shell transcripts committed to Git, or manifests.

### PostgreSQL placement and HA design

PostgreSQL will run **inside Kubernetes Pods on the three worker nodes**. It will not be installed directly on the Mac or on the K3s control-plane VM. CloudNativePG will manage the PostgreSQL Pods and their database roles.

Target placement across the three verified workers:

| Kubernetes worker | Planned PostgreSQL workload |
|---|---|
| `k3s-worker1` | One PostgreSQL instance (primary or standby) |
| `k3s-worker2` | One PostgreSQL instance (primary or standby) |
| `k3s-worker3` | One PostgreSQL instance (primary or standby) |

The intended CNPG cluster size is three instances: one primary and two streaming standby replicas. The primary is **not permanently assigned to worker 1**; it may be on any eligible worker. CNPG manages role changes and the `-rw` service follows the active primary. The `-ro` service is intended for read-only connections to eligible instances.

We will configure scheduling constraints (such as pod anti-affinity or topology spread) so that the three database instances are spread across the three workers. This placement is a target, not yet a verified deployment. Each database instance will have its own PVC. With the initial K3s local-path provisioner, those volumes are node-local; a Pod being rescheduled does not make its old local data automatically available on another worker.

### Current completion checklist

- [x] Multipass 1.17.2 client and daemon version checked.
- [x] Mac CPU, memory, and disk capacity recorded.
- [x] Ubuntu 24.04 K3s server VM created and verified.
- [x] K3s server installed and control-plane node reached `Ready`.
- [x] Worker 1 VM created, joined, and reached `Ready`.
- [x] Worker 2 VM created, joined, and reached `Ready`.
- [x] Worker 3 VM created, joined, and reached `Ready` (`192.168.252.8`).
- [x] All four Kubernetes nodes verified `Ready` with K3s `v1.37.4+k3s1`.
- [x] Default StorageClass and local-path provisioner inspected.
- [x] Isolated `storage-test` namespace created.
- [x] 1 GiB test PVC `postgres-storage-test` created.
- [x] Test Pod created and PVC reaches `Bound`.
- [x] Persistence verified by manually recreating the standalone test Pod; original marker file was readable.
- [x] Application `postgres` namespace created and verified `Active`.
- [x] CNPG operator 1.31.0 running and CRDs registered (Helm ownership/install issue remains unresolved).
- [x] Three-instance PostgreSQL cluster deployed; primary and two asynchronous standbys verified.



## 11. Storage validation log — 19 December 2026

This is an incremental record of the storage checks performed remotely from the iPhone using Termius SSH to the Mac. Multipass and K3s commands in this lab are run on the **Mac host**; the K3s CLI is invoked inside the server VM with `multipass exec k3s-server -- sudo k3s kubectl ...`.

### 11.1 Inspect the StorageClass

Command:

```bash
multipass exec k3s-server -- sudo k3s kubectl get storageclass
```

Observed output:

```text
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  58m
```

Interpretation:

- `local-path` is the default StorageClass.
- `rancher.io/local-path` is the provisioner used to create local volumes.
- `Delete` means the backing volume can be deleted when its PersistentVolume is released/deleted according to the provisioner's behavior. Do not use this test setup for valuable data.
- `WaitForFirstConsumer` delays volume binding/provisioning until a Pod using the PVC is scheduled. A newly created PVC can therefore correctly remain `Pending` until a consumer Pod exists.
- Volume expansion is not enabled (`false`).

### 11.2 Verify the local-path provisioner

Command:

```bash
multipass exec k3s-server -- sudo k3s kubectl get pods -A | grep -E 'local-path|storage'
```

Observed output:

```text
kube-system   local-path-provisioner-6bdf7ff66-q7xnb   1/1   Running   0   63m
```

Result: the local-path provisioner Pod was running and ready (1/1).

### 11.3 Create an isolated test namespace

Command:

```bash
multipass exec k3s-server -- sudo k3s kubectl create namespace storage-test
```

Observed output:

```text
namespace/storage-test created
```

The namespace is only for this storage experiment. The planned application namespace `postgres` has not been created yet.

### 11.4 Create a 1 GiB PersistentVolumeClaim

The PVC manifest used:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-storage-test
  namespace: storage-test
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
```

A first attempt to apply the file from the VM returned:

```text
error: the path "storage-test-pvc.yaml" does not exist
```

Reason: the YAML file had been created in the Mac host's working directory, while the `kubectl apply -f` command was executed inside the `k3s-server` VM. A file on the Mac host is not automatically present at the same path inside the VM.

The manifest was then piped directly from the Mac host into the K3s CLI, avoiding a file-copy step:

```bash
cat <<'EOF' | multipass exec k3s-server -- sudo k3s kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-storage-test
  namespace: storage-test
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
EOF
```

Observed result reported by the user: `persistentvolumeclaim/postgres-storage-test created`.

### 11.5 Check the PVC before creating a consumer Pod

Command:

```bash
multipass exec k3s-server -- sudo k3s kubectl get pvc -n storage-test
```

Observed output:

```text
NAME                    STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
postgres-storage-test   Pending                                      local-path     <unset>                 34s
```

Result: the PVC is currently `Pending`. This is expected at this stage because the StorageClass uses `WaitForFirstConsumer`; no Pod has yet been created to consume the claim. This is not, by itself, evidence of a provisioning failure.

### 11.6 Create a test Pod that mounts the PVC

The manifest below was applied successfully. Apply the following manifest from the Mac host (Termius SSH session):

```bash
cat <<'EOF' | multipass exec k3s-server -- sudo k3s kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: storage-test-pod
  namespace: storage-test
spec:
  containers:
    - name: nginx
      image: nginx:latest
      command: ["/bin/sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: postgres-data
          mountPath: /data
  volumes:
    - name: postgres-data
      persistentVolumeClaim:
        claimName: postgres-storage-test
EOF
```

Then verify the Pod and PVC:

```bash
multipass exec k3s-server -- sudo k3s kubectl get pod,pvc -n storage-test -o wide
```

Observed successful outcome: the test Pod reached `Running` on `k3s-worker3` and the PVC became `Bound`. If the Pod does not start or the PVC remains pending, inspect the Pod events and PVC details before proceeding:

```bash
multipass exec k3s-server -- sudo k3s kubectl describe pod storage-test-pod -n storage-test
multipass exec k3s-server -- sudo k3s kubectl describe pvc postgres-storage-test -n storage-test
```

The test file was written under `/data`, the standalone Pod was deleted, and a replacement Pod was manually created using the same PVC. The original file was then read successfully from the replacement Pod. Do not delete the PVC until you are finished with this lab evidence. Because the StorageClass reclaim policy is `Delete`, deleting the claim can also result in deletion of its backing local volume.

### Storage safety reminder

K3s local-path storage is local to the node where the volume is provisioned. It is suitable for this learning exercise, but it is not replicated/shared storage and does not provide storage-level high availability. The three PostgreSQL instances will need separate PVCs, and PostgreSQL replication—not a shared disk—will keep database copies synchronized. A worker failure and the availability of that worker's local data must be treated as a separate recovery scenario.


### 11.7 Storage test case results and evidence

This section records each test's purpose, procedure, evidence, and result. PVC binding confirms provisioning and attachment, but does not alone prove persistence after Pod replacement.

#### ST-01 — PVC waits for a consumer

- Objective: Verify the StorageClass WaitForFirstConsumer behavior.
- Procedure: Create the 1 GiB postgres-storage-test PVC before creating a consumer Pod; inspect it with kubectl get pvc -n storage-test.
- Expected: PVC remains Pending until a consumer Pod is scheduled.
- Evidence: The PVC initially showed Pending, with no volume assigned.
- Result: PASS. The observed behavior matched the configured binding mode.

#### ST-02 — Dynamic provisioning and volume attachment

- Objective: Verify that a Pod consuming the claim triggers volume provisioning and can mount it at /data.
- Verification command:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get pod,pvc -n storage-test -o wide
~~~

- Observed evidence:

~~~text
NAME                   READY   STATUS    RESTARTS   AGE   IP          NODE
pod/storage-test-pod   1/1     Running   0          27s   10.42.5.4   k3s-worker3

NAME                                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/postgres-storage-test   Bound    pvc-a26b3a5d-28aa-405b-bd19-ad3a0f4abe3c   1Gi        RWO            local-path
~~~

- Result: PASS. The Pod was Running on k3s-worker3 and the PVC was Bound to the listed 1 GiB volume.

#### ST-03 — Write and read data through the mounted PVC

- Objective: Verify that the container can write to and read from the mounted path.
- Command:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n storage-test storage-test-pod -- sh -c 'echo "K3s persistent storage test" > /data/persistence-check.txt && cat /data/persistence-check.txt'
~~~

- Observed output:

~~~text
K3s persistent storage test
~~~

- Result: PASS. The command successfully wrote and read the marker file through /data.

#### ST-04 — Data survives Pod deletion and recreation

- Objective: Verify that the file remains available after the original Pod is replaced while the same PVC is retained.
- Procedure:
  1. Delete only storage-test-pod. Do not delete the PVC.
  2. Reapply the same test Pod manifest from section 11.6, referencing postgres-storage-test.
  3. Wait for the replacement Pod to become Running.
  4. Read the marker file from the replacement Pod.
- Delete command:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl delete pod storage-test-pod -n storage-test
~~~

- Verification command after recreating the Pod:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n storage-test storage-test-pod -- cat /data/persistence-check.txt
~~~

- Expected output: K3s persistent storage test
- Deletion command was run and returned: pod "storage-test-pod" deleted from storage-test namespace.
- The same Pod manifest was reapplied, referencing the existing `postgres-storage-test` PVC.
- The replacement Pod reached `Running` on `k3s-worker3`; the PVC remained `Bound` to the same volume `pvc-a26b3a5d-28aa-405b-bd19-ad3a0f4abe3c`.
- Verification command:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n storage-test storage-test-pod -- cat /data/persistence-check.txt
~~~

- Observed output:

~~~text
K3s persistent storage test
~~~

- Result: PASS. The original marker file remained readable after Pod deletion and recreation while retaining the same PVC.

#### Storage test summary

| Test ID | Scenario | Result |
|---|---|---|
| ST-01 | PVC waits for first consumer | PASS |
| ST-02 | Dynamic provisioning and volume mount | PASS |
| ST-03 | Write/read file through mounted volume | PASS |
| ST-04 | Data persists after Pod recreation | PASS |

All four storage tests passed. These tests validate basic Kubernetes PVC provisioning, local-path volume mounting, and persistence across Pod recreation on the same node. They do not prove PostgreSQL replication, database failover, backup/restore, or storage availability after a worker-node failure. The test volume is node-local and was provisioned on k3s-worker3; do not assume its data can be mounted on another worker.

Safety: Keep the postgres-storage-test PVC intact until ST-04 is complete. The StorageClass reclaim policy is Delete, so deleting the PVC may delete its backing volume and test file.

### 11.8 Kubernetes Pod lifecycle: why the deleted test Pod did not return automatically

During the storage experiment, we deleted the Pod using the kubectl delete pod command. The observed output was:

~~~text
pod "storage-test-pod" deleted from storage-test namespace
~~~

The Pod did not automatically return. This is expected because we created it as a **standalone Pod** by applying a Pod manifest. No higher-level controller was configured to maintain a desired replica count.

#### Standalone Pod versus controller-managed Pods

Kubernetes controllers continuously compare actual cluster state with declared desired state. If a controller manages a workload, it can create a replacement Pod when one is deleted or becomes unhealthy.

| Workload type | What manages the Pod? | What happens when its Pod is deleted? |
|---|---|---|
| Standalone Pod (kind: Pod) | No Deployment, StatefulSet, or ReplicaSet controller | Kubernetes does not create a replacement Pod. |
| Deployment | Deployment controller creates/manages a ReplicaSet; ReplicaSet maintains the replica count | A replacement Pod is created to restore the desired count. |
| ReplicaSet | ReplicaSet controller | A replacement Pod is created to restore the desired count. |
| StatefulSet | StatefulSet controller | A replacement Pod is created with the same stable ordinal identity, subject to scheduling and storage constraints. |

A Deployment commonly manages stateless applications such as web servers. A StatefulSet is designed for workloads that need stable Pod identities and persistent-volume associations. For this lab, CloudNativePG will manage the PostgreSQL cluster and its database Pods; we will not manually build a PostgreSQL Deployment.

#### Why we intentionally used a standalone Pod for the storage test

The immediate goal is to isolate and understand PVC behavior:

1. Create a PVC.
2. Mount it in a Pod.
3. Write a marker file to the mounted directory.
4. Delete the Pod but keep the PVC.
5. Manually create a new Pod that references the same PVC.
6. Read the marker file from the new Pod.

This makes the storage experiment explicit: the Pod is replaceable, while the PVC is retained. If the file is still present after the new Pod mounts the claim, that demonstrates persistence across Pod replacement on this local-path volume.

**Important distinction:** A PVC preserves a claim to storage; it does not make node-local storage highly available. The test volume was provisioned on k3s-worker3. The data may not be available if that worker or its local disk is unavailable. Pod recreation on another node is not equivalent to a successful storage failover.

#### Key concepts learned

- **Pod lifecycle:** A Pod can be deleted and replaced; a Pod is not itself a durable database.
- **Desired state:** Controllers such as Deployments, ReplicaSets, and StatefulSets work to maintain the requested workload state.
- **Replica count:** A Deployment with three replicas asks Kubernetes to keep three matching Pods running; deleting one normally causes a replacement to be created.
- **Persistent storage:** A Pod can be replaced while its PVC remains, allowing a new Pod to mount the same claim when the storage topology permits it.
- **Database HA:** Recreating a Pod is not the same as PostgreSQL primary failover. CloudNativePG will manage PostgreSQL roles, replication, and failover in later phases.

ST-04 is now complete: the replacement Pod was Running on k3s-worker3, the PVC remained Bound to the same volume, and `/data/persistence-check.txt` returned `K3s persistent storage test`. This confirms persistence across Pod recreation for this node-local test volume. Keep the PVC if you want to retain the experiment evidence; deleting it may delete the backing volume.


## 12. Namespace preparation and CloudNativePG compatibility review — 19 December 2026

### Application namespace

Created the dedicated namespace for the future database resources:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl create namespace postgres
~~~

Observed result: `namespace/postgres created`.

Verified namespaces:

~~~text
NAME              STATUS
postgres          Active
storage-test      Active
~~~

The `storage-test` namespace remains separate for the completed PVC experiment. The `postgres` namespace is reserved for the PostgreSQL Cluster resource and related database resources. The CloudNativePG operator itself will be installed separately in `cnpg-system`.

### Operator compatibility review

- Current K3s node version observed in this lab: `v1.37.4+k3s1`.
- CloudNativePG 1.31.0 release date: 10 December 2026.
- The CloudNativePG 1.31.x supported-release information lists Kubernetes 1.35, 1.36, and 1.37 as supported.
- Planned operator installation: pinned official 1.31.0 release manifest, applied server-side. Operator installation is not yet complete at this point in the log.

Official references:

- https://cloudnative-pg.io/releases/cloudnative-pg-1-31.0-released/
- https://github.com/cloudnative-pg/cloudnative-pg/blob/main/docs/src/supported_releases.md
- https://cloudnative-pg.io/documentation/current/installation_upgrade/



### 12.1 CloudNativePG (CNPG) versus the CNPG operator

This distinction is important when learning how PostgreSQL is managed on Kubernetes.

#### What is CNPG?

**CNPG** is the short name for **CloudNativePG**. It is the open-source Kubernetes-native PostgreSQL project and solution. It provides the operator, PostgreSQL container images, Kubernetes resource definitions, and the automation used to manage PostgreSQL workloads.

CloudNativePG introduces a Kubernetes custom resource named \`Cluster\`. Instead of manually creating and wiring together PostgreSQL Pods, replication settings, and Services, we describe the desired database cluster in a declarative YAML manifest. The operator works to make the actual environment match that desired configuration.

#### What is an operator?

A Kubernetes **operator** is software that extends Kubernetes' normal controller pattern to manage a complex application. It understands application-specific operations and continuously observes resources, compares actual state with desired state, and takes action when they differ.

For a PostgreSQL database, this requires more than restarting a container. The management software must understand database roles, replication, recovery, and which instance should accept writes.

#### How CNPG and its operator relate

| Term | Meaning in this lab |
|---|---|
| CloudNativePG (CNPG) | The complete open-source project and PostgreSQL-on-Kubernetes solution. |
| CNPG operator | The controller software installed into Kubernetes. It watches CNPG resources and manages PostgreSQL clusters. |
| CNPG \`Cluster\` resource | The custom Kubernetes object (kind: \`Cluster\`) where we declare the desired PostgreSQL cluster configuration. |
| PostgreSQL instances | The actual PostgreSQL database processes running in Pods, managed by the operator. |

A simple analogy: **CNPG is the solution; the operator is its manager; the PostgreSQL instances are the database servers it manages.**

#### What the operator does for us

For this lab, the operator will manage tasks such as:

- Creating and maintaining the requested PostgreSQL instances.
- Initializing a primary and configuring standby replication.
- Monitoring cluster state and recovering failed database instances.
- Promoting a suitable standby during an automatic failover.
- Performing planned switchovers.
- Maintaining operator-managed read/write and read-only Services.
- Managing PVCs used for each PostgreSQL instance.
- Supporting declarative PostgreSQL configuration and backup/recovery workflows.

The operator does not make the underlying storage magically highly available. Our current \`local-path\` volumes are node-local, so storage recovery after a worker failure remains a separate concern and test.

#### Why the installation command installs an operator

The manifest we plan to apply is the official CloudNativePG release manifest:

\`\`\`bash
multipass exec k3s-server -- sudo k3s kubectl apply --server-side -f https://raw.githubusercontent.com/cloud-native-pg/cloud-native-pg/release-1.31/releases/cnpg-1.31.0.yaml
\`\`\`

This installs the operator and its supporting Kubernetes resources, including the custom resource definitions (CRDs) that teach the Kubernetes API about CNPG resources. It does **not** mean our PostgreSQL database cluster has already been created.

The planned namespace separation is:

- \`cnpg-system\`: runs the CloudNativePG operator Deployment, normally named \`cnpg-controller-manager\`.
- \`postgres\`: holds the PostgreSQL \`Cluster\` custom resource and the database resources managed for that cluster.

The operator is installed once for the Kubernetes cluster; it can manage PostgreSQL Cluster resources in the namespaces it watches, including our dedicated \`postgres\` namespace.

#### How the pieces fit together

\`\`\`text
Kubernetes cluster
|
+-- cnpg-system namespace
|   +-- CNPG operator (cnpg-controller-manager)
|       +-- watches CNPG resources through the Kubernetes API
|       +-- reconciles desired and actual database state
|
+-- postgres namespace
    +-- CNPG Cluster custom resource (desired configuration)
    +-- PostgreSQL instance Pod: primary
    +-- PostgreSQL instance Pod: standby
    +-- PostgreSQL instance Pod: standby
    +-- PVCs for database storage
    +-- operator-managed Services (-rw and -ro)
\`\`\`

For our target three-instance setup, we will declare three instances in the CNPG \`Cluster\` resource. The operator will manage one primary and two standby replicas, subject to successful scheduling, storage, and replication.

#### Installation and database deployment are separate steps

1. Install the CNPG operator and its CRDs.
2. Verify the operator Deployment is available and the Kubernetes API recognizes the CNPG \`Cluster\` kind.
3. Apply a CNPG \`Cluster\` manifest in the \`postgres\` namespace.
4. Verify the PostgreSQL Pods, PVCs, Services, primary role, and standby replication.

**Current status:** The CNPG operator is now verified as running (image version 1.31.0), its Deployment rollout succeeded, and the CNPG Cluster CRD is registered. The PostgreSQL cluster deployment is still pending. The Helm release itself was not successfully installed because Helm detected a pre-existing ConfigMap without Helm ownership metadata.

Official references:

- [CloudNativePG documentation](https://cloudnative-pg.io/documentation/)
- [CloudNativePG FAQ — why use an operator instead of a PostgreSQL container?](https://cloudnative-pg.io/docs/current/faq/)
- [CloudNativePG operator configuration and default namespace](https://cloudnative-pg.io/docs/current/operator_conf/)
- [CloudNativePG installation and upgrades](https://cloudnative-pg.io/documentation/current/installation_upgrade/)


## 13. CloudNativePG installation preparation and manifest URL troubleshooting — 19 December 2026

This section records CNPG installation preparation, the Helm ownership conflict, and subsequent discovery that the operator was already running. The operator is now verified independently of the failed Helm release installation. The origin and installation method of the pre-existing resources remain undetermined.

### 13.1 Initial official manifest URL returned HTTP 404

The first installation approach followed the documented server-side apply command for the pinned CNPG 1.31.0 release manifest:

```bash
multipass exec k3s-server -- sudo k3s kubectl apply --server-side -f https://raw.githubusercontent.com/cloud-native-pg/cloud-native-pg/release-1.31/releases/cnpg-1.31.0.yaml
```

Observed error:

```text
error: unable to read URL "https://raw.githubusercontent.com/cloud-native-pg/cloud-native-pg/release-1.31/releases/cnpg-1.31.0.yaml", server reported 404 Not Found, status code=404
```

To determine whether this was a Kubernetes fetch issue or whether the URL itself was unavailable, the URL was tested directly from the Mac host (Termius SSH session):

```bash
curl -I -L https://raw.githubusercontent.com/cloud-native-pg/cloud-native-pg/release-1.31/releases/cnpg-1.31.0.yaml
```

Observed response:

```text
HTTP/2 404
content-security-policy: default-src 'none'; style-src 'unsafe-inline'; sandbox
strict-transport-security: max-age=31536000
x-content-type-options: nosniff
x-frame-options: deny
x-xss-protection: 1; mode=block
```

**Diagnosis:** The raw GitHub URL itself returned HTTP 404 from the Mac host. This is not evidence of a K3s API or Kubernetes RBAC problem. No CNPG resources were successfully installed by this attempt. Do not keep retrying this URL unless the official release asset location is independently verified.

### 13.2 Helm installed inside the K3s server VM

Helm was selected as the alternative installation method using the official CloudNativePG Helm chart repository.

The Helm executable was installed inside the Ubuntu `k3s-server` VM at:

```text
/usr/local/bin/helm
```

Verification command, run from the Mac host:

```bash
multipass exec k3s-server -- helm version
```

Observed output:

```text
version.BuildInfo{Version:"v3.22.2", GitCommit:"408a02119ceab973b89c93f17bd2b00400dc9ae5", GitTreeState:"clean", GoVersion:"go1.26.11"}
```

**Result:** PASS. Helm is installed and executable inside `k3s-server`. Helm commands in the next steps are run against the K3s cluster from this VM.

### 13.3 Add the official CNPG Helm repository

Command:

```bash
multipass exec k3s-server -- helm repo add cnpg https://cloudnative-pg.github.io/charts
```

Observed user confirmation: `Cnpg added`.

The repository alias is `cnpg`; the chart repository URL is `https://cloudnative-pg.github.io/charts`.

### 13.4 Update Helm repository metadata

Command:

```bash
multipass exec k3s-server -- helm repo update
```

Observed user confirmation: `Updated`.

This refreshes the local Helm repository index so the available chart versions can be searched.

### 13.5 Inspect available CNPG chart versions

Command:

```bash
multipass exec k3s-server -- helm search repo cnpg/cloudnative-pg --versions
```

Relevant observed result:

```text
cnpg/cloudnative-pg     0.30.0          1.31.0          CloudNativePG Operator Helm Chart
cnpg/cloudnative-pg     0.29.2          1.30.2          CloudNativePG Operator Helm Chart
cnpg/cloudnative-pg     0.29.1          1.30.1          CloudNativePG Operator Helm Chart
cnpg/cloudnative-pg     0.29.0          1.30.0          CloudNativePG Operator Helm Chart
```

The selected chart is **0.30.0**, whose application version is **1.31.0**. The lab's K3s nodes run `v1.37.4+k3s1`; the earlier compatibility review recorded CNPG 1.31.x support for Kubernetes 1.37.

### 13.6 Helm installation attempt and existing-resource conflict

The next command provided for the user is:

```bash
multipass exec k3s-server -- helm upgrade --install cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace \
  --version 0.30.0
```

Command explanation:

- `helm upgrade --install`: install the release if it does not exist, or upgrade it if it already exists.
- `cnpg`: Helm release name.
- `cnpg/cloudnative-pg`: chart reference from the repository added above.
- `--namespace cnpg-system`: place the operator in its dedicated namespace.
- `--create-namespace`: create `cnpg-system` if it does not exist.
- `--version 0.30.0`: pin the chart version; its listed application version is CNPG 1.31.0.

**Historical status:** Helm v3.22.2 was verified; the CNPG chart repository was added and chart 0.30.0 / operator 1.31.0 was identified. The installation was later attempted and failed because an existing ConfigMap could not be imported into the Helm release. Subsequent inspection confirmed that a CNPG 1.31.0 operator was already running.

### 13.7 Verification steps after installation

After the Helm installation command completes, verify the release and operator workload. Run these individually and record the actual output:

```bash
multipass exec k3s-server -- helm list -n cnpg-system
```

```bash
multipass exec k3s-server -- sudo k3s kubectl get pods -n cnpg-system
```

```bash
multipass exec k3s-server -- sudo k3s kubectl rollout status deployment/cnpg-controller-manager -n cnpg-system
```

Then inspect the CNPG CRDs and confirm that Kubernetes recognizes the Cluster resource:

```bash
multipass exec k3s-server -- sudo k3s kubectl get crds | grep cnpg
```

```bash
multipass exec k3s-server -- sudo k3s kubectl api-resources --api-group=postgresql.cnpg.io
```

Do not proceed to creating the PostgreSQL `Cluster` custom resource until the operator Deployment is available and the CRD/API resource is present.

### 13.8 Initial verification checklist (superseded by section 13.10)

| Item | Status |
|---|---|
| Helm installed in `k3s-server` | Verified — v3.22.2 |
| CNPG Helm repository added | Confirmed |
| Helm repository index updated | Confirmed |
| Chart 0.30.0 / app version 1.31.0 found | Confirmed |
| Direct release manifest URL | HTTP 404 from Mac host |
| CNPG Helm release installed | Not installed; existing ConfigMap ownership conflict |
| Operator Pod and Deployment healthy | Verified — Pod 1/1 Running; Deployment 1/1 Available |
| CNPG Cluster CRD/API resource available | Verified — `clusters.postgresql.cnpg.io` present |
| PostgreSQL database cluster deployed | Not started |

**Updated next action:** Do not retry Helm or alter the existing ConfigMap yet. The operator and CRDs are already available; the next phase is to confirm operator health and plan the PostgreSQL `Cluster` resource.


### 13.9 Helm could not reach the Kubernetes API — kubeconfig not selected

The first attempt to install the CNPG Helm release was run without explicitly supplying the K3s kubeconfig:

```bash
multipass exec k3s-server -- helm upgrade --install cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace \
  --version 0.30.0
```

Observed error:

```text
Error: Kubernetes cluster unreachable: Get "http://localhost:8080/version": dial tcp [::1]:8080: connect: connection refused
```

**Diagnosis:** Helm started, but it did not find/use the K3s kubeconfig. When Helm has no Kubernetes connection configuration, it may attempt the default local endpoint at `http://localhost:8080`. The K3s server's kubeconfig is normally located at `/etc/rancher/k3s/k3s.yaml` inside the `k3s-server` VM.

The corrected attempt explicitly provided that kubeconfig and ran Helm with the required access:

```bash
multipass exec k3s-server -- sudo env KUBECONFIG=/etc/rancher/k3s/k3s.yaml /usr/local/bin/helm upgrade --install cnpg cnpg/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace \
  --version 0.30.0
```

This corrected command was subsequently run. It reached Kubernetes but failed because the existing `cnpg-default-monitoring` ConfigMap lacked Helm ownership metadata. See section 13.10 for the observed conflict and the later discovery that the CNPG operator was already running.

**Security note:** The K3s kubeconfig contains cluster credentials. Do not paste its contents into chat or commit it to GitHub.


### 13.10 Existing CNPG operator discovered; Helm ownership conflict — 20 December 2026

The Helm installation was retried with the K3s kubeconfig explicitly selected and with the repository configured for the same root user that runs Helm.

Root-user repository registration:

```bash
multipass exec k3s-server -- sudo env KUBECONFIG=/etc/rancher/k3s/k3s.yaml /usr/local/bin/helm repo add cnpg https://cloudnative-pg.github.io/charts
```

Observed output:

```text
"cnpg" has been added to your repositories
```

The chart search, using root's Helm configuration, confirmed:

```text
NAME                    CHART VERSION   APP VERSION     DESCRIPTION
cnpg/cloudnative-pg     0.30.0          1.31.0          CloudNativePG Operator Helm Chart
cnpg/cloudnative-pg     0.29.2          1.30.2          CloudNativePG Operator Helm Chart
```

The Helm installation command was then run:

```bash
multipass exec k3s-server -- sudo env KUBECONFIG=/etc/rancher/k3s/k3s.yaml /usr/local/bin/helm upgrade --install cnpg cnpg/cloudnative-pg \\
  --namespace cnpg-system \\
  --create-namespace \\
  --version 0.30.0
```

Observed error (key details):

```text
Release "cnpg" does not exist. Installing it now.
Error: Unable to continue with install: ConfigMap "cnpg-default-monitoring" in namespace "cnpg-system" exists and cannot be imported into the current release: invalid ownership metadata
```

Helm reported that the existing ConfigMap was missing these ownership fields:

- Label `app.kubernetes.io/managed-by=Helm`
- Annotation `meta.helm.sh/release-name=cnpg`
- Annotation `meta.helm.sh/release-namespace=cnpg-system`

The ConfigMap was inspected without dumping its full contents:

```bash
multipass exec k3s-server -- sudo k3s kubectl get configmap cnpg-default-monitoring -n cnpg-system
```

Observed:

```text
NAME                      DATA   AGE
cnpg-default-monitoring   1      24m
```

Its creation timestamp and labels were also checked:

```text
2026-12-20T04:54:10Z
{"cnpg.io/reload":""}
```

The ConfigMap's creator has not been identified. It was deliberately not deleted or relabeled.

#### 13.10.1 Existing operator workload found

Inspection of Pods, Deployments, and Services in `cnpg-system` showed:

```text
NAME                                           READY   STATUS    RESTARTS   AGE
pod/cnpg-controller-manager-7ddcbd45c5-54zn4   1/1     Running   0          28m

NAME                                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/cnpg-controller-manager   1/1     1            1           28m

NAME                           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/cnpg-webhook-service   ClusterIP   10.43.113.111   <none>        443/TCP   28m
```

The operator image was inspected:

```bash
multipass exec k3s-server -- sudo k3s kubectl get deployment cnpg-controller-manager -n cnpg-system -o jsonpath='{.spec.template.spec.containers[*].image}{"\\n"}'
```

Observed:

```text
ghcr.io/cloudnative-pg/cloudnative-pg:1.31.0
```

**Result:** The running operator image is CNPG 1.31.0, matching the application version associated with Helm chart 0.30.0. The presence of this Deployment predates the latest Helm attempt. Its original installation method/source has not yet been established; do not assume the failed Helm command created or manages it.

#### 13.10.2 CNPG CRDs registered

Command:

```bash
multipass exec k3s-server -- sudo k3s kubectl get crds | grep cnpg
```

The user confirmed that the output included these CRDs (the full output was longer):

- `backups.postgresql.cnpg.io`
- `clusterimagecatalogs.postgresql.cnpg.io`
- `clusters.postgresql.cnpg.io`
- `databaseroles.postgresql.cnpg.io`
- `databases.postgresql.cnpg.io`
- `failoverquorums.postgresql.cnpg.io`
- `imagecatalogs.postgresql.cnpg.io`
- `poolers.postgresql.cnpg.io`
- `publications.postgresql.cnpg.io`
- `scheduledbackups.postgresql.cnpg.io`
- `subscriptions.postgresql.cnpg.io`

The critical `clusters.postgresql.cnpg.io` CRD is present, so Kubernetes recognizes the CNPG Cluster custom resource type.

#### 13.10.3 Operator rollout verification

Command:

```bash
multipass exec k3s-server -- sudo k3s kubectl rollout status deployment/cnpg-controller-manager -n cnpg-system
```

User-confirmed result: **Rolled out** (successful rollout).

**Verified CNPG operator state:**

| Check | Result |
|---|---|
| Operator namespace | `cnpg-system` exists and contains the operator workload |
| Operator image | CNPG 1.31.0 |
| Controller Pod | 1/1 Running |
| Controller Deployment | 1/1 Available |
| Webhook Service | Present |
| CNPG Cluster CRD | Present |
| Operator rollout | Successful |
| Helm release `cnpg` | Not successfully installed; blocked by ConfigMap ownership conflict |
| PostgreSQL Cluster | Not created yet |

**Important operational decision:** Do not force Helm ownership metadata onto `cnpg-default-monitoring`, delete the ConfigMap, or reinstall the operator until its origin and current ownership are understood. The operator is already running and the CRDs are registered, so proceed with read-only checks and the PostgreSQL cluster preparation without disturbing the existing operator installation.

**Next phase:** Inspect the operator's installation metadata and current configuration as needed, then create a three-instance CNPG `Cluster` resource in the existing `postgres` namespace. Validate storage capacity and scheduling before applying it. PostgreSQL deployment and HA/failover tests remain pending.


## 14. Step 9 — Kubernetes Node Capacity and Current Usage

After restarting the lab, all four Multipass instances were confirmed Running:

```text
k3s-server   Running   192.168.252.5
k3s-worker1  Running   192.168.252.6
k3s-worker2  Running   192.168.252.7
k3s-worker3  Running   192.168.252.8
```

### 14.1 Allocatable resources

Command (run on the Mac host):

```bash
multipass exec k3s-server -- sudo k3s kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory
```

Verified output:

```text
NAME          CPU   MEMORY
k3s-server    2     3037820Ki
k3s-worker1   2     4003700Ki
k3s-worker2   2     4003700Ki
k3s-worker3   2     4003700Ki
```

Each node has 2 allocatable CPUs. The server has about 2.9 GiB allocatable memory; each worker has about 3.8 GiB. This is Kubernetes allocatable capacity, not current free memory.

### 14.2 Current resource usage

Command (run on the Mac host):

```bash
multipass exec k3s-server -- sudo k3s kubectl top nodes
```

Verified output:

```text
NAME          CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
k3s-server    40m          2%       1044Mi          35%
k3s-worker1   10m          0%       334Mi           8%
k3s-worker2   11m          0%       364Mi           9%
k3s-worker3   8m           0%       344Mi           8%
```

Interpretation:
- The control-plane node currently uses more memory because it runs Kubernetes control-plane services.
- The three worker nodes currently have relatively low resource usage.
- Plan to schedule the three PostgreSQL instances on the worker nodes, keeping the control-plane node available for cluster management.
- Use both allocatable capacity and live usage when setting PostgreSQL resource requests and limits. These usage figures are a snapshot and can change.

**Status:** Step 9.1 (allocatable capacity) PASS; Step 9.2 (current node usage) PASS. Next: plan PostgreSQL instance resource requests/limits and placement before creating the CNPG Cluster resource.


### 14.3 Node taint and scheduling eligibility check

Command (run on the Mac host):

```bash
multipass exec k3s-server -- sudo k3s kubectl describe nodes | grep -E 'Name:|Taints:'
```

Verified output:

```text
Name:               k3s-server
Taints:             <none>
Name:               k3s-worker1
Taints:             <none>
Name:               k3s-worker2
Taints:             <none>
Name:               k3s-worker3
Taints:             <none>
```

Interpretation:
- None of the four nodes currently has a taint that would repel ordinary Pods.
- The control-plane node is also eligible for ordinary workload scheduling; it is not automatically reserved for system workloads.
- For the PostgreSQL HA lab, we intend to place the three database instances on the three worker nodes. We will configure and verify placement explicitly rather than assume Kubernetes will spread them automatically.

**Status:** Step 10 taint inspection PASS. All four nodes report no taints.


### 14.4 PostgreSQL namespace recheck before database deployment

Command (run on the Mac host):

```bash
multipass exec k3s-server -- sudo k3s kubectl get namespace postgres
```

Verified output:

```text
NAME       STATUS   AGE
postgres   Active   10h
```

**Result:** PASS — the `postgres` namespace exists and is Active. This namespace is the intended location for the PostgreSQL Cluster resource and its database Pods.


### 14.5 CNPG operator Pod readiness check

Command (run on the Mac host):

```bash
multipass exec k3s-server -- sudo k3s kubectl get pods -n cnpg-system -o wide
```

Verified output:

```text
NAME                                       READY   STATUS    RESTARTS   AGE   IP          NODE          NOMINATED NODE   READINESS GATES
cnpg-controller-manager-7ddcbd45c5-54zn4   1/1     Running   0          10h   10.42.3.3   k3s-worker2   <none>           <none>
```

**Result:** PASS — the CNPG controller manager is Ready (1/1), Running, with zero restarts at the time of this check. The operator Pod is currently scheduled on `k3s-worker2`. This is separate from the three PostgreSQL database instances we will deploy in the `postgres` namespace.


## 15. CNPG Cluster API field checks and configuration reference — 20 December 2026

Before creating the PostgreSQL Cluster resource, we used Kubernetes \`kubectl explain\` against the installed CNPG API to inspect the fields supported by this cluster. These checks are read-only; they do not create or modify Kubernetes resources.

All commands below are run from the Mac host (Termius SSH session), with \`kubectl\` executed through the K3s server VM.

### 15.1 Confirm the Cluster specification

Command:

\`\`\`bash
multipass exec k3s-server -- sudo k3s kubectl explain cluster.spec --api-version=postgresql.cnpg.io/v1
\`\`\`

Observed API identity:

\`\`\`text
GROUP:      postgresql.cnpg.io
KIND:       Cluster
VERSION:    v1
FIELD:      spec <Object>
\`\`\`

The output confirmed that \`spec\` supports, among other fields:

| Field | Purpose |
|---|---|
| \`instances\` | Required number of PostgreSQL instances |
| \`affinity\` | Pod placement and anti-affinity rules |
| \`storage\` | Persistent volume claim configuration |
| \`resources\` | CPU and memory requests/limits for generated Pods |
| \`postgresql\` | PostgreSQL-specific configuration (to be inspected separately) |
| \`backup\` | Backup configuration |
| \`bootstrap\` | Initial cluster creation or recovery instructions |
| \`enablePDB\` | Controls operator-managed PodDisruptionBudget resources |
| \`enableSuperuserAccess\` | Controls operator handling of the superuser password |
| \`imageName\` | PostgreSQL container image |
| \`failoverDelay\` | Delay before triggering failover after primary health failure |

Important: the initial field listing is not the complete schema. Inspect nested fields with additional \`kubectl explain\` commands before using them.

### 15.2 Inspect storage configuration

Command:

\`\`\`bash
multipass exec k3s-server -- sudo k3s kubectl explain cluster.spec.storage --api-version=postgresql.cnpg.io/v1
\`\`\`

Fields confirmed:

| Field | Meaning |
|---|---|
| \`size\` | Requested storage size per PostgreSQL instance; required unless specified in the PVC template |
| \`storageClass\` | StorageClass used for generated PVCs; defaults to the cluster's default StorageClass when omitted |
| \`pvcTemplate\` | Template for customizing generated PersistentVolumeClaims |
| \`resizeInUseVolumes\` | Whether existing PVCs may be resized; defaults to true |

**Proposed lab values (not yet applied):**

\`\`\`yaml
storage:
  size: 5Gi
  storageClass: local-path
\`\`\`

With three instances, this requests three separate 5 GiB PVCs (15 GiB requested in total). The current \`local-path\` provisioner is node-local and has reclaim policy \`Delete\`; do not delete the database PVCs casually. PostgreSQL replication copies database changes between instances, but it does not make a node-local volume itself shared or portable.

### 15.3 Inspect resource requests and limits

Command:

\`\`\`bash
multipass exec k3s-server -- sudo k3s kubectl explain cluster.spec.resources --api-version=postgresql.cnpg.io/v1
\`\`\`

Fields confirmed:

- \`requests\`: minimum CPU and memory requested for scheduling.
- \`limits\`: maximum CPU and memory allowed.
- \`claims\`: resource claims; associated with Kubernetes Dynamic Resource Allocation and not needed for this basic lab.

**Proposed starting values per PostgreSQL instance (not yet applied):**

\`\`\`yaml
resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
\`\`\`

For three instances, the aggregate requests are 750 millicores (0.75 CPU) and 1.5 GiB memory. Requests affect scheduling; limits cap container usage. These are conservative learning-lab starting values, not production sizing. Check actual usage after deployment and adjust if needed.

### 15.4 Inspect Pod scheduling and anti-affinity

Command:

\`\`\`bash
multipass exec k3s-server -- sudo k3s kubectl explain cluster.spec.affinity --api-version=postgresql.cnpg.io/v1
\`\`\`

Fields confirmed:

| Field | Purpose |
|---|---|
| \`nodeSelector\` | Restricts Pods to nodes matching the specified labels |
| \`nodeAffinity\` | Expresses more flexible node placement rules |
| \`enablePodAntiAffinity\` | Enables CNPG's Pod anti-affinity behavior; enabled by default unless set to false |
| \`podAntiAffinityType\` | \`preferred\` or \`required\`; required is a hard scheduling constraint |
| \`topologyKey\` | Defines the topology boundary used for anti-affinity, such as \`kubernetes.io/hostname\` |
| \`additionalPodAffinity\` | Adds Pod affinity terms |
| \`additionalPodAntiAffinity\` | Adds or, when default anti-affinity is disabled, supplies Pod anti-affinity terms |
| \`tolerations\` | Allows Pods to schedule onto nodes with matching taints |

**Proposed lab values (not yet applied):**

\`\`\`yaml
affinity:
  enablePodAntiAffinity: true
  podAntiAffinityType: required
  topologyKey: kubernetes.io/hostname
  nodeSelector:
    cnpg-role: postgres-worker
\`\`\`

The custom node label \`cnpg-role=postgres-worker\` is intended to select the three worker nodes. The label alone does not spread Pods; anti-affinity is the separate rule that prevents two CNPG instances from sharing the same hostname topology.

With three instances and three eligible workers, the target is one instance per worker. Because the anti-affinity type is \`required\`, an instance can remain Pending if fewer than three eligible workers are available. This is an intentional availability-versus-placement trade-off for this exercise. Verify actual Pod placement after deployment; configuration intent is not proof of placement.

### 15.5 Field-check status and next inspection

| Check | Result |
|---|---|
| \`cluster.spec\` | Inspected successfully |
| \`cluster.spec.storage\` | Inspected successfully |
| \`cluster.spec.resources\` | Inspected successfully |
| \`cluster.spec.affinity\` | Inspected successfully |
| Proposed storage, resources, and scheduling YAML | Reference only; not applied |
| \`cluster.spec.postgresql\` | Not yet inspected |
| PostgreSQL Cluster resource | Not created |

Next read-only check:

\`\`\`bash
multipass exec k3s-server -- sudo k3s kubectl explain cluster.spec.postgresql --api-version=postgresql.cnpg.io/v1
\`\`\`

After reviewing the PostgreSQL-specific fields, assemble and review the complete manifest before applying it.

Official references:
- [CloudNativePG 1.31 API reference](https://cloud-native-pg.io/docs/1.31/cloudnative-pg.v1/)
- [CloudNativePG 1.31 quickstart](https://cloud-native-pg.io/docs/1.31/quickstart/)
- [CloudNativePG 1.31 scheduling](https://cloud-native-pg.io/docs/1.31/scheduling/)
- [CloudNativePG 1.31 resource management](https://cloud-native-pg.io/docs/1.31/resource_management/)
- [CloudNativePG 1.31 storage](https://cloud-native-pg.io/docs/1.31/storage/)


## 16. CloudNativePG (CNPG) setup and first PostgreSQL HA cluster — 20 December 2026

This section records the CNPG work completed after the Cluster API field-reference checks in Section 15. At the time this section was first written, the PostgreSQL Cluster custom resource had been created and readiness/Pod placement checks were still pending. Those subsequent checks are documented in Section 17: the cluster is healthy with three Ready instances, and the primary/standby placement and asynchronous streaming replication have been verified.

### 16.1 Lab goal and architecture

The first CNPG use case is a three-instance PostgreSQL cluster:

- One PostgreSQL primary and two standby instances, managed by CNPG.
- Three instances targeted across the three worker nodes.
- Persistent storage requested separately for each instance.
- CNPG-managed PostgreSQL replication and instance recovery/failover.
- Application database name: `app`.
- Application database owner: `app`.
- CNPG operator namespace: `cnpg-system`.
- PostgreSQL Cluster namespace: `postgres`.

The three-instance design is a lab exercise, not a production sizing recommendation. The K3s control-plane node is not selected for PostgreSQL because the worker nodes carry the custom label used by the Cluster manifest.

### 16.2 Helm and CNPG operator investigation

Helm was installed inside the `k3s-server` VM and verified:

```bash
multipass exec k3s-server -- helm version
```

Observed Helm version: `v3.22.2`.

The official CNPG Helm repository was added and updated. The chart search showed chart `0.30.0` for operator application version `1.31.0`.

The Helm install was attempted with the K3s kubeconfig and the `cnpg-system` namespace. Helm stopped because a ConfigMap named `cnpg-default-monitoring` already existed without Helm release ownership metadata. The ConfigMap was inspected and found to exist in `cnpg-system`; its original creator/owner was not established. **It was not deleted, forcibly adopted, or modified to fake Helm ownership.**

Read-only inspection showed that an operator was already running:

- Deployment: `cnpg-controller-manager` in `cnpg-system`.
- Image: `ghcr.io/cloudnative-pg/cloudnative-pg:1.31.0`.
- Operator Pod reached `1/1 Running`, with zero restarts, on `k3s-worker2`.
- CNPG CRDs, including `clusters.postgresql.cnpg.io`, were registered.
- Deployment rollout status completed successfully.

**Important installation status:** the operator is running and the CRDs are registered, but the attempted Helm release installation did not complete. The original installation method of the already-running operator remains unknown. Do not claim that Helm manages this operator release.

Useful checks:

```bash
multipass exec k3s-server -- sudo k3s kubectl get pods,deployments,services -n cnpg-system
multipass exec k3s-server -- sudo k3s kubectl get crds | grep cnpg
multipass exec k3s-server -- sudo k3s kubectl get deployment cnpg-controller-manager -n cnpg-system -o jsonpath='{.spec.template.spec.containers[*].image}{"\\n"}'
multipass exec k3s-server -- sudo k3s kubectl rollout status deployment/cnpg-controller-manager -n cnpg-system
```

### 16.3 Capacity and worker scheduling preparation

The four-node K3s cluster was checked for allocatable capacity and current usage. Each node has two allocatable CPUs. The control-plane node has less allocatable memory than the workers; the workers each have approximately 3.8 GiB allocatable memory. At the time of inspection, worker CPU and memory usage were low.

The node taint check showed no taints on the four nodes. The worker nodes were labelled for PostgreSQL scheduling with:

```text
cnpg-role=postgres-worker
```

The label is a Kubernetes scheduling selector only; it does not itself install CNPG, reserve resources, create storage, enable replication, or guarantee that instances are spread across workers. The Cluster manifest combines the label selector with required Pod anti-affinity to target one instance per worker hostname.

Check labels and actual placement with:

```bash
multipass exec k3s-server -- sudo k3s kubectl get nodes -L cnpg-role
multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -o wide
```

### 16.4 PostgreSQL namespace

The database namespace was created and verified:

```bash
multipass exec k3s-server -- sudo k3s kubectl create namespace postgres
multipass exec k3s-server -- sudo k3s kubectl get namespace postgres
```

Observed status: `Active`.

### 16.5 Application credentials Secret

A Kubernetes Secret named `app-db-secret` was created in namespace `postgres`. It contains two keys: `username` and `password`. The username is `app`.

The initial password used during the first creation was weak and was then replaced using a locally supplied stronger password with a client-side dry-run piped to `kubectl apply`. The actual password is intentionally not recorded in this README, this chat documentation, or any source-controlled manifest.

The Secret was verified without printing its contents:

```bash
multipass exec k3s-server -- sudo k3s kubectl get secret app-db-secret -n postgres
```

Observed result: Secret exists, type `Opaque`, with `DATA 2`.

Security reminders:
- Never paste the password into chat, terminal screenshots, issue trackers, or Git.
- Do not commit Secret YAML containing a real password.
- If the password is ever exposed, rotate it.
- The Cluster manifest references the Secret by name; it does not contain the password.

### 16.6 PostgreSQL Cluster manifest created on the Mac

A local file named `postgres-cluster.yaml` was created on the Mac host (not inside the Ubuntu VM). Its reviewed content was:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-ha
  namespace: postgres
spec:
  instances: 3

  bootstrap:
    initdb:
      database: app
      owner: app
      secret:
        name: app-db-secret
      encoding: UTF8
      dataChecksums: true

  storage:
    storageClass: local-path
    size: 5Gi

  resources:
    requests:
      cpu: "250m"
      memory: "512Mi"
    limits:
      cpu: "1"
      memory: "1Gi"

  affinity:
    enablePodAntiAffinity: true
    podAntiAffinityType: required
    topologyKey: kubernetes.io/hostname
    nodeSelector:
      cnpg-role: postgres-worker
```

Configuration notes:

- `instances: 3`: asks CNPG to manage three PostgreSQL instances.
- `bootstrap.initdb`: initializes a new database cluster.
- `database` and `owner`: create the initial application database and its owner.
- `secret.name`: points to the credentials Secret in the same namespace.
- `dataChecksums: true`: enables data-page checksums for corruption detection.
- `storage.size: 5Gi`: requests 5 GiB for each instance; three instances request approximately 15 GiB total.
- `storageClass: local-path`: uses the K3s default local-path provisioner explicitly.
- Resource requests and limits apply to each PostgreSQL instance Pod.
- `nodeSelector`: limits PostgreSQL Pods to nodes labelled `cnpg-role=postgres-worker`.
- `podAntiAffinityType: required` with hostname topology prevents two cluster instances from sharing one node. If fewer than three eligible workers are available, an instance may remain Pending rather than being co-located.

### 16.7 Server-side dry-run validation

The manifest was validated against the Kubernetes API and installed CNPG CRD without persisting the resource:

```bash
multipass exec k3s-server -- sudo k3s kubectl apply \\
  --dry-run=server -f - < postgres-cluster.yaml
```

Observed output:

```text
cluster.postgresql.cnpg.io/postgres-ha created (server dry run)
Warning: This cluster has no synchronous replication configured. A primary failure can cause data loss for transactions not yet replicated. Consider configuring .spec.postgresql.synchronous to protect against data loss.
```

Interpretation:
- Server-side schema/admission validation succeeded.
- The `created (server dry run)` message means the object was not persisted by this command.
- CNPG warned that synchronous replication was not configured. The initial lab configuration therefore uses asynchronous replication; a primary failure can result in loss of transactions not yet received by a standby.
- Synchronous replication is intentionally left for a later dedicated exercise. The warning is important and must not be mistaken for a validation failure.

### 16.8 Cluster resource applied

The manifest was then applied for real:

```bash
multipass exec k3s-server -- sudo k3s kubectl apply -f - < postgres-cluster.yaml
```

Observed output:

```text
Warning: This cluster has no synchronous replication configured. A primary failure can cause data loss for transactions not yet replicated. Consider configuring .spec.postgresql.synchronous to protect against data loss.
cluster.postgresql.cnpg.io/postgres-ha created
```

**Current confirmed state:** Kubernetes accepted and created the CNPG Cluster custom resource `postgres-ha` in namespace `postgres`. This output alone does not prove that all three PostgreSQL instances are ready, that PVCs are Bound, that replication is healthy, or that each Pod is on a different worker.

### 16.9 Next verification steps — not yet completed

Run the following one at a time and record the actual outputs:

1. Check CNPG Cluster status:

```bash
multipass exec k3s-server -- sudo k3s kubectl get cluster -n postgres
```

2. Inspect PostgreSQL Pods and their node placement:

```bash
multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -o wide
```

3. Inspect PVC provisioning:

```bash
multipass exec k3s-server -- sudo k3s kubectl get pvc -n postgres
```

4. Inspect CNPG Cluster details and events if readiness is delayed:

```bash
multipass exec k3s-server -- sudo k3s kubectl describe cluster postgres-ha -n postgres
```

Do not proceed to failover testing until the cluster is healthy and replication is confirmed. Do not delete PostgreSQL PVCs as part of troubleshooting.

### 16.10 Storage and availability caveats

The K3s `local-path` StorageClass uses node-local storage and has reclaim policy `Delete`. Each PostgreSQL instance receives its own PVC. PostgreSQL replication copies database changes between instances; it does not turn local disks into shared storage.

The earlier storage exercise proved that data survived deletion and recreation of a test Pod while reusing the same PVC. It did **not** prove recovery after loss of the worker or its local disk. For this CNPG lab:
- Do not casually delete the Cluster or its PVCs.
- A Pod restart and a worker/disk loss are different failure scenarios.
- Backups and restore testing will be needed for disaster recovery.
- Required anti-affinity may leave a replica Pending if a worker is unavailable.
- Asynchronous replication can lose recently committed transactions during failover.

### 16.11 Activity status summary

| Activity | Status |
|---|---|
| Helm installed and version checked | Completed |
| CNPG chart repository added and updated | Completed |
| Helm install attempt | Blocked by pre-existing ConfigMap ownership conflict |
| CNPG 1.31.0 operator found running | Verified |
| CNPG CRDs registered | Verified |
| Operator rollout | Completed |
| Worker capacity and taints checked | Completed |
| PostgreSQL worker labels prepared | Checked previously |
| `postgres` namespace | Created |
| `app-db-secret` | Created and verified |
| `postgres-cluster.yaml` | Created and reviewed |
| Server-side dry-run validation | Passed with asynchronous-replication warning |
| `postgres-ha` Cluster resource | Created |
| Three PostgreSQL instances ready | Not yet verified |
| PVCs Bound | Not yet verified |
| One instance per worker | Not yet verified |
| Replication health | Not yet verified |
| Failover test | Not yet performed |
| Backup/restore test | Not yet performed |
| Synchronous replication | Deferred |



## 17. Three-instance PostgreSQL HA cluster — healthy and streaming replication verified (20 December 2026)

This section records the successful deployment and the first direct PostgreSQL replication check. The latest user-provided output confirms all three CNPG instances are Ready, all three PVCs are Bound, and both standby servers are streaming asynchronously from the primary.

### 17.1 Final lab design

The four-node K3s lab consists of one control-plane VM and three PostgreSQL worker VMs. CNPG manages one PostgreSQL primary and two standby instances.

```text
Mac host (Multipass)
|
+-- k3s-server (192.168.252.5)
|     K3s control plane / kubectl access
|
+-- k3s-worker1 (192.168.252.6)
|     postgres-ha-1 — PRIMARY
|     PVC: postgres-ha-1 — 5Gi
|
+-- k3s-worker2 (192.168.252.7)
|     postgres-ha-2 — STANDBY
|     PVC: postgres-ha-2 — 5Gi
|
+-- k3s-worker3 (192.168.252.8)
      postgres-ha-3 — STANDBY
      PVC: postgres-ha-3 — 5Gi

PostgreSQL replication:
  postgres-ha-1  --->  postgres-ha-2
  postgres-ha-1  --->  postgres-ha-3
```

The worker nodes carry the label `cnpg-role=postgres-worker`. The Cluster resource uses this node selector plus required Pod anti-affinity on `kubernetes.io/hostname`, so each instance is placed on a separate worker. Each instance has its own 5Gi PVC using the `local-path` StorageClass.

### 17.2 Starting the existing lab after a shutdown

Run these commands on the **Mac host** (for example, in the Termius SSH session to the Mac). They start the existing Multipass VMs; they do not create new VMs.

Start all four VMs:

```bash
multipass start k3s-server k3s-worker1 k3s-worker2 k3s-worker3
```

A reusable Mac-host startup script for this lab:

```bash
#!/usr/bin/env bash
set -euo pipefail

NODES=(k3s-server k3s-worker1 k3s-worker2 k3s-worker3)

echo "Starting the existing K3s lab VMs..."
multipass start "${NODES[@]}"

echo
echo "VM status:"
multipass list

echo
echo "Waiting for all Kubernetes nodes to become Ready..."
multipass exec k3s-server -- sudo k3s kubectl wait \
  --for=condition=Ready nodes --all --timeout=180s

echo
echo "Kubernetes node status:"
multipass exec k3s-server -- sudo k3s kubectl get nodes -o wide

echo
echo "CNPG operator:"
multipass exec k3s-server -- sudo k3s kubectl get pods -n cnpg-system

echo
echo "PostgreSQL cluster:"
multipass exec k3s-server -- sudo k3s kubectl get cluster,pods,pvc -n postgres

echo
echo "Startup checks completed."
```

Save it on the Mac, for example as `start-cnpg-lab.sh`, then run:

```bash
chmod +x start-cnpg-lab.sh
./start-cnpg-lab.sh
```

K3s server and agent services are installed inside their respective VMs and normally start with the VMs. The script waits for Kubernetes nodes to become Ready and prints the CNPG/PostgreSQL status; it does not install or recreate the operator or database. If a VM is stopped rather than deleted, use `multipass start`. Do not run `multipass launch` for an existing VM.

### 17.3 Confirmed cluster health and Pod placement

Command:

```bash
multipass exec k3s-server -- sudo k3s kubectl get cluster,pods,pvc -n postgres -o wide
```

Observed Cluster status:

```text
NAME                                     AGE   INSTANCES   READY   STATUS                     PRIMARY
cluster.postgresql.cnpg.io/postgres-ha   26m   3           3       Cluster in healthy state   postgres-ha-1
```

Observed Pods:

```text
NAME            READY   STATUS    RESTARTS   AGE   IP          NODE
postgres-ha-1   1/1     Running   0          26m   10.42.1.4   k3s-worker1
postgres-ha-2   1/1     Running   0          13m   10.42.3.6   k3s-worker2
postgres-ha-3   1/1     Running   0          12m   10.42.5.8   k3s-worker3
```

Observed PVCs:

```text
NAME            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
postgres-ha-1   Bound    pvc-1ae36a8c-e7ba-4931-a52d-618806903bbe   5Gi        RWO            local-path
postgres-ha-2   Bound    pvc-c52a3695-264f-4ccd-a974-de4dd1338701   5Gi        RWO            local-path
postgres-ha-3   Bound    pvc-241b9a49-011c-47c3-bb9c-8608ca88b270   5Gi        RWO            local-path
```

Interpretation:
- CNPG reports `Cluster in healthy state`, with 3 desired and 3 ready instances.
- All three PostgreSQL Pods are Running with zero restarts.
- Each Pod is on a different worker, as designed.
- All three per-instance PVCs are Bound, each requesting 5Gi.
- This verifies Kubernetes/CNPG readiness and storage claims; replication was separately checked with PostgreSQL SQL below.

### 17.4 Verify streaming replication from the primary

Run this query against the primary instance, `postgres-ha-1`, in the `postgres` database:

```bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- \
  psql -U postgres -d postgres -c \
  "SELECT application_name, client_addr, state, sync_state FROM pg_stat_replication;"
```

Observed output:

```text
 application_name | client_addr |   state   | sync_state
------------------+-------------+-----------+------------
 postgres-ha-2    | 10.42.3.6   | streaming | async
 postgres-ha-3    | 10.42.5.8   | streaming | async
(2 rows)
```

Column meanings:

| Column | Meaning |
|---|---|
| `application_name` | Name of the connected standby, as identified by PostgreSQL |
| `client_addr` | Standby's Pod IP address connecting to the primary |
| `state` | Replication connection state; `streaming` means WAL changes are actively being streamed |
| `sync_state` | Replication acknowledgement mode; `async` means the primary does not wait for standby acknowledgement before committing |

**Result:** Both standbys are connected to the primary and report `streaming`. This is direct PostgreSQL evidence of streaming replication, not merely evidence that the Pods are Running.

### 17.5 Asynchronous replication caveat

Both replicas currently report `sync_state = async`. This is expected because synchronous replication has not been configured in the Cluster manifest. Asynchronous replication generally allows the primary to acknowledge transactions without waiting for standby confirmation. If the primary fails abruptly, transactions not yet received by a standby may be lost during promotion.

Synchronous replication and its availability/latency trade-offs are deferred to a later lab exercise. Do not describe this current configuration as zero-data-loss or synchronous HA.

### 17.6 Current progress and next test

| Activity | Status |
|---|---|
| Four-node Multipass/K3s lab | Running |
| CNPG 1.31.0 operator | Running; Helm ownership issue remains separately documented in Section 16 |
| Three-instance Cluster resource | Created |
| CNPG Cluster health | Healthy; 3/3 Ready |
| Primary identity | `postgres-ha-1` |
| Standby identities | `postgres-ha-2`, `postgres-ha-3` |
| One instance per worker | Verified |
| Three 5Gi PVCs | All Bound |
| Streaming replication | Verified for both standbys |
| Replication mode | Asynchronous |
| Application data insert/read replication test | Not yet completed |
| Primary failover exercise | Not yet performed |
| Backup and restore exercise | Not yet performed |
| Synchronous replication | Deferred |

The next planned exercise is to create a small test table and insert a row on the primary, then query a standby to verify that the row has replicated. That write/read test has **not** yet been confirmed completed. After that, inspect CNPG primary/standby services and plan a controlled failover exercise. Do not delete PostgreSQL PVCs during these tests.


## 18. PostgreSQL HA validation plan — use cases, failure scenarios, edge cases, and acceptance criteria

**Purpose:** Define the tests required to evaluate the availability, replication, recovery, and data-protection behavior of this CNPG lab. This is a test plan, not a claim that every scenario has already passed. Each test must be run deliberately, its actual output recorded, and its result marked PASS, FAIL, BLOCKED, or NOT RUN.

### 18.1 Current environment and important limitations

Current design:

- Four Multipass VMs: one K3s server/control plane and three worker nodes.
- CNPG operator version 1.31.0.
- PostgreSQL Cluster resource: `postgres-ha`, namespace `postgres`.
- Three instances, currently one primary and two asynchronous standbys.
- One instance per worker, enforced by worker node selector and required hostname anti-affinity.
- Three separate 5Gi PVCs using K3s `local-path`.
- The `local-path` StorageClass has reclaim policy `Delete`; the backing storage is node-local.
- The latest confirmed state is 3/3 instances Ready, all three PVCs Bound, and both standbys reporting `streaming` with `sync_state=async`.

These constraints affect what HA means in this lab:

1. **Asynchronous replication:** the primary does not wait for standby acknowledgement. A sudden primary failure can lose transactions that were committed on the primary but had not reached the promoted standby.
2. **Node-local storage:** a worker's local-path volume is not shared storage and does not automatically move to another worker if that worker or its disk is lost. PostgreSQL replicas have separate data volumes.
3. **Three workers are required by current hard placement rules:** if one worker is unavailable, there may be no eligible spare worker for a replacement instance. The remaining two database instances may still provide service, but the cluster cannot return to three instances until a suitable worker and storage are available.
4. **One lab is not a production SLA:** these exercises validate behavior in this specific environment. They do not prove protection against host loss, site loss, correlated failures, or all forms of data loss.

### 18.2 Test execution rules and safety gates

Before every disruptive test:

- Confirm the cluster is healthy and 3/3 Ready.
- Confirm which instance is primary and which are standbys.
- Confirm both standbys are streaming before recording a baseline.
- Insert a uniquely identifiable test marker and verify it on the primary and replicas where appropriate.
- Record timestamps, commands, outputs, Pod placement, PVC state, and any client-visible interruption.
- Decide in advance how to stop the test and how to recover.
- Run one failure scenario at a time. Restore a healthy baseline before proceeding to the next test.
- Do not delete PostgreSQL PVCs or PVs as a troubleshooting shortcut.
- Do not run simultaneous primary, worker, storage, or network failure tests.
- Do not assume that a Pod being Running means PostgreSQL is accepting connections or that replication is current.

**Baseline commands** (run from the Mac host):

```bash
# CNPG cluster status
multipass exec k3s-server -- sudo k3s kubectl get cluster postgres-ha -n postgres

# Pods, readiness, restart counts, and worker placement
multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -o wide

# Persistent volume claims
multipass exec k3s-server -- sudo k3s kubectl get pvc -n postgres

# CNPG operator health
multipass exec k3s-server -- sudo k3s kubectl get pods -n cnpg-system
```

**Replication baseline query** (run against the current primary; substitute the actual primary Pod name if it changes):

```bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- \
  psql -U postgres -d postgres -c \
  "SELECT application_name, client_addr, state, sync_state FROM pg_stat_replication;"
```

Do not hard-code `postgres-ha-1` in future automation: after failover, the primary may be a different instance. Discover the current primary from the CNPG Cluster status and/or the CNPG read-write Service endpoints before running primary-only commands.

### 18.3 Functional and replication use cases

| ID | Use case | Test activity | Acceptance evidence | Status |
|---|---|---|---|---|
| F-01 | Initial cluster health | Check CNPG Cluster, Pods, PVCs, and operator | Cluster healthy; 3/3 Ready; Pods Running; PVCs Bound | PASS — baseline observed |
| F-02 | Primary identification | Identify current primary using CNPG status and PostgreSQL role | One instance is primary; other two are standbys | Partially verified — primary reported as postgres-ha-1 |
| F-03 | Streaming replication | Query `pg_stat_replication` on primary | Two standbys show `state=streaming` | PASS — both observed |
| F-04 | Application write | Create a test table and insert a uniquely identified row through the primary/write endpoint | Insert succeeds and row can be read from primary | NOT RUN |
| F-05 | Replicated read | Query the same marker from each standby after allowing for replication delay | Marker appears on both standbys; record observed lag | NOT RUN |
| F-06 | Write endpoint routing | Connect through CNPG read-write Service and perform a write | Endpoint routes to current primary; write succeeds | NOT RUN |
| F-07 | Read-only endpoint routing | Connect through CNPG read-only or replica Service, as appropriate | Requests reach standby instances; read works; writes are rejected on a read-only standby endpoint | NOT RUN |
| F-08 | Role consistency | Inspect PostgreSQL recovery/role state on all instances | Exactly one writable primary; other instances are in recovery/standby mode | NOT RUN |
| F-09 | Replication lag | Inspect replay/receive positions and time/byte lag while generating test writes | Lag is measured and returns to an acceptable level after writes stop | NOT RUN |
| F-10 | Application reconnect | Keep a client session or simple loop running during a controlled switchover | Client detects connection interruption and reconnects to the new primary through the stable write endpoint | NOT RUN |

For F-04 and F-05, use a unique marker value (for example a timestamp or UUID) so the test can distinguish the current test row from previous runs. Do not use the standby to perform writes. Physical PostgreSQL standbys are read-only.

### 18.4 Pod and instance failure scenarios

| ID | Failure scenario | Controlled test | Expected behavior to verify | Safety / notes | Status |
|---|---|---|---|---|---|
| P-01 | Standby Pod deletion | Delete one standby Pod only | CNPG recreates the instance Pod; its existing PVC is reused; instance rejoins replication | Confirm target is a standby first. Never delete its PVC. | NOT RUN |
| P-02 | Primary Pod deletion | Delete the current primary Pod in a controlled window | Observe CNPG recovery/failover behavior; identify new primary; verify write endpoint and application reconnect | Disruptive. Record data marker before/after and measure outage. Do not assume outcome or zero data loss. | NOT RUN |
| P-03 | Standby PostgreSQL process/container restart | Use a controlled method supported by CNPG/Kubernetes and observe recovery | Instance returns Ready and resumes streaming | Avoid manually editing operator-managed Pod specs. | NOT RUN |
| P-04 | One standby unavailable | Make one standby unavailable using a controlled Pod-level test | Primary remains available; remaining standby stays connected; unavailable standby recovers when restored | Cluster is degraded while one replica is unavailable. | NOT RUN |
| P-05 | Both standbys unavailable | Only in a planned experiment, make both standbys unavailable | Determine whether primary continues to accept writes; observe degraded protection and recovery | High risk: no standby redundancy during test. Do not combine with primary failure. | NOT RUN |
| P-06 | Repeated instance restart | Restart one instance more than once, with health checks between attempts | CNPG converges back to healthy state without duplicate primary roles | Run only after single-restart behavior is understood. | NOT RUN |

A Pod deletion test is not the same as a worker loss test. When a Pod is recreated on the same worker and reuses the same PVC, the local-path data may remain available. That does not prove the volume can be recovered after the worker's local disk is lost.

### 18.5 Primary switchover and failover scenarios

| ID | Scenario | Test activity | Acceptance evidence | Status |
|---|---|---|---|---|
| HA-01 | Planned switchover | Use the supported CNPG switchover procedure to promote a healthy standby | New primary is identified; old primary rejoins as standby; exactly one primary exists; replication resumes | NOT RUN |
| HA-02 | Unplanned primary failure | Simulate a controlled primary instance failure after baseline and backup checks | CNPG detects failure and promotes an eligible standby; stable write endpoint follows the new primary | NOT RUN |
| HA-03 | Primary returns after failover | Restore the former primary instance | Former primary safely rejoins as standby or is recovered by CNPG; no split-brain / two writable primaries | NOT RUN |
| HA-04 | Failover with replica lag | Generate writes and observe replication lag before a planned failure simulation | Record which marker transactions survived; quantify possible asynchronous data loss | NOT RUN |
| HA-05 | Failover when one standby is unavailable | First make one standby unavailable, then perform a separately approved primary-failure test | Remaining eligible standby behavior and recovery are documented | NOT RUN |
| HA-06 | No eligible standby | In a disposable/recoverable test window, make standbys unavailable and observe behavior | Document whether the cluster remains unavailable for writes rather than promoting an unsafe/absent candidate | NOT RUN |

For every failover test, record: failure start time, detection time, promotion time, new primary, write endpoint recovery time, client error window, last committed marker visible after promotion, and time until all instances are healthy again.

**Asynchronous replication warning:** a standby can be behind the primary at failure time. Do not define success as “no data loss” unless the test proves it for the exact failure and workload. A successful promotion and resumed writes can coexist with loss of recent asynchronous transactions.

### 18.6 Worker, node, and scheduling edge cases

| ID | Scenario | Test activity | What to verify | Safety / limitation | Status |
|---|---|---|---|---|---|
| N-01 | Worker cordon | Cordon one worker without deleting Pods | Observe scheduling eligibility and whether any replacement can be scheduled | Existing Pod stays on its node; cordon does not itself move it. | NOT RUN |
| N-02 | Worker drain | Drain a worker only after reviewing PDB, local storage, and CNPG behavior | Observe eviction handling, Pod replacement, and PVC attachment/provisioning | A local-path PVC is node-local; replacement may remain Pending if its volume cannot be used elsewhere. Do not force deletion. | NOT RUN |
| N-03 | Worker VM stop/restart | Only after backup and recovery plan, stop one worker VM and observe cluster behavior; restore it afterward | Remaining database service, affected instance state, local volume recovery, and replica rejoin | Disruptive. A stopped VM makes its local disk unavailable. Do not combine with another failure. | NOT RUN |
| N-04 | Worker permanently lost | Model loss of one worker/disk in a separate disposable or restored lab | Demonstrate recovery from replica/backup and provision replacement capacity | Current local-path setup does not provide portable shared storage. Do not destroy the only copy of data. | BLOCKED — requires a safe recovery plan |
| N-05 | One eligible worker missing | Temporarily remove/disable one worker from scheduling in a controlled test | Required anti-affinity prevents co-location; replacement instance may remain Pending | This is an intentional scheduling constraint. | NOT RUN |
| N-06 | Node label removed | Remove `cnpg-role=postgres-worker` from one worker only during a planned test | Existing Pod placement and future scheduling behavior are observed; restore label afterward | Do not remove labels from all workers. | NOT RUN |
| N-07 | Resource pressure | In a controlled test, observe scheduling and Pod behavior under CPU/memory pressure | Pod conditions, events, throttling/OOM behavior, and recovery are recorded | Do not intentionally exhaust the Mac host or all worker memory. | NOT RUN |
| N-08 | Worker returns | Restart/re-enable a previously unavailable worker | Node becomes Ready; instance recovers/rejoins; cluster returns to 3/3 Ready | Depends on local PVC and database recovery state. | NOT RUN |

Because the current affinity uses `podAntiAffinityType: required` and only three nodes are labelled as eligible, losing one worker can prevent a replacement instance from scheduling. Consider whether a fourth eligible worker or a different storage architecture is needed for stronger node-failure recovery.

### 18.7 Storage and data-protection edge cases

| ID | Scenario | Test activity | Expected evidence / learning | Safety | Status |
|---|---|---|---|---|---|
| S-01 | PVC binding | Inspect all instance PVCs | Each instance has its own Bound PVC | Already verified in baseline. | PASS |
| S-02 | Pod recreation with same PVC | Recreate a non-production test Pod using its existing PVC and verify a marker | Data survives Pod recreation when the same volume remains available | Prior storage-test namespace demonstrated this for a separate test PVC; not a worker-loss test. | PASS — separate storage test |
| S-03 | PVC capacity | Monitor PVC usage and available filesystem space | Alert/threshold behavior and capacity headroom are understood | Do not fill production-like database volumes to 100%. | NOT RUN |
| S-04 | Disk full | Simulate only in a disposable environment with a recovery path | PostgreSQL behavior, write failures, alerts, and recovery after space is restored | Do not fill the actual database PVCs in this lab. | BLOCKED — needs disposable test storage |
| S-05 | PVC accidentally deleted | Document the effect of deleting a CNPG-managed PVC under this StorageClass | Understand reclaim policy and data-loss consequences | **Do not perform against this cluster.** Reclaim policy is Delete. | DOCUMENTED — destructive test prohibited |
| S-06 | Worker local disk loss | Restore a database instance after losing its node-local volume | Recovery from a surviving replica or backup is demonstrated | Requires a planned recoverable environment; local-path is not replicated storage. | NOT RUN |
| S-07 | Backup creation | Configure a supported CNPG backup destination and take a backup | Backup completes and is discoverable outside the worker's local disk | Backup destination and credentials must be configured first. | NOT RUN |
| S-08 | Backup restore | Restore into a separate Cluster/resource name and namespace where appropriate | Restored database opens and contains expected marker data | Never restore over the only working cluster. | NOT RUN |
| S-09 | Point-in-time recovery (PITR) | Configure base backup plus WAL archive, then restore to a chosen time | Restored data matches the expected point in time | Requires tested backup/WAL retention and external destination. | NOT RUN |
| S-10 | Backup destination unavailable | Temporarily make backup storage unreachable in a controlled test | Database remains available; backup failure is detected and alerted; retry/recovery is understood | Do not treat successful database replication as a backup. | NOT RUN |

A standby is not a backup. Replication can copy accidental deletes, corrupt writes, or unwanted schema changes to the standbys. Independent backups and restore tests are required for recovery from logical mistakes and broader infrastructure loss.

### 18.8 Operator, Kubernetes, network, and maintenance edge cases

| ID | Scenario | Test activity | What to verify | Safety / notes | Status |
|---|---|---|---|---|---|
| O-01 | CNPG operator Pod restart | Restart the operator Pod in a controlled window | Existing PostgreSQL processes continue; operator returns and reconciles resources | Do not delete Cluster or PVC resources. | NOT RUN |
| O-02 | Operator temporarily unavailable | Scale/stop operator only with a documented recovery procedure | Existing database behavior and delayed reconciliation are understood | Management/recovery actions may be delayed while operator is down. | NOT RUN |
| O-03 | Operator restored | Restore operator and inspect Cluster status/events | Reconciliation resumes; cluster converges to desired state | Verify operator version and deployment source. | NOT RUN |
| O-04 | K3s server/control-plane restart | Restart control-plane VM during a planned maintenance window | API availability interruption, existing DB process behavior, and recovery after API returns | Do not combine with worker or primary failure. | NOT RUN |
| O-05 | Network interruption between instances | Use a controlled, reversible network fault in a disposable test | Replication disconnect, detection, reconnection, and recovery are observed | Do not improvise firewall rules on the only working cluster. | NOT RUN |
| O-06 | DNS/service discovery | Resolve CNPG Services and connect through them | Stable service names work after primary changes | Record actual Service names and endpoints before testing. | NOT RUN |
| O-07 | Rolling maintenance | Perform a supported CNPG/Kubernetes maintenance action one instance at a time | Service remains available within expected constraints; replicas recover between steps | Confirm healthy replicas and backup first. | NOT RUN |
| O-08 | PodDisruptionBudget | Inspect PDB and attempt a controlled voluntary disruption | Eviction protection behaves as configured | PDB does not protect against involuntary node/power failure. | NOT RUN |
| O-09 | Certificate/TLS behavior | Inspect configured client/server TLS and test a verified TLS connection | Encryption and certificate validation work as configured | TLS has not yet been configured/verified in this lab. | NOT RUN |
| O-10 | Credentials rotation | Rotate application credentials using a supported procedure and reconnect clients | Old/new credential behavior and application reconnection are verified | Do not print or commit secret values. | NOT RUN |

The Helm installation attempt previously encountered a ConfigMap ownership conflict. The CNPG operator is running, but the Helm release was not successfully installed/managed. Before an operator upgrade or lifecycle test, establish the actual installation ownership and management method. Do not delete or forcibly adopt the pre-existing monitoring ConfigMap.

### 18.9 Synchronous replication comparison exercise

The current cluster is asynchronous. A separate future exercise can configure CNPG synchronous replication and compare behavior.

| ID | Comparison | Evidence to collect | Status |
|---|---|---|---|
| SY-01 | Confirm synchronous configuration | Inspect the applied Cluster configuration and PostgreSQL replication state | NOT RUN |
| SY-02 | Normal write latency | Measure application write latency before and after enabling synchronous mode | NOT RUN |
| SY-03 | One synchronous standby unavailable | Observe write availability and behavior according to configured synchronous policy | NOT RUN |
| SY-04 | Primary failure | Compare promoted data and acknowledged marker transactions against the asynchronous baseline | NOT RUN |
| SY-05 | Restore synchronous quorum | Restore standby availability and verify the configured synchronous state | NOT RUN |

Synchronous replication can reduce the risk of losing acknowledged transactions, but it can also affect write availability and latency when the required synchronous standby is unavailable. The exact protection depends on the configured policy and failure scenario; do not assume it automatically guarantees zero data loss in every situation.

### 18.10 HA measurements to capture

For each applicable test, record these measurements:

| Metric | How to measure |
|---|---|
| Failure detection time | Failure start timestamp to CNPG/Kubernetes detection or status change |
| Promotion time | Failure start timestamp to confirmed new primary |
| Recovery time | Failure start timestamp to application writes succeeding through the stable write endpoint |
| Replica recovery time | Failure/restore start to standby reporting streaming and cluster returning to 3/3 Ready |
| Data loss window | Compare uniquely identified committed markers before failure with rows present after promotion |
| Replication lag | Capture WAL receive/replay positions and lag while generating writes |
| Client impact | Connection errors, failed requests, retries, and time until successful reconnect |
| Storage recovery | PVC state, volume identity, mount status, and whether original data is available |
| Operator recovery | Operator Pod status and time until reconciliation returns to normal |

Do not set arbitrary production-grade RTO/RPO claims from this lab. First measure repeatable results, then define realistic lab objectives. RPO concerns the amount of data that could be lost; RTO concerns how long service takes to recover.

### 18.11 Overall acceptance criteria for this lab

The lab can be described as having **basic PostgreSQL HA behavior demonstrated** only after the applicable core tests below have passed and their outputs have been saved:

- [ ] Three instances healthy and distributed across three workers.
- [x] Three separate PVCs Bound.
- [x] Both standbys report streaming from the primary.
- [ ] Test write succeeds through the stable primary/write endpoint.
- [ ] Test row is visible on both standbys after replication.
- [ ] Planned switchover completes and exactly one primary remains.
- [ ] Application reconnects through the stable write endpoint after role change.
- [ ] Controlled primary failure and automatic recovery behavior are documented.
- [ ] Former primary safely rejoins as a standby.
- [ ] Backup is stored outside the worker-local storage.
- [ ] Restore into a separate target succeeds and contains expected data.
- [ ] Limitations from async replication and local-path storage are explicitly recorded.

The checked items above reflect only results already demonstrated in this lab. All unchecked items remain planned/not yet proven.

### 18.12 Test result log template

For every scenario, append a record using this format:

```text
Test ID:
Date/time:
Pre-test cluster state:
Failure or action introduced:
Exact command(s):
Observed output:
Primary before:
Primary after:
Standby/replication state:
PVC/storage state:
Application impact:
Data marker result:
Recovery duration:
Result: PASS / FAIL / BLOCKED / NOT RUN
Notes and follow-up:
```

**Recommended test order:** finish the simple write/read replication test first; verify stable CNPG Services and application connectivity; test a standby Pod restart; test planned switchover; test controlled primary failure; then test backup/restore. Leave worker/disk-loss, network partition, storage exhaustion, and other destructive scenarios until a separate recovery plan and safe test target exist.


## 19. PostgreSQL disaster recovery (DR) strategy and validation plan

**Purpose:** Define how the lab will recover PostgreSQL data and service after failures that cannot be solved by ordinary Pod restart, replica promotion, or Kubernetes reconciliation. This section is a plan. Backup configuration, restore procedures, and DR drills are **not yet implemented or passed** unless a later test record explicitly says otherwise.

### 19.1 HA versus disaster recovery

High availability (HA) and disaster recovery (DR) solve related but different problems:

| Capability | HA | DR |
|---|---|---|
| Primary Pod fails | Promote/recover using a healthy standby | May not require DR if HA succeeds |
| Worker becomes unavailable | Continue with surviving instances, subject to placement/storage constraints | Restore/rebuild if local data cannot be recovered |
| Accidental table or row deletion | Replication can copy the deletion to standbys | Restore backup/PITR to recover earlier data |
| All database instances or volumes lost | HA replicas are no longer sufficient | Restore from independent backup and archived WAL |
| Kubernetes cluster lost | Existing database may be unavailable | Rebuild platform and restore PostgreSQL |
| Site/host/storage failure | Depends on failure domain | Recover from backup stored outside that failure domain |

**Key rule:** PostgreSQL streaming replication is not a backup. Replicas can faithfully reproduce accidental deletes, malicious changes, and logical corruption. DR requires independent backups and, for point-in-time recovery, WAL archiving.

### 19.2 DR goals and recovery objectives

Before implementing backups, choose measurable recovery objectives. Do not claim an RPO/RTO until the restore drills demonstrate it.

| Objective | Meaning | Initial lab target |
|---|---|---|
| RPO (Recovery Point Objective) | Maximum acceptable amount of data/time that may be lost | TBD — choose after backup/WAL schedule is designed |
| RTO (Recovery Time Objective) | Maximum acceptable time to restore service | TBD — measure during restore drills |
| Backup retention | How long base backups and WAL are retained | TBD |
| Backup frequency | How often a recoverable base backup is taken | TBD |
| WAL archive delay | Maximum acceptable delay before WAL is safely archived | TBD |
| Backup location | Independent destination outside the K3s worker local disks | To be selected and configured |
| Restore scope | Database-only, namespace/cluster, or full platform rebuild | Document and test each required scope |

For every drill, record the actual recovery point (latest transaction/marker recovered) and elapsed time until the application can successfully connect and read/write.

### 19.3 Proposed DR architecture

Target design for the next stage:

```text
                    Primary K3s / CNPG environment
                 +----------------------------------+
                 | postgres-ha                      |
                 |                                  |
                 | Primary ---> Standby 1           |
                 |        \\--> Standby 2            |
                 |                                  |
                 | Base backups + WAL archive       |
                 +----------------+-----------------+
                                  |
                                  | encrypted backup transfer
                                  v
                 +----------------------------------+
                 | Independent backup destination   |
                 | S3-compatible object storage     |
                 |                                  |
                 | Base backups                     |
                 | WAL archive                      |
                 | Retention / lifecycle policy     |
                 +----------------+-----------------+
                                  |
                       Restore during DR event
                                  |
                                  v
                 +----------------------------------+
                 | Recovery target                  |
                 | New/rebuilt K3s + CNPG cluster   |
                 | Restore to selected recovery time|
                 +----------------------------------+
```

Design principles:

- Keep backups outside the PostgreSQL Pods, PVCs, and worker-local disks.
- Prefer a separate failure domain/account and, when required, a separate region for stronger disaster isolation.
- Store both base backups and the WAL required to recover to the target time.
- Protect backup data with encryption in transit and at rest, restricted IAM/credentials, and access logging.
- Keep Kubernetes manifests, CNPG configuration, and recovery instructions in version control, but never commit passwords, access keys, or unencrypted Secret values.
- Back up or securely escrow the credentials and configuration needed to decrypt and restore backups. A backup that cannot be decrypted is not a usable backup.
- Apply retention and lifecycle policies only after verifying restore requirements; do not expire WAL needed by retained recovery points.
- Monitor backup success, WAL archive health, destination capacity, and age of the latest recoverable backup.
- Consider immutable or deletion-protected backup retention to reduce ransomware and accidental-deletion risk.

The exact object-storage provider, bucket, region, IAM role/policy, encryption key, and retention schedule are not selected in this plan. They must be chosen and documented before implementation. Do not put credentials in this README.

### 19.4 Backup and WAL protection use cases

| ID | DR use case | Planned implementation/test | Acceptance evidence | Status |
|---|---|---|---|---|
| DR-01 | Configure backup destination | Configure a supported CNPG backup method and independent object-storage destination | CNPG configuration references the intended destination without exposing credentials | NOT RUN |
| DR-02 | Base backup | Take an initial full/base backup | Backup completes and object is visible in the independent destination | NOT RUN |
| DR-03 | WAL archiving | Enable and verify continuous WAL archiving | New WAL segments are archived; archive status and errors are observable | NOT RUN |
| DR-04 | Backup schedule | Configure recurring backups | Scheduled backup runs complete within the intended interval | NOT RUN |
| DR-05 | Retention | Configure backup/WAL retention | Required recovery points remain available; expired data is removed only according to policy | NOT RUN |
| DR-06 | Backup encryption | Verify encryption at rest and transport protection | Storage-side encryption and TLS are verified; keys are recoverable by authorized operators | NOT RUN |
| DR-07 | Credential/access failure | Use an intentionally invalid credential only in a safe test configuration | Backup failure is detected and surfaced; correct credentials restore operation | NOT RUN |
| DR-08 | Destination unavailable | Make destination unreachable only in a controlled test | Archive/backup failure is detected; backlog and recovery after destination returns are measured | NOT RUN |
| DR-09 | Backup integrity | Validate backup metadata and perform a real restore | Restore completes and application-level data checks pass | NOT RUN |
| DR-10 | Independent copy | Copy/replicate backups to a second account or region if required | Independent copy is discoverable and restorable without relying on the primary environment | NOT RUN |

A successful backup command or an object appearing in storage is not enough. A backup is considered validated only after a restore test and database/application integrity checks.

The BARMAN-01 through BARMAN-08 entries in Section 22 are the execution checklist for the hands-on Barman lab. They are separate from the broader DR use cases below. Keep every item at NOT RUN until its acceptance evidence is captured. For WAL validation, record both successful object upload and the ability to use the archived WAL during an actual restore; do not infer recoverability from an archive-status condition alone.

### 19.5 Restore scenarios and disaster edge cases

| ID | Disaster scenario | Recovery exercise | Acceptance evidence | Safety / notes | Status |
|---|---|---|---|---|---|
| DR-11 | Accidental row/table deletion | Restore to a separate cluster at a point before the deletion; recover required data | Deleted data is recovered and validated without overwriting the current cluster | Requires base backup plus required WAL; NOT RUN |
| DR-12 | Logical corruption / bad deployment | Restore to a clean target and compare application data | Known-good recovery point is usable and data checks pass | Replication alone cannot undo replicated corruption; NOT RUN |
| DR-13 | Primary and both standbys lost | Build a replacement target and restore from independent backup | Database becomes Ready and expected marker data is present | Requires backup destination independent of lost workers; NOT RUN |
| DR-14 | Worker and local disk lost | Replace worker/storage and recover the affected instance from a surviving replica or backup | Cluster returns to desired instance count and all roles/replication are healthy | Current local-path volume is node-local; NOT RUN |
| DR-15 | All K3s VMs lost | Recreate K3s infrastructure, reinstall compatible CNPG operator/CRDs, and restore PostgreSQL | Application can reconnect to recovered database; manifests and backup are sufficient | Requires a documented rebuild procedure; NOT RUN |
| DR-16 | Mac host lost | Rebuild on another host and restore from independent copies | No dependency on the original Mac's local Multipass disks or only copy of configuration | NOT RUN |
| DR-17 | Backup bucket/object deleted | Recover from protected/replicated backup copy if configured | Backup copy remains available and restore succeeds | Requires independent copy and deletion protection; NOT RUN |
| DR-18 | Encryption key/credential unavailable | Exercise secure credential recovery process | Authorized operator can retrieve key/credentials and restore data | Never test by deleting the only production key; NOT RUN |
| DR-19 | Restore to earlier timestamp (PITR) | Select a target time before a known marker/change and restore into a separate Cluster | Data before target exists; changes after target are absent as expected | Requires valid base backup and continuous WAL; NOT RUN |
| DR-20 | Restore to a new namespace/cluster name | Restore without replacing the source Cluster | Source remains healthy and restored target can be queried independently | Preferred first restore exercise; NOT RUN |
| DR-21 | Restore version compatibility | Restore using a compatible CNPG/PostgreSQL version and document upgrade path separately | Restore succeeds with supported versions and documented compatibility | Do not mix restore and major-version upgrade in the first drill; NOT RUN |

### 19.6 DR runbooks to create

Create and test these runbooks as the implementation evolves:

1. **Backup failure runbook:** identify failed backup/WAL archive, inspect CNPG status and logs, verify destination permissions/capacity/network, repair access, and confirm archiving resumes.
2. **Point-in-time recovery runbook:** choose a recovery timestamp, identify a usable base backup and WAL range, restore into a separate target Cluster, validate data, then plan application cutover.
3. **Complete cluster loss runbook:** provision K3s, restore operator/CRDs and configuration, create recovery credentials, restore database from independent backup, validate, and reconnect applications.
4. **Worker/local-disk loss runbook:** identify lost instance and volume, confirm surviving primary/standbys, replace worker capacity, and allow CNPG to recover/rebuild the missing instance using a supported procedure.
5. **Backup destination/account loss runbook:** locate the independent copy, validate permissions and keys, and restore without depending on the failed account.
6. **Application cutover/rollback runbook:** pause or coordinate writes as required, validate restored database, update application connection endpoint/secrets, verify reads/writes, and document rollback boundaries.

Each runbook must list prerequisites, exact commands, expected outputs, decision points, rollback/stop conditions, escalation notes, and validation queries. Commands should be added only after they have been tested against the selected backup implementation and CNPG version.

### 19.7 Recovery validation checklist

A DR drill is successful only when all applicable checks pass:

- [ ] Independent backup destination configured and access restricted.
- [ ] Base backup completes and is visible outside the K3s worker disks.
- [ ] WAL archiving is active and recent WAL is present in the destination.
- [ ] Backup retention and WAL retention are understood and tested.
- [ ] Backup encryption and key/credential recovery are verified.
- [ ] Restore is performed into a separate target, not over the working cluster.
- [ ] Restored PostgreSQL Cluster reaches Ready state.
- [ ] Expected databases, schemas, roles, and permissions are present.
- [ ] Known test markers and application-level data checks pass.
- [ ] PITR restores to a selected time with expected before/after data.
- [ ] Application can connect and perform a controlled read/write against the restored target.
- [ ] Actual RPO and RTO are measured and recorded.
- [ ] Runbook is updated with exact tested commands and outputs.
- [ ] A second operator could follow the runbook without relying on undocumented knowledge.

### 19.8 DR test result record

Use this template for every backup or recovery exercise:

```text
DR Test ID:
Date/time:
Scenario:
Source Cluster and PostgreSQL version:
Backup identifier / recovery point:
Backup destination (do not include secrets):
WAL range / target recovery timestamp:
Recovery target Cluster / namespace:
Pre-recovery state:
Commands and configuration reference:
Restore start time:
Database Ready time:
Application validation time:
Recovered marker / row checks:
Expected data missing or extra:
Measured RPO:
Measured RTO:
Encryption/key access verified:
Result: PASS / FAIL / BLOCKED / NOT RUN
Issues and follow-up:
```

Never put secret values, access keys, passwords, or private encryption material in the test log.

### 19.9 Recommended DR implementation sequence

1. Finish the current HA functional write/read and controlled failover tests.
2. Select an independent backup destination and security model (for example, an appropriately protected S3 bucket in a separate account).
3. Configure CNPG base backups and WAL archiving using the supported mechanism for the installed CNPG version.
4. Verify a base backup and WAL archive independently of the Kubernetes Pods.
5. Restore to a separate Cluster and namespace; validate database and application data.
6. Perform PITR to a known timestamp and compare expected marker rows.
7. Document full K3s/CNPG rebuild prerequisites and rehearse recovery from loss of all lab VMs.
8. Measure RPO/RTO, tune backup frequency/retention, and repeat the drill.
9. If stronger site resilience is required, test a second-region or second-environment restore and application cutover.

**Historical planning note — superseded by the VMware implementation records at the top of this README and the authoritative backup/restore runbook:** this section was written before Garage, Barman Cloud, physical restore, and PITR were implemented. Current verified lab facts are a same-Mac Garage destination, one completed manual backup, one successful one-time ScheduledBackup execution, one separate physical restore, and one successful isolated PITR test. There is still no independent backup failure domain, no recurring ScheduledBackup currently installed, no accepted sustained-WAL-continuity result, and no measured RPO/RTO. DR readiness is not established.


## 20. Consolidated PostgreSQL HA, Resilience, and DR Failure-Scenario Plan

This section consolidates the failure scenarios that the lab will distinguish, detect, test, and document. It extends the HA use-case plan (Section 18) and the Disaster Recovery plan (Section 19). These are planned test cases, not claims that the failures have already been simulated.

### 20.1 Failure domains and terminology

The lab distinguishes the following layers:

1. **PostgreSQL instance failure** — one PostgreSQL instance (primary or standby) fails, restarts, or becomes unhealthy. The CNPG Cluster resource and Kubernetes may remain healthy.
2. **PostgreSQL database-cluster failure** — the CNPG-managed database service as a whole is unavailable or cannot provide a usable primary/database service. Kubernetes may still be healthy. Examples include all instances being unavailable, no viable primary being established, or database-wide storage/corruption problems.
3. **Kubernetes worker-node failure** — one worker VM, its operating system, network, or local disk fails. Workloads on that node are affected; other nodes may remain available.
4. **Kubernetes cluster/control-plane failure** — the K3s API/control plane or the entire Kubernetes environment becomes unavailable. Existing processes may continue temporarily, but orchestration and management are impaired or unavailable.
5. **Storage failure** — PVC/PV provisioning, volume attachment/mount, filesystem, capacity, or physical/virtual disk problems prevent safe database operation.
6. **Network and name-resolution failure** — primary/standby traffic, pod networking, service routing, DNS, or network partition interrupts connectivity or replication.
7. **CNPG operator/control-loop failure** — the operator is unavailable, cannot reach the API, or cannot reconcile resources. Existing PostgreSQL processes may continue, but automated management/reconciliation can be affected.
8. **Application/client connectivity failure** — PostgreSQL may be healthy while applications cannot connect due to Service/endpoints, DNS, authentication, TLS, connection pool, connection limit, or client configuration problems.
9. **Data integrity and security incident** — accidental or malicious deletion/modification, logical corruption, credential compromise, or unauthorized access. Replication can propagate logical changes; replicas are not backups.
10. **Backup and DR system failure** — backup job, object-storage destination, credentials, encryption keys, base backup, WAL archive, retention, catalog, or restore process fails.

Also test **degradation/resource-exhaustion conditions**, which are not necessarily total outages: high CPU or memory pressure, disk-space exhaustion, connection exhaustion, replication lag, slow queries, I/O saturation, and delayed recovery/failover.

### 20.2 Detection and classification approach

For every incident, collect evidence from all relevant layers rather than classifying from a single symptom.

- **Kubernetes layer:** node Ready conditions, Pod state/restarts/events, scheduling, PVC/PV state, API availability, and relevant Services/endpoints.
- **CNPG layer:** Cluster status, ready/desired instances, current primary, instance roles, operator health/logs, and CNPG events.
- **PostgreSQL layer:** connection/read-write availability, recovery/standby role, replication state and lag, database logs, and a controlled application-level read/write probe.
- **Storage layer:** PVC/PV binding, mount and filesystem health, free capacity, node-local volume location, and storage events.
- **Network/application layer:** DNS resolution, Service routing, connectivity, authentication, TLS, client pool, and application error/latency.
- **Backup/DR layer:** most recent successful base backup, WAL archive continuity, backup destination accessibility, restore-point availability, and a successful isolated restore.

A Pod in Running state does not prove PostgreSQL is accepting queries or that the application can use it. Kubernetes health does not prove database health. A successful backup job does not prove recoverability until a restore has been tested.

### 20.3 Planned scenario matrix

| ID | Failure scenario | Primary evidence / expected distinction | Recovery or validation focus |
|---|---|---|---|
| F-01 | Primary PostgreSQL instance crash | Kubernetes nodes remain Ready; primary Pod/process restarts or becomes unhealthy | CNPG failover, new primary, application write validation |
| F-02 | Standby PostgreSQL instance failure | Primary remains available; one standby missing/unhealthy | Replica recreation and replication catch-up |
| F-03 | Entire PostgreSQL database cluster unavailable | Kubernetes API/nodes may be healthy; CNPG database service has no usable instance/primary | Restore database availability; determine whether HA recovery or backup-based DR is required |
| F-04 | No viable primary / failover cannot complete | Instances may exist but no writable primary is available | Diagnose health/replication and safe promotion/recovery |
| F-05 | Single worker VM/node loss | One node NotReady/unreachable; other nodes and control plane may remain healthy | Pod rescheduling/replacement, storage implications, database service validation |
| F-06 | Worker local-disk or filesystem loss | Node or volume errors; local-path data may be unavailable | Recover from surviving replicas or independent backup; never assume local-path volume portability |
| F-07 | K3s control-plane/API failure | Kubernetes API operations fail; worker processes may continue temporarily | Restore control plane and verify reconciliation/database state |
| F-08 | Entire Kubernetes/lab cluster loss | API and all workloads inaccessible | Rebuild Kubernetes environment and recover database from independent backup as needed |
| F-09 | PVC/PV provisioning or mount failure | PVC Pending/Lost, mount errors, or Pod startup blocked | Diagnose StorageClass/provisioner/volume; protect existing data |
| F-10 | Disk capacity exhaustion | Filesystem/PVC full, write failures, alerts/events | Capacity remediation and database consistency checks |
| F-11 | Primary-to-standby network interruption | Instances may be Running; replication state/lag changes or connections fail | Restore network and verify standby catch-up; assess data-loss exposure |
| F-12 | Pod/service DNS or routing failure | PostgreSQL processes healthy but clients or replicas cannot resolve/reach endpoints | DNS, CNI, Service and endpoint troubleshooting |
| F-13 | CNPG operator unavailable | Operator Pod unavailable; database processes may continue | Restore operator and verify reconciliation without unnecessary database restart |
| F-14 | Application cannot connect | Database may be healthy; application connection tests fail | Service, endpoints, credentials, TLS, pool and connection-limit diagnosis |
| F-15 | Accidental row/table/schema deletion | Cluster and Pods may be healthy; data is logically missing | Restore to isolated target or PITR; validate recovered data |
| F-16 | Logical/physical data corruption | Queries or integrity checks fail, potentially across replicas | Identify clean recovery point; restore and validate; do not rely on replicas alone |
| F-17 | Credential or secret failure/compromise | Authentication failures or suspected unauthorized access | Controlled credential rotation, access review, recovery of protected secrets |
| F-18 | Backup job/base-backup failure | No recent valid base backup or backup job errors | Repair backup path and create/verify a new base backup |
| F-19 | WAL archive gap/failure | WAL continuity or archive status is incomplete | Repair archiving; determine latest recoverable point and PITR limits |
| F-20 | Backup object-storage/destination outage or loss | Backup target inaccessible or backup objects missing | Restore destination/access; test independent copy and recovery options |
| F-21 | Backup credentials/encryption-key loss | Backup objects exist but cannot be accessed/decrypted | Validate secure key and credential recovery procedures |
| F-22 | Restore/PITR failure | Restore cannot complete or recovered database fails validation | Diagnose backup/WAL/configuration; record actual recoverable point |
| F-23 | High CPU/memory pressure | Nodes/Pods may remain Ready but latency/restarts/throttling increase | Resource diagnosis, capacity tuning and workload validation |
| F-24 | Connection exhaustion | PostgreSQL may be Running but new clients cannot connect | Pooling, connection limits and application recovery |
| F-25 | Replication lag / delayed failover | Replicas stream slowly or are behind primary | Measure lag, identify cause, assess RPO and promotion safety |
| F-26 | Slow query / I/O saturation | Service responds but latency and throughput degrade | Query, index, lock, and storage performance investigation |

### 20.4 Test groups and execution order

**Group A — Baseline and observability**
- Capture healthy node, Pod, PVC, CNPG Cluster, primary, replication, and application read/write status.
- Record the current primary and map each PostgreSQL instance/PVC to its worker node.
- Confirm what monitoring, logs, events, and backup status are available.
- Do not begin destructive tests until baseline and recovery prerequisites are documented.

**Group B — PostgreSQL HA**
- F-01 primary instance failure.
- F-02 standby instance failure.
- F-04 failover unable to complete (controlled investigation only).
- F-25 replication lag and delayed failover.
- Verify the primary role, application writes, replica recovery, and data consistency after each test.

**Group C — Kubernetes and infrastructure resilience**
- F-05 worker-node loss.
- F-06 worker disk/filesystem loss (only with a safe, disposable test or explicit recovery plan).
- F-07 control-plane/API outage and recovery.
- F-08 full lab/cluster loss as a planned DR exercise, not an early HA test.
- F-09/F-10 storage and capacity failures.
- Never delete PostgreSQL PVCs or destroy a VM containing database data as an exploratory test.

**Group D — Network, operator, and application**
- F-11/F-12 network, DNS, and routing faults.
- F-13 operator unavailability.
- F-14 application connectivity faults.
- Verify whether existing database processes continue, what automation is impaired, and whether client traffic can recover.

**Group E — Data protection and DR**
- F-15 accidental deletion.
- F-16 corruption recovery.
- F-17 credential/secret incident.
- F-18 through F-22 backup, WAL, destination, key, restore, and PITR validation.
- Perform restore exercises into an isolated target; do not overwrite the only working database.

**Group F — Performance and degradation**
- F-23 resource pressure.
- F-24 connection exhaustion.
- F-25 replication lag.
- F-26 slow query and I/O saturation.
- Use controlled limits and stop conditions; avoid exhausting the Mac host or destabilizing unrelated workloads.

### 20.5 Mandatory result record for every test

For each scenario, record:

- Scenario ID, date/time, test owner, and environment.
- Preconditions and exact fault injected (or observed incident).
- Expected behavior and actual symptoms.
- Kubernetes node/Pod/PVC state and CNPG Cluster/primary state.
- PostgreSQL connectivity, read/write result, replication state/lag, and data validation.
- Detection method and time to detect.
- Service interruption and recovery steps.
- **Measured RPO** (data loss, if any) and **measured RTO** (time to restore the agreed service).
- Whether recovery was automatic or required manual intervention.
- Evidence: command output, relevant events/logs, and application test results.
- Pass/fail, follow-up actions, and whether the test changed the runbook.

RPO/RTO targets remain TBD until explicitly selected. Record measured values separately from target values; do not claim zero data loss or a recovery-time guarantee without evidence.

### 20.6 Lab-specific safety and limitations

- Current PostgreSQL replication is asynchronous. A primary failure can lose transactions not yet replicated; synchronous replication has not been configured or validated.
- The three PostgreSQL instances currently use separate 5Gi local-path PVCs. local-path volumes are node-local and are not shared storage or a substitute for backups.
- The current topology uses required Pod anti-affinity across the three labelled workers. If a worker is unavailable, a replacement instance may remain Pending because there are only three eligible workers.
- A surviving replica may preserve service after an instance/node failure, but it does not protect against every logical deletion or corruption event.
- The DR architecture, independent object-storage destination, base backup, WAL archive, PITR, and full restore have been planned but are not yet verified as operational.
- Keep destructive tests (PVC deletion, disk destruction, full VM/cluster teardown, corruption injection) out of the initial test sequence. Use disposable data and a verified recovery path first.
- Do not classify a failure solely by a Pod status. Correlate Kubernetes, CNPG, PostgreSQL, storage, network, and application evidence.

### 20.7 Acceptance criteria

A scenario is considered validated only when:
1. The failure is correctly classified at the appropriate layer.
2. Detection and impact are recorded with evidence.
3. The documented recovery procedure completes.
4. PostgreSQL and application-level read/write checks pass after recovery.
5. Replication returns to the expected healthy state where applicable.
6. Data integrity is checked against the expected baseline.
7. Measured RPO/RTO and manual intervention are recorded.
8. Any gaps are converted into documented follow-up work.

**Current status:** This is the consolidated plan. Except for the healthy three-instance cluster and asynchronous streaming replication already documented in earlier sections, the scenarios above remain planned until individually executed and recorded.


## 21. Historical PostgreSQL HA test execution log — Multipass era (20 December 2026)

> **Historical record — not the current VMware test register.** This section contains the original Multipass environment, namespace, commands, and HA numbering. Its results are preserved as learning history only. Current VMware test IDs and statuses are maintained in [the master HA/DR test plan](docs/test-plan/master-ha-dr-test-plan.md) and [VMware HA test log](docs/vmware-k3s-ha-test-log.md).

This section records **executed HA validation steps**, their purpose, exact commands, expected behavior, observed results, and status. Planned tests must remain marked Pending until actually run and their results are captured. After each test is completed, append its evidence and update its status; do not record an expected result as an actual result.

### 21.1 Test environment and baseline

**Environment at the start of data replication validation**

- CNPG Cluster: `postgres-ha`, namespace: `postgres`.
- PostgreSQL instances: 3 (one primary, two replicas).
- Primary observed: `postgres-ha-1` on `k3s-worker1`.
- Replica 1 observed: `postgres-ha-2` on `k3s-worker2`.
- Replica 2 observed: `postgres-ha-3` on `k3s-worker3`.
- Kubernetes nodes: four-node K3s environment; the three PostgreSQL Pods are distributed across the three labelled worker nodes.
- Storage: three Bound 5 GiB `local-path` PVCs (node-local storage).
- Replication mode: asynchronous.
- Initial cluster status: CNPG reported `Cluster in healthy state`, 3 desired/3 ready instances.
- All three PostgreSQL Pods were `Running` with zero restarts at the recorded baseline.

**Baseline commands and observed results**

1. Pod placement and health:

   ```bash
   multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -o wide
   ```

   Observed:
   - `postgres-ha-1`: Running, 1/1, zero restarts, `k3s-worker1`.
   - `postgres-ha-2`: Running, 1/1, zero restarts, `k3s-worker2`.
   - `postgres-ha-3`: Running, 1/1, zero restarts, `k3s-worker3`.

2. CNPG cluster health and primary:

   ```bash
   multipass exec k3s-server -- sudo k3s kubectl get cluster postgres-ha -n postgres -o wide
   ```

   Observed: 3 instances, 3 Ready, status `Cluster in healthy state`, primary `postgres-ha-1`.

3. Instance roles:

   ```bash
   multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -L role
   ```

   Observed: `postgres-ha-1` labelled `primary`; `postgres-ha-2` and `postgres-ha-3` labelled `replica`.

4. CNPG kubectl plugin availability check:

   ```bash
   multipass exec k3s-server -- sudo k3s kubectl cnpg status postgres-ha -n postgres
   ```

   Observed: command failed with `unknown command "cnpg" for "kubectl"`. This indicates the kubectl CNPG plugin is not available in this CLI environment; it does **not** indicate an operator or database failure. Kubernetes-native commands were used for the baseline instead. The full Cluster YAML was intentionally skipped to avoid dumping a large output.

### 21.2 HA-01 — Primary write replicated to both standbys

**Objective:** Prove that a committed write on the primary becomes readable from each standby. This validates actual data replication, beyond merely seeing replication connections in `pg_stat_replication`.

**Preconditions:**
- CNPG reports the cluster healthy with 3/3 instances Ready.
- Current primary is confirmed as `postgres-ha-1`.
- The primary and both replicas are Running.
- Database `app` and application role are available.

**Step 1 — Create test table and insert a row on the primary**

Command executed:

```bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- psql -U postgres -d app -c "CREATE TABLE IF NOT EXISTS ha_test (id SERIAL PRIMARY KEY, message TEXT, created_at TIMESTAMP DEFAULT NOW()); INSERT INTO ha_test (message) VALUES ('CNPG HA replication baseline test');"
```

Expected:
- Table creation succeeds (or reports that it already exists).
- One row is inserted on the primary.

Actual output:
- `CREATE TABLE`
- `INSERT 0 1`

**Result: PASS.** The primary accepted the table creation and one-row insert.

**Step 2 — Read the row from replica 1**

Command executed:

```bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-2 -- psql -U postgres -d app -c "SELECT * FROM ha_test;"
```

Expected: the inserted row is visible on replica 1 after asynchronous replication catches up.

Actual result: one row returned:
- id: `1`
- message: `CNPG HA replication baseline test`
- created_at: `2026-12-20 16:59:05.040267`

**Result: PASS.** The inserted record was readable from `postgres-ha-2`.

**Step 3 — Read the row from replica 2**

Command executed:

```bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-3 -- psql -U postgres -d app -c "SELECT * FROM ha_test;"
```

Expected: the same inserted row is visible on replica 2 after asynchronous replication catches up.

Actual result: user confirmed the output was the same as replica 1, showing the row with id `1` and message `CNPG HA replication baseline test`.

**Result: PASS.** The inserted record was readable from `postgres-ha-3`.

**HA-01 conclusion:** Primary write and read-back from both standbys succeeded. This verifies the tested row reached both replicas. It does not establish zero replication lag, synchronous durability, automatic failover, application endpoint failover, or zero data loss during a sudden primary failure. Replication remains asynchronous.

### 21.3 HA-02 — Standby Pod deletion and automatic instance recovery

**Objective:** Simulate loss of one standby Pod while preserving its PVC, then observe CNPG reconciliation and recovery. This is a Pod/instance recovery test, **not** a worker-node failure or storage-loss test.

**Target selected at test planning:** `postgres-ha-2` (currently observed as a replica on `k3s-worker2`).

**Safety conditions:**
- Confirm the target is still a replica immediately before deletion.
- Confirm the primary and other replica are healthy.
- Delete only the Pod. Do not delete its PVC, PV, namespace, or worker VM.
- If the target has become primary or the cluster is degraded, stop and reassess rather than executing the planned command.
- Capture timestamps and outputs before, during, and after recovery.

**Executed command:**

```bash
multipass exec k3s-server -- sudo k3s kubectl delete pod postgres-ha-2 -n postgres
```

Kubernetes confirmed: `pod "postgres-ha-2" deleted from postgres namespace`.

**Observed recovery evidence:**

1. Immediately after deletion, `postgres-ha-2` was recreated on `k3s-worker2` with a new Pod IP (`10.42.3.7`, previously `10.42.3.6`). The original primary `postgres-ha-1` remained Running.
2. Cluster status returned/reported `INSTANCES=3`, `READY=3`, `STATUS=Cluster in healthy state`, `PRIMARY=postgres-ha-1`.
3. Pod-role check showed all three Pods Running: `postgres-ha-1` primary, `postgres-ha-2` replica, and `postgres-ha-3` replica.
4. The recovered replica returned the original baseline row from `ha_test`: ID `1`, message `CNPG HA replication baseline test`, created at `2026-12-20 16:59:05.040267`.
5. Querying `pg_stat_replication` on `postgres-ha-1` showed both `postgres-ha-2` (`10.42.3.7`) and `postgres-ha-3` (`10.42.5.8`) in `streaming` state with `async` sync mode.

**Commands used for validation:**

```bash
multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -o wide
multipass exec k3s-server -- sudo k3s kubectl get cluster postgres-ha -n postgres -o wide
multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -L role
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-2 -- psql -U postgres -d app -c "SELECT * FROM ha_test;"
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- psql -U postgres -d postgres -c "SELECT application_name, client_addr, state, sync_state FROM pg_stat_replication;"
```

**Result: PASS.** CNPG reconciled the deleted standby Pod; the primary identity remained unchanged; the cluster was healthy at 3/3 Ready; the recovered standby served the expected test row; and both replicas re-established asynchronous streaming replication.

**Scope/limitations:** This validates deletion and recreation of one standby Pod while its PVC and worker node remain available. It does not validate worker-node/disk loss, primary failover, synchronous replication, zero RPO, or application-level connection failover.

### 21.4 Remaining HA validation sequence

The following tests remain planned. Execute one controlled scenario at a time, capture actual output, verify service and data afterward, and update this log before proceeding to the next destructive test.

| Test ID | Scenario | Expected behavior to validate | Status |
|---|---|---|---|
| HA-01 | Primary write replicated to both standbys | Insert on primary is readable from both replicas | **PASS** |
| HA-02 | Delete one standby Pod; preserve PVC | CNPG recreates/reconciles standby; primary remains available; replica catches up | **PASS** |
| HA-03 | Primary PostgreSQL Pod failure and automatic failover | CNPG promotes an eligible standby; replacement instance recovers; post-failover writes replicate | **PASS — retry** (first attempt had unexplained instability; see 21.5) |
| HA-04 | Standby restart/recovery and catch-up | Replica returns to streaming/healthy state without data loss | PENDING (partly covered by HA-02 if successful) |
| HA-05 | Controlled switchover | Planned role change, streaming recovery, write on new primary, read-back on both standbys, and final instance health | **PASS — core switchover**; RW Service/client reconnection tracked separately under HA-09 |
| HA-06 | Worker node loss | Impacted instance is detected; surviving database service and storage/recovery behavior are measured | PENDING |
| HA-07 | Network interruption between instances | Replication interruption/lag is detected; replication resumes after connectivity returns | PENDING |
| HA-08 | CNPG operator interruption | Existing database processes' behavior and reconciliation after operator recovery are verified | PENDING |
| HA-09 | Application connection through the supported database Service | RW Service selector/ClusterIP/port/current endpoint verified; client connected through Service DNS to the primary over TLS 1.3. Write attempt reached PostgreSQL but failed authorization on the test table/sequence. Controlled-switchover endpoint-following and client reconnection remain pending. | **PARTIALLY VERIFIED** |
| HA-10 | Replication lag / resource pressure | Lag, alerts/observability, service impact, and recovery are measured | PENDING |
| HA-11 | Kubernetes control-plane interruption/recovery | Management-plane outage is distinguished from database process availability | PENDING; coordinate with DR plan |
| HA-12 | Full database-cluster outage/recovery | No-primary/all-instance outage is classified and recovery path is proven | PENDING; backup/DR prerequisite |

**Execution rule:** Do not run HA-03, HA-06, HA-11, or HA-12 until the current test is complete and the recovery/data-protection implications are understood. In particular, the current asynchronous replication and node-local `local-path` volumes mean failover can involve data-loss and storage-recovery risks. Never delete PostgreSQL PVCs as part of these initial HA tests.



### 21.5 HA-03 — Primary Pod failure and automatic failover (20 December 2026)

**Objective:** Delete the active PostgreSQL primary Pod and verify that CloudNativePG (CNPG) automatically promotes an eligible replica, recreates the failed instance as a standby, restores a healthy three-instance cluster, and continues accepting and replicating writes.

**Scope and safety:** This validates PostgreSQL primary-Pod deletion while all three Kubernetes worker nodes and their local storage remain available. It is not a worker-node failure, disk/PVC loss, full-cluster outage, synchronous-replication, or application-Service failover test. Only the primary Pod was deleted. No PVC, PV, namespace, worker VM, or database data directory was deleted.

**Environment**
- CNPG Cluster: postgres-ha, namespace: postgres; three instances on three separate workers.
- Storage: three Bound 5Gi local-path PVCs, one per instance.
- Replication: asynchronous (sync_state = async).
- Retry baseline primary: postgres-ha-1 on k3s-worker1.
- Retry baseline replicas: postgres-ha-2 on k3s-worker2 and postgres-ha-3 on k3s-worker3.

#### 21.5.1 First attempt — promotion followed by unexpected second failover

The first execution demonstrated an initial successful promotion, but later the cluster experienced an additional failover and health-probe/restart instability. This attempt is retained as an investigation record and is not counted as a clean pass.

**Baseline and initial promotion**
- Initial primary: postgres-ha-1; replicas: postgres-ha-2 and postgres-ha-3.
- A baseline row and an HA-03 pre-failure row were inserted on the original primary and verified on both standbys.
- Before deletion, pg_stat_replication showed both replicas streaming asynchronously.
- The following fault was injected:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl delete pod postgres-ha-1 -n postgres
~~~

- CNPG initially promoted postgres-ha-2 on k3s-worker2 to primary and recreated postgres-ha-1 on k3s-worker1 as a replica.
- The cluster initially reported 3 instances / 3 Ready and healthy.
- The two pre-failure records were present on the promoted primary.
- A post-failover write was accepted on postgres-ha-2 and subsequently read from postgres-ha-1 and postgres-ha-3.

**Unexpected second failover and diagnostic evidence**

A later role check showed postgres-ha-1 primary and postgres-ha-2 replica. Kubernetes events and CNPG operator logs recorded another failover because the current primary, postgres-ha-2, was judged unhealthy.

Observed evidence:
- CNPG event: "Current primary isn't healthy, initiating a failover from postgres-ha-2".
- CNPG event recorded failover target postgres-ha-1.
- postgres-ha-2 had a startup-probe HTTP 500 and a container restart/back-off event.
- postgres-ha-3 had readiness/liveness probe timeouts and its container was restarted.
- CNPG operator logs could not collect status from postgres-ha-2 because the local PostgreSQL socket /controller/run/.s.PGSQL.5432 did not exist.
- The operator also could not reach the postgres-ha-3 management endpoint; the request timed out with context deadline exceeded.
- PostgreSQL logs for postgres-ha-2 showed a fast shutdown/checkpoint completing. This proves PostgreSQL was shutting down, but does not establish what initiated the shutdown.
- A later node metrics sample showed server CPU 5% / memory 39%, and workers CPU 0–1% / memory 10%. This makes sustained node-wide CPU or memory pressure less likely at the time sampled, but does not rule out an earlier transient spike or a process-specific issue.
- After recovery, all three Pods were Running/Ready and both replicas were again streaming asynchronously from the current primary.

**First-attempt conclusion:** Initial promotion and post-failover data replication were observed, but a second unexpected failover and probe/restart instability occurred. The root cause was not established. Record this attempt as **inconclusive — instability observed**, not as a clean HA-03 pass. The successful retry below does not explain or erase this first-attempt behavior.

#### 21.5.2 Controlled retry — successful automatic failover

The retry began only after confirming a healthy three-instance cluster, all PVCs Bound, and active streaming replication.

**Step 1 — Confirm cluster and storage health**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get cluster,pods,pvc -n postgres
~~~

Observed:
- CNPG cluster postgres-ha: 3 instances, 3 Ready, "Cluster in healthy state", primary postgres-ha-1.
- All three Pods Running and Ready.
- All three 5Gi local-path PVCs Bound.
- Existing restart counts from the earlier instability were postgres-ha-2: 2 and postgres-ha-3: 1. No new restarts occurred during the retry's failover.

**Step 2 — Confirm both replicas streaming before failure**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- psql -U postgres -d postgres -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
~~~

Observed: postgres-ha-2 and postgres-ha-3 both reported state streaming and sync_state async.

**Step 3 — Insert and verify retry baseline data**

The baseline was inserted on postgres-ha-1:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- psql -U postgres -d app -c "INSERT INTO ha_test (message) VALUES ('HA-03 retry baseline test');"
~~~

The user intentionally executed the insert twice. Both intended rows were observed with IDs 68 and 69. These are two intentional inserts, not duplicate replication or corruption.

Replica 1 read-back:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-2 -- psql -U postgres -d app -c "SELECT id, message FROM ha_test WHERE message = 'HA-03 retry baseline test';"
~~~

Observed: IDs 68 and 69, both with the expected message.

Replica 2 read-back:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-3 -- psql -U postgres -d app -c "SELECT id, message FROM ha_test WHERE message = 'HA-03 retry baseline test' ORDER BY id;"
~~~

Observed: IDs 68 and 69, both with the expected message.

**Step 4 — Capture roles and placement before fault injection**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -L cnpg.io/instanceRole -o wide
~~~

Observed:
- postgres-ha-1: primary, k3s-worker1, Pod IP 10.42.1.5.
- postgres-ha-2: replica, k3s-worker2, Pod IP 10.42.3.7.
- postgres-ha-3: replica, k3s-worker3, Pod IP 10.42.5.8.
- All Pods Running and Ready.

**Step 5 — Delete only the primary Pod**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl delete pod postgres-ha-1 -n postgres
~~~

Kubernetes confirmed: pod "postgres-ha-1" deleted from postgres namespace.

**Step 6 — Observe automatic promotion and replacement Pod**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get pods -n postgres -L cnpg.io/instanceRole -o wide
~~~

Observed:
- postgres-ha-2 on k3s-worker2 was promoted from replica to primary.
- postgres-ha-1 was recreated on k3s-worker1 as a replica with new Pod IP 10.42.1.6 (previously 10.42.1.5).
- postgres-ha-3 remained a replica on k3s-worker3.

**Step 7 — Verify cluster recovery**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get cluster,pods -n postgres
~~~

Observed:
- CNPG reported "Cluster in healthy state", 3 instances / 3 Ready.
- New primary: postgres-ha-2.
- All three Pods Running and Ready.
- Restart counts remained postgres-ha-1: 0, postgres-ha-2: 2, postgres-ha-3: 1. No additional restart was observed during this retry.

**Step 8 — Verify pre-failure baseline on the promoted primary**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-2 -- psql -U postgres -d app -c "SELECT id, message FROM ha_test WHERE message = 'HA-03 retry baseline test' ORDER BY id;"
~~~

Observed: both baseline rows, IDs 68 and 69, were present on the newly promoted primary.

**Step 9 — Perform a post-failover write**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-2 -- psql -U postgres -d app -c "INSERT INTO ha_test (message) VALUES ('HA-03 retry post-failover write test');"
~~~

Observed: INSERT 0 1.

**Step 10 — Verify the new write on both replicas**

Replica 1:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- psql -U postgres -d app -c "SELECT id, message FROM ha_test WHERE message = 'HA-03 retry post-failover write test';"
~~~

Observed: row ID 101, message "HA-03 retry post-failover write test".

Replica 2:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-3 -- psql -U postgres -d app -c "SELECT id, message FROM ha_test WHERE message = 'HA-03 retry post-failover write test';"
~~~

Observed: the same row ID 101 and message.

**Step 11 — Verify streaming from the new primary**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-2 -- psql -U postgres -d postgres -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
~~~

Observed:

| Replica | State | Sync mode |
|---|---|---|
| postgres-ha-3 | streaming | async |
| postgres-ha-1 | streaming | async |

Both replicas re-established streaming replication from the promoted primary.

#### 21.5.3 Result, evidence, and limitations

**Controlled retry result: PASS.** The retry demonstrated:
1. The active primary Pod could be deleted without deleting its PVC.
2. CNPG automatically promoted postgres-ha-2 to primary.
3. The failed instance postgres-ha-1 was recreated as a replica.
4. The CNPG cluster returned to healthy state with 3/3 instances Ready.
5. Both retry baseline rows (IDs 68 and 69) were present on the promoted primary after failover.
6. The promoted primary accepted a new write (ID 101).
7. The post-failover write was readable on both replicas.
8. Both replicas were streaming asynchronously from the new primary.

**Overall HA-03 status: PASS for the controlled retry, with a first-attempt instability/investigation note.** This does not guarantee that every primary failure will have identical timing or outcome.

**What this test proves**
- CNPG automatic primary promotion worked for this Pod-deletion scenario.
- The replacement instance recovered as a standby.
- The tested pre-failure data was present on the promoted primary.
- The promoted primary accepted writes and those writes were observed on both replicas.
- Streaming replication was restored to both replicas.

**What this test does not prove**
- Zero RPO or zero data loss. Replication is asynchronous; a transaction not yet replicated when a primary fails may be lost.
- Synchronous replication or synchronous commit guarantees.
- A specific failover duration, measured RTO, or application-visible recovery time. No continuous client probe or timestamped service-outage measurement was collected.
- Application connectivity or automatic client reconnection through the CNPG read/write Service.
- Worker-node failure, disk/PVC loss, network partition, control-plane outage, or full database-cluster recovery.
- The root cause of the first attempt's second failover and probe/restart instability.

**Follow-up investigation:** Retain the first-attempt evidence. If instability recurs, inspect CNPG events, operator logs, PostgreSQL container logs and previous logs, node/kernel pressure, and probe/management endpoint behavior. The low node metrics were sampled after the event and cannot rule out a transient earlier condition.

**Final observed retry topology**

| Instance | Role after retry | Worker | Pod IP |
|---|---|---|---|
| postgres-ha-2 | Primary | k3s-worker2 | 10.42.3.7 |
| postgres-ha-1 | Replica | k3s-worker1 | 10.42.1.6 |
| postgres-ha-3 | Replica | k3s-worker3 | 10.42.5.8 |

The primary/replica roles are the final observed state of this test, not a permanent placement guarantee. CNPG may select a different eligible primary in a future failover.


## 21.6 HA-05 — Controlled PostgreSQL switchover (20 December 2026)

**Objective:** Perform a planned role change from the current primary to a selected healthy standby, then verify the new primary, cluster health, replication recovery, and write availability.

<badge color="success">Core switchover validation: PASS</badge>

**Scope note:** The planned role change, replication recovery, write acceptance, and read-back from both standbys are verified. The CNPG read/write Service endpoint and application-client reconnection are separate follow-up checks and remain pending under the application-connectivity work (HA-09). They are not claimed as tested by this HA-05 result.

### Pre-switchover baseline

Before requesting the switchover, the detailed CNPG status showed:

- Cluster: `postgres-ha`, namespace `postgres`.
- Cluster state: healthy; 3 instances and 3 Ready.
- Primary: `postgres-ha-2` on `k3s-worker2`.
- Standbys: `postgres-ha-1` on `k3s-worker1` and `postgres-ha-3` on `k3s-worker3`.
- Both standbys were `streaming` with `sync_state=async`.
- Sent, write, flush, and replay LSNs were all `0/13000000` in the sampled status; reported lag was `00:00:00`.
- Continuous Backup was reported as not configured.

These LSN/lag values are a point-in-time observation and do not turn asynchronous replication into a zero-RPO guarantee.

### Switchover request

The CNPG kubectl plugin was checked first. Its help described the command as promoting the named instance to primary and warned that `--force` can cancel or redirect an in-progress switchover and may risk two primaries/data loss if used after the new primary has already promoted. The `--force` option was **not** used.

Command executed:

~~~bash
multipass exec k3s-server -- sudo /usr/local/bin/kubectl cnpg promote postgres-ha postgres-ha-1 -n postgres
~~~

Command output:

~~~text
{"level":"info","ts":"2026-12-20T15:55:04.437580882-06:00","msg":"Cluster has become unhealthy"}
Node postgres-ha-1 in cluster postgres-ha will be promoted
~~~

The command output alone was not treated as proof of completion. An immediate `kubectl cnpg status` check still showed the old primary, `postgres-ha-2`; that was an observation taken before the role transition was reflected in the detailed status.

### Role-change confirmation

A subsequent read-only inspection was run:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl describe cluster postgres-ha -n postgres
~~~

The later output confirmed:

- `Status.Current Primary: postgres-ha-1`.
- `Status.Target Primary: postgres-ha-1`.
- `Target Primary Timestamp: 2026-12-20T15:55:04.405321-06:00`.
- `Current Primary Timestamp: 2026-12-20T21:55:08.349561Z`.
- Cluster phase: `Cluster in healthy state`.
- Ready instances: `3`.
- Healthy PVCs: `postgres-ha-1`, `postgres-ha-2`, and `postgres-ha-3`.
- Instance reports: `postgres-ha-1` is primary on timeline 5; `postgres-ha-2` and `postgres-ha-3` are standbys on timeline 4.
- No Kubernetes Events were listed in this describe output.

**Confirmed role transition:** the primary changed from `postgres-ha-2` to `postgres-ha-1`. The timeline advanced from 4 to 5, consistent with the promotion. The detailed cluster status reported the cluster healthy with all three instances healthy/ready.

### Post-switchover replication verification

Command executed on the new primary:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- psql -U postgres -d postgres -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
~~~

Observed output:

~~~text
 application_name |   state   | sync_state
------------------+-----------+------------
 postgres-ha-3    | streaming | async
 postgres-ha-2    | streaming | async
(2 rows)
~~~

**Result:** both standbys re-established streaming replication from the new primary. Replication remains asynchronous.

### Post-switchover write and replica read-back

A uniquely identifiable row was inserted on the new primary:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-1 -- psql -U postgres -d app -c "INSERT INTO ha_test (message) VALUES ('HA-05 controlled switchover write test') RETURNING id, message;"
~~~

Observed output:

~~~text
 id  |                message
-----+----------------------------------------
 134 | HA-05 controlled switchover write test
(1 row)

INSERT 0 1
~~~

The exact row was then queried independently on each standby.

Replica `postgres-ha-2`:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-2 -- psql -U postgres -d app -c "SELECT id, message FROM ha_test WHERE id = 134;"
~~~

Observed: row ID `134` and message `HA-05 controlled switchover write test` were returned.

Replica `postgres-ha-3`:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec -n postgres postgres-ha-3 -- psql -U postgres -d app -c "SELECT id, message FROM ha_test WHERE id = 134;"
~~~

Observed: the same row ID `134` and message were returned.

**Result:** the new primary accepted a write, and both asynchronous standbys returned that exact row.

### Final cluster status

Command executed:

~~~bash
multipass exec k3s-server -- sudo /usr/local/bin/kubectl cnpg status postgres-ha -n postgres
~~~

Observed output:

~~~text
Instances status
Name           Current LSN  Replication role  Status  QoS        Manager Version  Node
----           -----------  ----------------  ------  ---        ---------------  ----
postgres-ha-1  0/17000118   Primary           OK      Burstable  1.31.0           k3s-worker1
postgres-ha-2  0/17000118   Standby (async)   OK      Burstable  1.31.0           k3s-worker2
postgres-ha-3  0/17000118   Standby (async)   OK      Burstable  1.31.0           k3s-worker3
~~~

All three instances reported status `OK`; the primary and both standbys reported the same Current LSN, `0/17000118`, in this status snapshot.

### Final observed topology

| Instance | Role after switchover | Worker | Pod IP |
|---|---|---|---|
| `postgres-ha-1` | Primary | `k3s-worker1` | `10.42.1.6` |
| `postgres-ha-2` | Standby (async) | `k3s-worker2` | `10.42.3.7` |
| `postgres-ha-3` | Standby (async) | `k3s-worker3` | `10.42.5.8` |

### HA-05 result and evidence

**Core controlled-switchover result: PASS.** The following acceptance checks were observed:

1. Planned promotion changed the primary from `postgres-ha-2` to `postgres-ha-1`.
2. CNPG reported a healthy three-instance cluster after the transition.
3. Both standbys reported `streaming` from the new primary, with asynchronous replication.
4. The new primary accepted the HA-05 test write (row ID `134`).
5. Both standbys returned that exact row.
6. Final CNPG status showed all three instances `OK`, with the same Current LSN in the captured snapshot.

**What this test proves**
- A controlled PostgreSQL primary role change completed in this lab.
- Both standby instances re-established streaming replication from the selected new primary.
- The new primary accepted a write, and the tested row became readable from both standbys.
- The CNPG status command reported all three instances healthy/OK at the final check.

**What this test does not prove**
- That the CNPG `-rw` Service endpoint has been checked after this switchover; that check remains pending.
- Application-client reconnection, connection-pool recovery, or application-visible failover; no application client test was run.
- Zero RPO or zero data loss. Replication is asynchronous; a transaction not yet replicated when a primary fails may be lost.
- Synchronous replication or synchronous commit guarantees.
- A measured switchover duration, RTO, or client-visible outage duration.
- Worker-node failure, disk/PVC loss, network partition, control-plane outage, full database-cluster recovery, backup/restore, or regional DR.

**Limitations:** this is a planned PostgreSQL role change inside one K3s cluster on one physical Mac. It does not validate worker loss, storage portability, Kubernetes control-plane HA, independent availability zones, backup/restore, or regional DR. Replication remains asynchronous, so zero RPO is not established. The presence of a `ContinuousArchivingSuccess` condition in the Cluster status is not equivalent to a configured and verified base-backup/WAL-restore process; CNPG status previously reported Continuous Backup as not configured.

**Follow-up:** verify the Kubernetes endpoints for `postgres-ha-rw` and test an actual client connection/reconnection through that Service as part of HA-09. Do not mark application failover complete until those checks pass.

## 22. Historical CNPG test execution tracker — Multipass era (20 December 2026)

> **Superseded historical tracker.** The statuses and test IDs below describe the earlier Multipass lab and are not current VMware statuses. For current HA, backup, restore, and DR status, use [the master HA/DR test plan](docs/test-plan/master-ha-dr-test-plan.md).

This table is the current execution tracker. A test is marked PASS only when its stated evidence has been observed. Planned production behavior is not counted as lab verification.

| Test ID | Scenario | Current status | Evidence / outstanding work |
|---|---|---|---|
| HA-01 | Primary write replicated to both standbys | **PASS** | Baseline row read from both asynchronous standbys. |
| HA-02 | Standby Pod deletion/recreation with PVC preserved | **PASS** | Pod recreated; original row present; streaming restored. Does not test worker/disk loss. |
| HA-03 | Primary Pod deletion and automatic failover | **PASS — controlled retry** | Promotion, replacement standby, pre-failure rows, post-failover write, and streaming verified. First attempt had unexplained second failover/probe instability; retained as an investigation item. |
| HA-04 | Standby restart/recovery and catch-up | **PARTLY COVERED** | HA-02 exercised standby Pod recreation and catch-up. A separately scoped restart/catch-up test has not been run. |
| HA-05 | Controlled switchover | **PASS — core switchover** | `postgres-ha-1` primary; both standbys streaming async; write ID 134 read from both standbys; all three instances `OK`. RW Service/client reconnection remains separate and pending under HA-09. |
| HA-06 | Worker node loss | **PLANNED** | Not run. Local-path volumes are node-local; define recovery and data-safety procedure first. |
| HA-07 | Network interruption between database instances | **PLANNED** | Not run. |
| HA-08 | CNPG operator interruption | **PLANNED** | Not run. |
| HA-09 | Application connectivity and reconnect through CNPG Services | **PLANNED** | Not run. |
| HA-10 | Replication lag/resource pressure | **PLANNED** | Not run; metrics/alerts not yet implemented. |
| HA-11 | Kubernetes control-plane interruption/recovery | **PLANNED** | Not run; current K3s control plane is a single server VM. |
| HA-12 | Full PostgreSQL cluster outage/recovery | **PLANNED — DR prerequisite** | Not run; backup/restore process is not yet configured and verified. |
| BARMAN-01 | Barman Cloud CNPG-I Plugin installation and health | **NOT RUN** | Select a plugin release compatible with CNPG 1.31.0; verify plugin registration, health, and object-store configuration. |
| BARMAN-02 | Manual base backup | **NOT RUN** | Trigger an on-demand CNPG/Barman backup; verify successful completion, backup metadata, and expected objects in the S3-compatible bucket. |
| BARMAN-03 | WAL segment upload | **NOT RUN** | Generate committed test transactions, force a WAL segment switch, and verify the corresponding WAL is uploaded and visible in the bucket. |
| BARMAN-04 | Continuous WAL archiving | **NOT RUN** | Generate WAL over a measured interval; verify archive progress, no unexplained gaps, and archive status/errors. A Cluster condition alone is not sufficient evidence. |
| BARMAN-05 | Scheduled base backup | **NOT RUN** | Configure a schedule and verify that a scheduled backup completes and is discoverable in object storage. |
| BARMAN-06 | Base backup restore | **NOT RUN** | Restore into a separate Cluster; verify PostgreSQL becomes Ready and known marker rows are present. Never overwrite the working cluster. |
| BARMAN-07 | Point-in-time recovery (PITR) | **NOT RUN** | Create marker transactions before and after a chosen recovery timestamp; restore to that time using a base backup plus archived WAL and verify the expected marker boundary. |
| BARMAN-08 | Object-store interruption and archive recovery | **NOT RUN** | In a controlled test, interrupt access to the test bucket; verify failures are surfaced, restore access, and confirm archiving resumes without an unrecoverable WAL gap. |

### Production architecture comparison — current phase

**Lab implementation (verified):**
- One K3s cluster with one server VM and three worker VMs, all hosted on one physical Mac.
- Three CNPG PostgreSQL instances, currently one per worker, with one primary and two asynchronous standbys.
- Each instance has a separate 5Gi node-local `local-path` PVC.
- HA-01, HA-02, HA-03 controlled retry, and HA-05 core controlled switchover validation have passed. HA-05 read/write Service and client reconnection checks remain pending under HA-09.

**Production design (not implemented in this lab):**
- Kubernetes worker nodes distributed across independent availability zones and failure domains.
- Storage with supported durability/availability characteristics, such as appropriately designed cloud block storage and CSI integration.
- Explicit replication durability policy based on the application's RPO/RTO, with synchronous replication considered only after latency and failure-domain trade-offs are assessed.
- Application clients connecting through the CNPG read/write Service with connection pooling/retry behavior and monitored failover.
- Independent backup storage, tested base backups and WAL archiving, restore/PITR runbooks, monitoring, TLS, RBAC, and security controls.
- A separate region or independent environment for disaster recovery where required.

**Important boundary:** all four lab VMs share one physical host. This lab can demonstrate PostgreSQL instance and Pod-level behavior, but it cannot demonstrate true physical-host, availability-zone, or regional resilience. The local-path PVCs also mean a Pod restart with its original PVC is not equivalent to losing a worker and recovering its data elsewhere.


## 23. Historical CNPG read/write Service validation — Multipass era (legacy HA-09 numbering)

> **Historical record — superseded for current VMware testing.** The HA-09 numbering, Multipass commands, namespace, and connection results below belong to the earlier lab. The current VMware client reconnection result is HA-04; see the [HA-04 runbook](docs/ha-04-client-reconnection-runbook.md) and [master test plan](docs/test-plan/master-ha-dr-test-plan.md).

### 23.1 What is the read/write (RW) Service?

CloudNativePG creates Kubernetes Services for the PostgreSQL Cluster. The read/write Service is named:

~~~text
postgres-ha-rw
~~~

This is a stable Kubernetes Service identity for client connections that need to read from and write to the current PostgreSQL primary.

The important distinction is:

| Kubernetes object/concept | Meaning in this lab |
|---|---|
| Service | Stable network identity and DNS name used by clients: `postgres-ha-rw`. |
| Endpoint / EndpointSlice | The current backend Pod IP address(es) selected by that Service. For the RW Service, the intended backend is the current primary. |
| PostgreSQL Pod | The actual database instance, for example `postgres-ha-1`. Its Pod IP can change when the Pod is recreated. |
| Primary role | The PostgreSQL instance currently accepting writes. CNPG manages the role and updates the RW Service's backend selection as roles change. |

Applications should connect to the Service DNS name, not directly to a PostgreSQL Pod IP. A Pod IP is an implementation detail and can change after Pod recreation or a role transition. The Service name remains stable while Kubernetes/CNPG update the backend selection.

Within the `postgres` namespace, the short Service name is:

~~~text
postgres-ha-rw
~~~

The fully qualified in-cluster DNS name is:

~~~text
postgres-ha-rw.postgres.svc.cluster.local
~~~

The PostgreSQL port is expected to be 5432, but the actual Service port and endpoint must be inspected in this lab before treating that as verified.

### 23.2 How traffic is expected to flow

~~~text
Application / PostgreSQL client
          |
          | connect to postgres-ha-rw.postgres.svc.cluster.local
          v
Kubernetes Service: postgres-ha-rw
          |
          | forwards to the selected backend
          v
Current CNPG primary Pod
          |
          +---- asynchronous replication ----> Standby Pod 1
          |
          +---- asynchronous replication ----> Standby Pod 2
~~~

After a primary role change, CNPG should update the RW Service backend to the new primary. Clients continue using the same Service DNS name; they should not need to know the new Pod IP.

**Important client-side behavior:** a Kubernetes Service does not guarantee that an already-open database connection will survive a primary change. Existing TCP/PostgreSQL sessions can be interrupted. Applications and connection pools need suitable connection timeouts, retry/reconnect behavior, and safe handling of transactions whose outcome is uncertain after a disconnect.

### 23.3 Lab implementation versus production design

**Lab implementation — partially verified**
- CNPG Cluster `postgres-ha` is running with three PostgreSQL instances.
- At the time of the HA-09 inspection, the primary was `postgres-ha-1` on `k3s-worker1`, Pod IP `10.42.1.6`; the other two instances were asynchronous standbys.
- The `postgres-ha-rw` Service was verified as `ClusterIP` `10.43.141.26`, port `5432`, with selector `cnpg.io/cluster=postgres-ha,cnpg.io/instanceRole=primary`.
- Its observed backend was `10.42.1.6:5432`, matching the then-current primary Pod IP.
- A temporary `pg-client` Pod mounted Secret `app-db-secret` read-only at `/etc/db-secret` and connected to `postgres-ha-rw.postgres.svc.cluster.local:5432` as `app` to database `app`.
- The session reported TLS 1.3 and SQL inspection returned server IP `10.42.1.6`, port `5432`, and `pg_is_in_recovery() = false`, confirming that the client reached the writable primary.
- A test `INSERT` was rejected because `app` lacked privileges on `public.ha_test` and its sequence. SQL permission troubleshooting is intentionally out of scope; this is an application/database authorization prerequisite, not a Kubernetes Service failure.
- A controlled-switchover endpoint update and client reconnection test have not yet been run.

**Production design — recommendation, not implemented here**
- Applications use the CNPG RW Service DNS name (or a deliberately designed connection-pooling layer) rather than Pod IP addresses.
- Connection pools use bounded connection and statement timeouts, health checks, and retry policies with backoff.
- Retry logic accounts for transaction ambiguity: do not blindly replay non-idempotent operations if the client cannot determine whether the original transaction committed.
- Monitor connection errors, failover duration, replication health, and application-visible recovery.
- Use TLS, least-privilege database credentials, secret management, and network controls appropriate to the environment.

### 23.4 HA-09 — planned verification sequence

The following checks are deliberately separate. A successful endpoint inspection alone does not prove application connectivity or reconnect behavior.

| Check | What it establishes | Status |
|---|---|---|
| Inspect `postgres-ha-rw` Endpoints | Shows the current backend Pod IP selected for the RW Service. Compare it with the current primary Pod IP. | **PASS — current snapshot** |
| Inspect the RW Service object | Confirms Service type, ClusterIP, port, and selector. | **PASS** |
| Connect a PostgreSQL client through Service DNS | Confirms a client can reach PostgreSQL through the stable Service identity. | **PASS — TLS 1.3; reached primary** |
| Execute a test write through the RW Service and read it back | Confirms the RW Service reaches a writable primary for this test. | **BLOCKED — database authorization** |
| Change primary role and inspect the RW backend again | Confirms the Service backend follows the new primary. | **PENDING — next infrastructure test** |
| Test client reconnect after a role change | Evaluates application/client recovery; requires a client process with explicit retry behavior. | **PENDING** |

**First endpoint-inspection command (run from the Mac host):**

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get endpoints postgres-ha-rw -n postgres -o wide
~~~

Compare the returned endpoint address with the current primary Pod IP. At the time this section was added, the expected primary Pod IP from the latest HA-05 observation is `10.42.1.6`; this is an expectation to check, not a newly verified endpoint result.

**Safety and interpretation:** this inspection is read-only. Do not change or delete the Service, EndpointSlices, Pods, or PVCs as part of this check. The cluster currently uses asynchronous replication, so this test plan does not establish zero RPO or zero data loss.


### 23.5 HA-09 execution log — RW Service and client connectivity (20 December 2026)

This section records the actual commands and observations from the HA-09 session. Successful PostgreSQL connectivity is not the same as a successful application write or a verified reconnect after failover.

#### A. RW Service and backend inspection — PASS

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get endpoints postgres-ha-rw -n postgres -o wide
~~~

Observed:

~~~text
NAME             ENDPOINTS        AGE
postgres-ha-rw   10.42.1.6:5432   7h31m
~~~

Kubernetes warned that the legacy \`v1 Endpoints\` API is deprecated in Kubernetes 1.33 and later and recommends \`discovery.k8s.io/v1 EndpointSlice\`. The command still returned the endpoint successfully; prefer EndpointSlice inspection for future checks.

~~~bash
multipass exec k3s-server -- sudo k3s kubectl get svc postgres-ha-rw -n postgres -o wide
~~~

Observed:

~~~text
NAME             TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE     SELECTOR
postgres-ha-rw   ClusterIP   10.43.141.26   <none>        5432/TCP   7h32m   cnpg.io/cluster=postgres-ha,cnpg.io/instanceRole=primary
~~~

**Interpretation:** the Service is internal to Kubernetes (\`ClusterIP\`), exposes TCP port \`5432\`, and selects the CNPG primary role. Its observed backend \`10.42.1.6:5432\` matched the then-current primary Pod IP for \`postgres-ha-1\` on \`k3s-worker1\`.

#### B. Temporary client Pod and Secret mount — PASS

A temporary Pod named \`pg-client\` was created in namespace \`postgres\` using image \`postgres:17\`. The existing Kubernetes Secret \`app-db-secret\` was mounted read-only at \`/etc/db-secret\`.

The first client used \`sleep 3600\` and exited normally after one hour (exit code 0). A subsequent creation attempt placed \`--overrides\` after the \`--\` separator, causing that string to be passed to the container; the Pod exited with code 1. The command was corrected by placing \`--overrides\` before \`--command\`, and the final client used \`sleep infinity\`.

Final client status:

~~~text
NAME        READY   STATUS    RESTARTS   AGE
pg-client   1/1     Running   0          20s
~~~

Secret mount inspection:

~~~bash
multipass exec k3s-server -- sudo k3s kubectl exec pg-client -n postgres -- sh -c 'ls -l /etc/db-secret'
~~~

The mounted filenames \`password\` and \`username\` were present. Their values were not printed in this verification.

#### C. Connection through the RW Service DNS — PASS

From inside the \`pg-client\` Pod, the connection used the mounted Secret files and stable in-cluster Service DNS:

~~~bash
PGPASSWORD="$(cat /etc/db-secret/password)" psql \\
  -h postgres-ha-rw.postgres.svc.cluster.local \\
  -p 5432 \\
  -U "$(cat /etc/db-secret/username)" \\
  -d app
~~~

Observed connection:

~~~text
psql (17.12 (Debian 17.12-1.pgdg13+1), server 19.0 (Debian 19.0-2.pgdg13+1))
WARNING: psql major version 17, server major version 19.
         Some psql features might not work.
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off, ALPN: postgresql)
Type "help" for help.

app=>
~~~

The client/server major-version warning is expected because the temporary client is PostgreSQL 17 while the server is PostgreSQL 19. It did not prevent this connection. TLS 1.3 was negotiated.

The responding server was identified with a read-only query:

~~~sql
SELECT
    inet_server_addr() AS server_ip,
    inet_server_port() AS server_port,
    pg_is_in_recovery() AS is_standby,
    current_database() AS database_name,
    current_user;
~~~

Observed:

~~~text
 server_ip | server_port | is_standby | database_name | current_user
-----------+-------------+------------+---------------+--------------
 10.42.1.6 |        5432 | f          | app           | app
(1 row)
~~~

**Interpretation:** the client used the RW Service DNS name and reached server IP \`10.42.1.6\`; \`is_standby = false\` confirms the responding instance was not in recovery and was the primary at the time of the query. This verifies in-cluster name resolution, Service routing, database authentication, and TLS connectivity to the primary.

#### D. Application write authorization — BLOCKED, not an infrastructure failure

A test insert through the same RW Service connection was attempted:

~~~sql
INSERT INTO ha_test (message)
VALUES ('HA-09 RW Service connectivity write test')
RETURNING id, message;
~~~

PostgreSQL returned:

~~~text
ERROR:  permission denied for table ha_test
~~~

The table was owned by \`postgres\` and had no explicit privileges granted to \`app\`. An administrator granted:

~~~sql
GRANT SELECT, INSERT ON TABLE public.ha_test TO app;
~~~

The next insert attempt reached PostgreSQL but returned:

~~~text
ERROR:  permission denied for sequence ha_test_id_seq
~~~

The table grant alone did not provide the sequence privilege required by the generated ID. The user chose to stop SQL permission troubleshooting and keep the lab focused on Kubernetes/CNPG infrastructure. No sequence grant was made and no successful application insert was recorded.

**Classification:**
- RW Service connectivity: **PASS**.
- Authentication and TLS: **PASS**.
- Correct primary reached: **PASS**.
- Application write authorization: **BLOCKED by PostgreSQL object privileges**.
- Successful write/read-back through the application role: **NOT VERIFIED**.
- This permission error is not a Kubernetes Service, DNS, CNPG routing, or network failure.

The table grant is a database-level change made during this test. No ownership transfer or superuser grant was performed.

#### E. Credential-handling note

During troubleshooting, a command displayed the Base64-encoded data fields of Kubernetes Secret \`app-db-secret\`. Base64 is reversible and must not be treated as encryption. The credential value is intentionally not reproduced here. Rotate the application database password and update the Kubernetes Secret before treating this credential as suitable for any shared or production-like environment. Never commit Secret values or paste them into logs/documentation.

#### F. HA-09 result and remaining infrastructure validation

**Result: PARTIALLY VERIFIED.**

Verified:
1. The CNPG RW Service exists as an internal ClusterIP Service.
2. The Service selects the primary-role instance and exposes port 5432.
3. Its observed backend matched the current primary Pod IP.
4. A temporary in-cluster client mounted the Kubernetes Secret read-only.
5. The client connected using the stable RW Service DNS name.
6. TLS 1.3 was negotiated and a read-only identity query confirmed the connection reached the writable primary.

Not yet verified:
1. A successful application-role write and read-back through the RW Service (blocked by table/sequence authorization).
2. The RW Service endpoint changing to the newly promoted primary after a controlled switchover.
3. Client behavior when an existing database session is interrupted by a primary role change.
4. Application or connection-pool retry/reconnect behavior after that role change.
5. Read-only Service (\`-ro\`) connectivity.

**Next infrastructure test:** perform a controlled CNPG switchover using the established safe procedure. Before and after the role change, inspect the primary Pod and the RW Service's EndpointSlice (prefer EndpointSlice over the deprecated Endpoints API), compare the selected backend with the new primary, and reconnect the temporary client using the same unchanged Service DNS name. Do not perform a forced promotion or delete PVCs. Record connection interruption and recovery; do not claim automatic recovery of an already-open TCP session.

**Production design comparison — not implemented:** a production application would use the stable CNPG RW Service or an explicitly designed pooler endpoint, hold credentials in a managed secret store, apply least-privilege database grants through controlled database migrations, and implement bounded reconnect/retry behavior with transaction-safety handling. Production-grade storage, independent failure domains, monitoring, backup/PITR, and DR remain separate workstreams.

## 24. Next-stage HA/DR modernization plan — VMware Fusion K3s lab (planned)

**Status: REMAINING HA/DR MODERNIZATION ROADMAP.** CNPG operator HA, three-server K3s control-plane HA, storage HA, and independent off-Mac DR are not implemented. A manual PostgreSQL base backup and separate-cluster restore are now verified; scheduled execution, PITR, measured RPO/RTO, and an independent backup failure domain remain pending. This roadmap applies to the current VMware Fusion lab (K3s server at `172.16.204.133`, workers at `172.16.204.134`, `172.16.204.135`, and `172.16.204.136`). It is separate from the historical Multipass build and its recorded test results. Preserve the existing VMware cluster and PostgreSQL data while assessing and expanding it.

### Objective

Evolve the current single-control-plane K3s + three-instance CloudNativePG lab toward a production-style architecture, learning and testing each availability layer independently:

1. CloudNativePG operator availability.
2. Kubernetes control-plane availability.
3. Dedicated PostgreSQL worker placement.
4. Storage resilience independent of an individual worker's local disk.
5. Disaster recovery in a separate failure domain.

These layers address different failure modes. Operator redundancy does not replace Kubernetes API availability; PostgreSQL streaming replication does not provide storage portability or an independent DR copy.

### Current VMware baseline (known facts)

| Component | Current state |
|---|---|
| Physical host | One Intel MacBook Pro; 32 GiB RAM and 12 logical CPU cores |
| K3s control plane | One server VM, node name `master`, IP `172.16.204.133` |
| K3s workers | `k3s-worker1` (.134), `k3s-worker2` (.135), `k3s-worker3` (.136) |
| Kubernetes | K3s `v1.37.4+k3s1` |
| CNPG operator | One controller-manager Pod; last observed on `k3s-worker3` |
| PostgreSQL | CNPG Cluster `postgres-ha`, three instances, one primary and two asynchronous replicas |
| Storage | 5 GiB per instance on node-local `local-path` PVCs |
| Failure-domain limitation | All VMs share one physical Mac; host failure affects the entire lab |

The current CNPG operator placement was observed with:

```bash
ssh k3s-server 'sudo kubectl get pods -n cnpg-system -o wide'
```

Last observed operator Pod: `cnpg-controller-manager-7ddcbd45c5-zw2tj`, on `k3s-worker3`, Pod IP `10.42.4.3`. Recheck live state before making scheduling changes.

### Phase 0 — Baseline and capacity assessment

**Goal:** establish a reliable inventory and recovery point before changing scheduling or cluster topology.

- [ ] Record Mac host CPU, memory, disk capacity and available disk.
- [ ] Record each VM's vCPU, RAM, virtual disk size, free filesystem space and network configuration.
- [ ] Verify all K3s node names, IPs, roles, labels, taints and readiness.
- [ ] Identify the K3s datastore in use and document the current server configuration.
- [ ] Record CNPG operator version, installation method, Deployment configuration, resource requests/limits, scheduling rules and Pod placement.
- [ ] Record PostgreSQL Cluster specification, primary/replica placement, PVC/PV/StorageClass details, replication mode and current health.
- [ ] Verify a usable database backup and document how it would be restored. Do not treat WAL archiving status alone as proof of a recoverable backup.
- [ ] Capture a clean baseline of Services/EndpointSlices, Pods, PVCs, node conditions and replication state.
- [ ] Update the architecture and test log before making changes.

**Exit criteria:** current topology and resource headroom are documented; backup/recovery prerequisites and rollback steps are understood.

### Phase 1 — CloudNativePG operator HA

**Goal:** make the operator deployment resilient to an operator Pod or eligible node failure.

- [ ] Review the installed CNPG version's official guidance for operator replicas and leader election before changing the Deployment.
- [ ] Confirm whether the current installation method supports safely configuring multiple replicas; do not mix Helm and manually managed resources without resolving ownership.
- [ ] Plan two operator replicas with leader election, if supported by the installed release and deployment method.
- [ ] Spread replicas across separate eligible nodes using pod anti-affinity or topology spread constraints.
- [ ] Set appropriate resource requests/limits and monitor operator health and leader-election behavior.
- [ ] Apply the change during a controlled maintenance window and verify the elected leader and standby replica.
- [ ] Test deletion/restart of one operator Pod and, separately, loss of its hosting worker.
- [ ] Verify the PostgreSQL primary and replicas continue serving/replicating during operator interruption.
- [ ] Verify reconciliation resumes after an operator leader becomes available.

**Exit criteria:** operator leadership recovers after a tested Pod interruption, and the database's behavior during operator unavailability is documented.

**Important limitation:** multiple operator replicas do not remove the single K3s API/control-plane failure domain. The operator needs the Kubernetes API to reconcile resources.

### Phase 2 — K3s control-plane HA with embedded etcd

**Goal:** remove the single K3s server as the Kubernetes API and datastore single point of failure.

- [ ] Review K3s HA embedded-etcd requirements and the current installation's compatibility before converting or rebuilding.
- [ ] Decide whether to build a clean three-server cluster alongside the existing lab or perform a carefully planned migration. Do not assume an existing single-server datastore can be converted in place without risk.
- [ ] Plan three K3s server nodes with embedded etcd and an odd-member quorum.
- [ ] Provide a stable API registration endpoint/load balancer for joining agents and clients.
- [ ] Verify certificates, server tokens, node addresses, firewall rules, time synchronization and datastore backup procedures.
- [ ] Join the server nodes and verify etcd membership and cluster health.
- [ ] Test the loss of one server and confirm API availability with the remaining quorum.
- [ ] Restore the failed server and verify it rejoins cleanly.
- [ ] Test worker scheduling and CNPG reconciliation during a single control-plane-node outage.

**Exit criteria:** three-server embedded-etcd cluster is healthy, and a one-server failure test preserves API availability and quorum.

**Lab limitation:** three server VMs on one Mac only demonstrate VM-level behavior. They do not provide independent physical-host, rack, power or availability-zone resilience.

### Phase 3 — Dedicated PostgreSQL worker pool

**Goal:** separate database workloads from general system/control-plane workloads and make placement explicit.

- [ ] Define dedicated database-worker labels and taints/tolerations.
- [ ] Decide which nodes are eligible for PostgreSQL and which are reserved for system services.
- [ ] Configure CNPG instance placement and anti-affinity/topology spread so database instances occupy separate eligible workers.
- [ ] Confirm sufficient CPU, memory and disk capacity for three PostgreSQL instances plus Kubernetes system workloads.
- [ ] Verify primary and replicas are distributed as intended.
- [ ] Test primary Pod failure, replica worker failure and database worker recovery as separate scenarios.
- [ ] Record application-visible interruption, recovery time, replication state and data-loss exposure.

**Exit criteria:** database placement is intentional, verified, and repeatable; failure tests distinguish Pod failure from worker and storage failure.

### Phase 4 — Storage resilience

**Goal:** avoid depending on a single worker's local disk for durable database recovery.

- [ ] Evaluate CSI-backed storage options appropriate to the lab and production target (for example, a supported distributed storage system or cloud block storage).
- [ ] Review capacity, replication factor, failure domains, performance, backup integration and operational overhead before choosing a platform.
- [ ] Design storage placement and failure behavior before migrating any PostgreSQL PVC.
- [ ] Test dynamic provisioning, attachment, detach/reattach and recovery after a worker outage using disposable test volumes first.
- [ ] Plan and execute any PostgreSQL storage migration only with a verified backup and documented rollback.
- [ ] Verify data integrity and database recovery after storage failure tests.
- [ ] Document the distinction between storage replication, PostgreSQL streaming replication and independent backups.

**Exit criteria:** a tested storage design can recover data after the defined node/storage failure; do not claim storage HA merely because a CSI driver is installed.

**Design note:** keep separate PostgreSQL data volumes for each CNPG instance. Do not mount one writable PostgreSQL data directory simultaneously into primary and standby instances.

### Phase 5 — Disaster recovery

**Goal:** recover PostgreSQL in a separate failure domain if the primary Kubernetes environment or site is lost.

- [ ] Define business-oriented RPO and RTO targets before choosing the DR design.
- [ ] Configure supported CNPG base backups and WAL archiving to independent object storage.
- [ ] Protect backup credentials and object storage with least privilege, encryption and retention/immutability controls appropriate to the environment.
- [ ] Verify backup completion and WAL continuity; monitor backup and archive failures.
- [ ] Build a separate DR Kubernetes environment or otherwise isolated recovery target.
- [ ] Choose and document the recovery model: restore/PITR, or a continuously maintained standby where justified.
- [ ] Perform a restore into a separate cluster and validate database consistency and application access.
- [ ] Simulate primary-environment loss and execute the DR runbook.
- [ ] Measure actual RPO/RTO, document gaps, and repeat the exercise after fixes.
- [ ] Document failback and the prevention of split-brain or dual-writer operation.

**Exit criteria:** an independent recovery copy exists and a full recovery exercise has succeeded within the agreed RPO/RTO. A configured backup job alone is not a DR test.

### Target logical architecture (production design; not implemented)

```text
Independent infrastructure / failure domains
|
+-- Kubernetes control plane
|   +-- K3s server 1 (embedded etcd)
|   +-- K3s server 2 (embedded etcd)
|   +-- K3s server 3 (embedded etcd)
|   +-- Stable Kubernetes API endpoint
|
+-- System / general-purpose worker pool
|   +-- CNPG operator replica 1
|   +-- CNPG operator replica 2 (leader election)
|
+-- Dedicated PostgreSQL worker pool
|   +-- PostgreSQL instance (primary or standby)
|   +-- PostgreSQL instance (primary or standby)
|   +-- PostgreSQL instance (primary or standby)
|   +-- Resilient CSI-backed persistent storage
|
+-- Independent backup / DR failure domain
    +-- Base backups and archived WAL
    +-- Separate recovery cluster or standby
    +-- Tested restore / promotion / failback runbooks
```

The diagram is conceptual. Production placement should span genuinely independent failure domains (such as separate availability zones); separate VMs on one physical host are not equivalent.

### Project-wide validation and evidence

| Area | Required evidence |
|---|---|
| Operator HA | Leader/standby status and successful operator Pod/node interruption test |
| Control-plane HA | Three healthy etcd members and successful one-server failure test |
| PostgreSQL HA | Primary/replica health, replication state, failover and client reconnection observations |
| Storage HA | PVC/volume recovery and data-integrity verification after a defined failure |
| DR | Successful restore or standby recovery, measured RPO/RTO and documented failback |

For every stage, record the exact environment, commands, timestamps, observed output, result, limitations and rollback/recovery steps. Mark a stage **PASS** only after the stated evidence is captured. Keep lab-verified facts separate from production recommendations and planned work.

### Safety and sequencing rules

- Preserve the existing VMware cluster as the reference environment until a migration/rebuild strategy is agreed.
- Do not power off nodes, change scheduling, restart operators, alter PVCs or modify the K3s datastore during Phase 0 inventory.
- Take and verify backups before disruptive changes.
- Use disposable data and isolated test workloads for destructive storage and failure exercises.
- Run one failure scenario at a time; do not combine control-plane, primary, worker and storage failures in the same initial test.
- Do not assume asynchronous replication provides zero RPO.
- Do not infer exact RTO from a successful recovery; measure it.
- Do not represent the single-Mac lab as production-grade physical HA or DR.

**Next action:** complete Phase 0 inventory and capacity assessment. No Phase 1 changes should be made until the current operator installation method, resource headroom, and backup/recovery position are understood.



## 25. Standalone etcd logical quorum learning lab (planned)

We selected a lightweight, isolated three-member etcd experiment on the existing k3s-server VM. It uses three independent etcd processes, ports, and data directories on loopback. This demonstrates Raft quorum and member-failure behavior without changing the K3s SQLite datastore or the CNPG/PostgreSQL cluster.

**Important:** this is a logical quorum exercise, not physical HA. All three processes share one VM and one Mac host. The current K3s cluster remains SQLite-backed; the standalone etcd cluster is not connected to Kubernetes.

See [Standalone etcd quorum learning lab](docs/etcd-quorum-logical-lab.md) for the topology, resource approach, quorum tables, healthy/one-member-down/two-members-down/recovery scenarios, safety boundaries, and completion tracker. The design is approved but not yet deployed or tested.


## 26. Raft, etcd, and quorum — concepts with practical examples

This section explains the consensus concepts behind the standalone etcd learning lab in Section 25. The examples are educational; they do not mean that etcd has been installed or connected to the current K3s cluster.

### 26.1 What is etcd?

**etcd** is a distributed, consistent key-value store. Kubernetes uses its datastore to persist important cluster state, such as API objects and configuration. When a Kubernetes cluster uses etcd, the API server reads and writes cluster state through it.

Think of it as the Kubernetes control plane's trusted record book: a change should be accepted only when the datastore's consensus rules say it is committed.

Our current VMware K3s installation was inspected and found to use a SQLite database at `/var/lib/rancher/k3s/server/db/state.db`; an embedded-etcd data directory was not present in that inspection. The standalone etcd lab planned in Section 25 is separate and will not replace or modify that SQLite datastore.

### 26.2 What is Raft?

**Raft** is a consensus algorithm. It allows a group of members to agree on an ordered log of changes, even when a member or network connection fails.

A Raft cluster has:
- **Voters:** members that participate in consensus and count toward quorum.
- **Leader:** one elected voter that coordinates log replication. The leader is also a voting member; it is not an extra member.
- **Followers:** the other members, which receive and replicate the leader's log entries.
- **Log:** the ordered record of proposed changes.

For a normal write, a client sends a request to the cluster. The leader appends the proposed change to its log and replicates it to followers. Once the entry is replicated to a majority, Raft can commit it (subject to Raft's term and log rules). The cluster then applies the committed change consistently.

A majority matters because two different majorities in the same fixed membership must overlap in at least one member. That overlap helps prevent two isolated groups from independently committing conflicting histories.

### 26.3 What is quorum?

**Quorum means the minimum majority of voting members required for the cluster to make progress and commit changes.**

Formula:

```text
quorum = floor(number_of_voting_members / 2) + 1
```

| Voting members | Quorum required | Members that may be unavailable while retaining quorum |
|---:|---:|---:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |
| 7 | 4 | 3 |

An odd number is commonly chosen because adding an even-numbered voter often does not increase the number of failures the cluster can tolerate. For example, both three and four voters require a majority of two and three respectively, and each can tolerate only one unavailable voter.

### 26.4 Three-voter example: one Raft cluster

Our planned learning topology has three etcd processes. They are three members of **one cluster**, not three separate clusters:

```text
                 One Raft / etcd cluster
                 Quorum = 2 of 3
                         |
                  +--------------+
                  |   etcd-1     |
                  |   LEADER     |
                  |   voter 1    |
                  +--------------+
                    /          \\
                   /            \\
          +--------------+  +--------------+
          |   etcd-2     |  |   etcd-3     |
          |   FOLLOWER   |  |   FOLLOWER   |
          |   voter 2    |  |   voter 3    |
          +--------------+  +--------------+
```

The leader is included in the three voters. It is not “one leader plus three followers.” The cluster has three voters total, so two members form a majority.

**Healthy example**
1. etcd-1 is leader; etcd-2 and etcd-3 are followers.
2. A client sends a write to the cluster.
3. The leader replicates the log entry.
4. The entry reaches a majority of two members.
5. The entry can be committed and applied.

**One member fails**
- If etcd-3 stops, etcd-1 and etcd-2 remain.
- Two of the three voters are available, so quorum remains.
- The cluster can continue to make progress, assuming the remaining members can communicate and the leader is available or a new leader can be elected.
- When etcd-3 returns with its original data directory, it can catch up with the cluster.

**The leader fails**
- If etcd-1 stops, etcd-2 and etcd-3 remain.
- The two remaining voters still form a quorum.
- They can elect a new leader and continue after election.
- Clients may see a short interruption while the election takes place; quorum does not mean zero downtime.

**Two members fail**
- If etcd-2 and etcd-3 stop, only etcd-1 remains.
- One of three is not a majority.
- The remaining process cannot commit new cluster changes by itself.
- Restore a member and regain a majority; do not delete member data or force-reinitialize the cluster as a shortcut.

### 26.5 Why not use two voters?

With two voters, quorum is two. Both must be available to make progress. If either voter fails or communication between them is lost, the cluster has no majority.

That is why a three-voter design is a useful small HA topology: it can tolerate one unavailable voter while retaining a majority. In production, those voters must also be placed in genuinely independent failure domains.

### 26.6 Our Mac lab example: three processes, one VM

The planned experiment uses the existing `k3s-server` VM (`172.16.204.133`) and runs three separate etcd processes on loopback:

| Member | Client URL | Peer URL | Data directory |
|---|---|---|---|
| etcd-1 | `127.0.0.1:2379` | `127.0.0.1:2380` | `/var/lib/etcd-lab/member1` |
| etcd-2 | `127.0.0.1:2479` | `127.0.0.1:2480` | `/var/lib/etcd-lab/member2` |
| etcd-3 | `127.0.0.1:2579` | `127.0.0.1:2580` | `/var/lib/etcd-lab/member3` |

Each process has a distinct member name, client port, peer port, and persistent data directory. All three are configured as members of the same initial cluster. The URLs bind to loopback so this learning cluster is not exposed to the VM network.

This setup demonstrates the Raft protocol and quorum arithmetic, but it does **not** demonstrate host-level high availability:
- All three voters share one Ubuntu VM.
- All three share the same virtual disk and physical Mac.
- If the VM or Mac fails, all three voters disappear together.
- Separate processes and ports are not separate failure domains.

The selected design is intentionally small for a Mac with 12 logical CPU cores and 32 GiB RAM. We will recheck free disk, memory, and CPU before installation. The processes will remain independent of K3s and CNPG.

### 26.7 Three different protection layers — do not confuse them

| Layer | What it protects | Example in this project |
|---|---|---|
| Kubernetes datastore consensus | Consistent Kubernetes control-plane state and API progress | K3s embedded etcd in a future three-server design; the current VMware K3s server was found using SQLite |
| PostgreSQL HA replication | Database availability after a PostgreSQL instance/Pod failure | CNPG primary plus two asynchronous streaming replicas |
| Backup and disaster recovery | Recovery from data loss, corruption, or loss of the primary environment | Independent base backups plus archived WAL, restored into a separate recovery environment |

These mechanisms solve different problems. etcd quorum does not replicate PostgreSQL table data. PostgreSQL streaming replication does not provide Kubernetes API quorum. Neither replaces an independent backup and a tested restore.

### 26.8 Planned hands-on quorum tests

The standalone lab in Section 25 will use these scenarios after installation:

| Test | Action | Expected concept to demonstrate |
|---|---|---|
| Q-01: healthy | Check all three members and write/read a test key | Three voters are healthy; quorum is 2 |
| Q-02: one follower down | Stop one follower and write/read through the remaining cluster | Two of three voters retain quorum |
| Q-03: leader down | Stop the current leader | Remaining two elect a leader; client may briefly retry |
| Q-04: two members down | Stop two members and attempt a bounded-time request | One voter cannot form quorum or commit a new write |
| Q-05: recovery | Restart stopped members with their original data directories | Members rejoin and cluster returns to healthy state |

These are expected outcomes, not completed test results. We will capture actual commands and outputs before marking any scenario PASS. Never use `--force-new-cluster`, erase a member data directory, or re-bootstrap the cluster during a failure test.

### 26.9 Production design comparison

For a production Kubernetes control plane using embedded etcd, a common small HA design has three K3s server nodes, each running an etcd member, with a stable Kubernetes API endpoint in front of the servers. The three servers should be distributed across independent physical hosts and, where applicable, separate racks or availability zones. Backups of the etcd datastore and tested restore procedures are also required.

Three etcd processes on one VM are only a learning simulation. Three server VMs on one Mac would still share a physical failure domain. The production architecture is a design target, not a capability currently implemented in this lab.

**References:** [Raft consensus paper](https://raft.github.io/raft.pdf) · [etcd documentation](https://etcd.io/docs/) · [K3s high availability with embedded etcd](https://docs.k3s.io/datastore/ha-embedded)


## 27. VMware Fusion: three-server K3s embedded-etcd HA plan (planned)

The current VMware lab has one SQLite-backed K3s server and three worker nodes. The next control-plane evolution is to use three K3s server VMs with K3s-managed embedded etcd (three voters, quorum two), while preserving the existing three CNPG/PostgreSQL worker VMs.

**This is a plan only.** No new server VMs have been created and the SQLite datastore has not been converted. The six VMs will still run on one physical Intel MacBook Pro, so this is a control-plane HA learning exercise and not physical-host HA.

The detailed plan records the verified December 22, 2026 baseline, Mac capacity assessment, proposed VM sizing, backup and recovery prerequisites, phased SQLite-to-etcd migration, stable API endpoint requirements, network/security considerations, failure tests, risks, and production comparison:

- [VMware Fusion K3s three-server embedded-etcd HA plan](docs/vmware-k3s-three-server-etcd-ha-plan.md)

Keep this actual K3s embedded-etcd plan separate from the standalone three-process etcd logical-quorum exercise in Section 25. The standalone exercise is not the K3s datastore and must never be connected to the cluster.


## 28. PostgreSQL backups: Garage S3 object storage and Barman Cloud

### 28.1 How cert-manager works and why this lab uses it

**cert-manager is a Kubernetes certificate lifecycle controller.** It automates requesting, issuing, storing, renewing, and (where configured) distributing TLS certificates. It does not create a public certificate authority automatically, encrypt PostgreSQL data by itself, or replace Kubernetes Secrets and RBAC.

The main resources and components are:

| Component | Responsibility |
|---|---|
| `Issuer` | Defines a certificate issuer within one namespace. |
| `ClusterIssuer` | Defines an issuer that can be referenced across namespaces. |
| `Certificate` | Declares the requested DNS names, issuer, validity settings, and target Secret. |
| cert-manager controller | Watches certificate resources, creates certificate requests, talks to the selected issuer, and renews certificates before expiry. |
| cert-manager webhook | Validates and defaults cert-manager API resources; the Kubernetes API server communicates with it using TLS. |
| CA injector (`cainjector`) | Copies CA bundles into annotated webhook/API-service configurations so Kubernetes can trust their serving certificates. |

**Typical lifecycle:** an administrator creates an `Issuer` or `ClusterIssuer`, then a `Certificate` resource. cert-manager generates a private key and CertificateRequest, asks the selected issuer to sign it, and stores the resulting certificate and key in the named Kubernetes TLS Secret. It monitors expiry and renews/reissues the certificate when needed. Workloads consume the Secret; the exact reload behavior depends on the workload.

**Why it is needed for this backup integration:** the Barman Cloud CNPG-I plugin runs as a separate Kubernetes service. CloudNativePG secures operator-to-plugin communication with mutual TLS (mTLS), so both sides authenticate using certificates. The plugin installation creates certificate resources and an issuer; cert-manager is the recommended way to manage those certificates and their lifecycle. You can supply your own certificate bundles instead, but that requires managing issuance, trust, renewal, and rotation yourself.

**What cert-manager will and will not do in this lab:**

- It will provide the certificate automation needed for the Barman Cloud plugin's secure operator/plugin channel.
- It will not create the Garage S3 access key, store the S3 credentials for us, configure WAL archiving, or perform PostgreSQL backups.
- It will not automatically enable TLS for the Garage HTTP endpoint or PostgreSQL client connections.
- Installing cert-manager alone does not prove that the plugin mTLS path works; we must install the plugin, inspect its Certificate/Secret resources, and verify its deployment and plugin registration.

For this lab, the intended flow is:

```text
Kubernetes API
   |
   +-- cert-manager CRDs and webhook
   |
   +-- Issuer / Certificate resources created for Barman Cloud
             |
             v
       cert-manager controller
             |
             v
       TLS Secrets (client and server certificates)
             |
             v
CloudNativePG operator <==== mTLS ====> Barman Cloud plugin
                                           |
                                           v
                                     Garage S3 API
```

This is a conceptual flow; the actual Secret names and Certificate resources are created by the selected plugin release and must be verified from the installed manifests.

**Lab versus production:** the plugin's self-signed issuer is suitable for establishing a scoped trust relationship inside this lab. Production PKI should use an approved issuer and explicit certificate lifecycle, access-control, trust-distribution, backup, and rotation policies. Do not treat a self-signed issuer as a publicly trusted certificate authority.

Official references: [cert-manager concepts](https://cert-manager.io/docs/concepts/), [Certificate resources](https://cert-manager.io/docs/usage/certificate/), [Issuer and ClusterIssuer](https://cert-manager.io/docs/concepts/issuer/), [Barman Cloud plugin requirements](https://cloudnative-pg.io/plugin-barman-cloud/docs/intro/), and [CloudNativePG plugin mTLS](https://cloudnative-pg.io/documentation/current/cnpg_i/).

The current object-store deployment is **Garage v2.6.0 in Docker on the Mac**. RustFS was attempted first, but its readiness endpoint remained degraded: storage and IAM were unavailable, storage read/write quorum was false, and logs reported no formatted disks (`formats_total: 2`, `formats_present: 0`). RustFS was stopped and the entire `~/rustfs` directory (approximately 10 GiB, including source/build output, data, logs, and local credential files) was removed on 22 December 2026. No RustFS process or listener remained on ports 9000/9001.

Garage is running as container `garage-s3` from pinned image `dxflrs/garage:v2.6.0`. Its persistent host paths are `~/garage-s3/meta` and `~/garage-s3/data`; configuration and a private environment file are stored under `~/garage-s3`. The Garage S3 endpoint is `http://172.16.204.1:3900`, region `garage`, and bucket `cnpg-backups`. The S3 API is published on the VMware-facing Mac address; the admin API is bound to Mac loopback at `127.0.0.1:3903`. Garage reports one healthy node and replication factor 1.

**Verified on 22 December 2026:** the Garage container is running; its single-node layout and bucket were created; AWS CLI 1.36.27 successfully listed the bucket, uploaded a test object, downloaded it, compared the content, and deleted it. From each of `k3s-worker1`, `k3s-worker2`, and `k3s-worker3`, an unauthenticated HTTP request to the S3 endpoint returned 403. This confirms network reachability and an HTTP response, not authenticated access.

The dedicated least-privilege key `cnpg-barman-cloud` was created and granted read/write access to bucket `cnpg-backups`. Its access and secret values were stored in Kubernetes Secret `postgres-db/garage-s3-credentials`; values are intentionally excluded from this repository. Cert-manager 1.22.0 and Barman Cloud CNPG-I plugin 0.16.0 were installed. The plugin Deployment is running in `cnpg-system`, and its client/server certificate resources report Ready=True.

**Authenticated Kubernetes Pod test passed:** a short-lived AWS CLI Pod scheduled specifically on `k3s-worker1` used the Kubernetes Secret to call `http://172.16.204.1:3900`. It successfully uploaded `connectivity-test.txt` to `cnpg-backups`, downloaded it, checked the downloaded text against the expected marker, and deleted the test object. The final test emitted `S3_AUTHENTICATED_UPLOAD_READ_CONTENT_CHECK_DELETE_PASSED`. This verifies the Pod-to-Garage network path, Secret key wiring, S3 authentication, and basic object operations. It does not verify CNPG plugin-driven WAL archiving or PostgreSQL base backups.

**Updated implementation result (23 December 2026):** The CNPG ObjectStore garage-store is configured and postgres-ha uses the Barman Cloud plugin for WAL archiving. At least one WAL object was independently verified in Garage. Manual Backup postgres-ha-first-manual completed with backup ID 20261223T044243; backup.info, data.tar.gz, and WAL objects were independently listed. ScheduledBackup postgres-ha-daily is configured for 02:00 UTC, but its first scheduled execution is still pending. A separate one-instance Cluster postgres-restore-test restored successfully; its database list, application tables, and exact rows/timestamps matched the source. PITR is not yet tested.

**Failure-domain limitation:** Garage remains a single-node object store on the same physical Mac as the VMware VMs, with replication factor 1 and an HTTP endpoint on the private VMware network. This is not independent disaster recovery. A Mac or host-disk failure can affect both the database lab and its local backup destination. Production guidance remains separately administered object storage in an independent failure domain, with TLS, least privilege, retention/immutability, monitoring, and tested recovery procedures.

For exact manifests, commands, observed output, troubleshooting, and the separation of lab facts from production guidance, follow the [step-by-step Garage + Barman Cloud backup and restore runbook](docs/postgres-garage-barman-cloud-backup-restore-runbook.md). The [PostgreSQL S3 object storage and Garage design](docs/postgres-s3-object-storage-minio-design.md) covers the RustFS-to-Garage decision and architecture.


### 28.2 Authenticated S3 connectivity test from Kubernetes — issues and fixes (22 December 2026)

This section records the actual troubleshooting sequence used to verify that a Kubernetes Pod can authenticate to Garage. The test is a prerequisite check only; it is not a CNPG backup test.

**Test topology and fixed values**

| Item | Verified value |
|---|---|
| Garage S3 endpoint | `http://172.16.204.1:3900` |
| Region | `garage` |
| Bucket | `cnpg-backups` |
| Kubernetes namespace | `postgres-db` |
| Credentials Secret | `garage-s3-credentials` |
| Secret keys | `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY` |
| Test node | `k3s-worker1` |
| AWS CLI image | `public.ecr.aws/aws-cli/aws-cli:latest` |
| AWS CLI version in imported image | `2.44.7` |

The test Pod reads credentials from the Kubernetes Secret using `secretKeyRef`. Secret values, key-file contents, and credential material must never be printed or committed.

**Issue 1 — invalid AWS CLI image tags**

The first image reference, `public.ecr.aws/aws-cli/aws-cli:2`, returned `NotFound`. The alternative `amazon/aws-cli:2` also returned `NotFound`. Kubernetes therefore reported `ErrImagePull` and `ImagePullBackOff`. These were invalid image references, not Garage or S3 authentication failures.

**Fix:** use the verified image reference `public.ecr.aws/aws-cli/aws-cli:latest`. The image was pulled on the Mac and transferred to worker1's K3s containerd image store. This avoided waiting for the worker's registry pull and made the test independent of an in-Pod image download:

```bash
docker save public.ecr.aws/aws-cli/aws-cli:latest \
  | gzip -1 \
  | ssh k3s-worker1 \
    'gzip -dc | sudo k3s ctr -n k8s.io images import -'
```

The imported image was confirmed in the worker's `k8s.io` containerd namespace. Because the image was imported only on worker1, the test Pod was explicitly pinned to `k3s-worker1` and used `imagePullPolicy: IfNotPresent`. Do not assume the image is available on worker2 or worker3.

**Issue 2 — Pod remained in ContainerCreating**

The first replacement Pod remained in `ContainerCreating` and the bounded `kubectl wait` timed out. A timeout by itself does not prove the application test failed; inspect Pod events and container state before diagnosing it. The later attempt did start the AWS CLI container and successfully reached Garage.

**Issue 3 — AWS CLI image does not contain `cmp`**

The first running test uploaded the object successfully; the AWS CLI returned an ETag and VersionId. The shell then stopped at:

```text
/bin/sh: line 1: cmp: command not found
```

The AWS CLI image is a minimal utility image and did not include the external `cmp` program. This was a test-script dependency failure after the upload, not an S3 failure.

**Fix:** avoid assuming that general-purpose Unix utilities exist in the AWS CLI image. The corrected test uses POSIX shell built-ins (`printf`, `read`, and `test`) for the content check. The core container command is:

```sh
set -eu
printf "CNPG Garage test\\n" > /tmp/test-object

aws --endpoint-url http://172.16.204.1:3900 \
  s3api put-object --bucket cnpg-backups \
  --key connectivity-test.txt --body /tmp/test-object

aws --endpoint-url http://172.16.204.1:3900 \
  s3api get-object --bucket cnpg-backups \
  --key connectivity-test.txt /tmp/downloaded-object >/dev/null

IFS= read -r downloaded < /tmp/downloaded-object
test "$downloaded" = "CNPG Garage test"

aws --endpoint-url http://172.16.204.1:3900 \
  s3api delete-object --bucket cnpg-backups \
  --key connectivity-test.txt >/dev/null

echo "S3_AUTHENTICATED_UPLOAD_READ_CONTENT_CHECK_DELETE_PASSED"
```

The Pod environment maps `AWS_ACCESS_KEY_ID` from Secret key `ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY` from `ACCESS_SECRET_KEY`. It also sets `AWS_DEFAULT_REGION=garage` and `AWS_EC2_METADATA_DISABLED=true`. The Pod uses the imported image with `imagePullPolicy: IfNotPresent` and `nodeName: k3s-worker1`.

**Verified result:** the corrected authenticated Pod test completed the upload, download, content comparison, and delete flow and emitted `S3_AUTHENTICATED_UPLOAD_READ_CONTENT_CHECK_DELETE_PASSED`. The temporary test object was deleted. This establishes that:
- the Pod on worker1 can reach the Garage S3 endpoint;
- the Kubernetes Secret contains credentials that the AWS CLI can use;
- the Garage key has the required read/write access to `cnpg-backups`; and
- basic authenticated S3 object operations work from a Kubernetes Pod.

**What this test does not prove:** it does not prove the Barman Cloud plugin can use the credentials, that the CNPG `ObjectStore` is valid, that PostgreSQL WAL files are archived, or that a base backup/restore/PITR works. Those remain separate acceptance tests. The test also does not establish object-store HA: Garage still has one node on the same Mac as the Kubernetes VMs.
