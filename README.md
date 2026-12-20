# PostgreSQL High Availability Lab on Kubernetes (K3s + CloudNativePG)

A hands-on learning lab to build, operate, break, and recover a highly available PostgreSQL cluster on Kubernetes using **K3s**, **CloudNativePG (CNPG)**, **Multipass**, and **Argo CD GitOps**.

> **Status:** Planning / not deployed yet  
> This README records the target architecture and implementation plan. Commands, manifests, resource sizing, and version selections will be added and validated as we build each phase.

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
| macOS + Multipass | Local VM host for the Kubernetes lab |
| Ubuntu VMs | K3s server and worker nodes |
| K3s | Lightweight Kubernetes distribution |
| CloudNativePG | PostgreSQL Kubernetes operator |
| PostgreSQL | Relational database |
| Argo CD | GitOps continuous delivery |
| GitHub | Source of truth for manifests and documentation |
| Kubernetes StorageClass | Persistent storage for PostgreSQL instances |
| Prometheus + Grafana (later phase) | Metrics and dashboards |
| MinIO or S3-compatible object storage (later phase) | Backup and WAL archive destination |

Useful official references:

- [CloudNativePG documentation](https://cloudnative-pg.io/documentation/)
- [CloudNativePG architecture](https://cloudnative-pg.io/docs/current/architecture/)
- [CloudNativePG installation](https://cloudnative-pg.io/documentation/current/installation_upgrade/)
- [CloudNativePG backup and recovery](https://cloudnative-pg.io/documentation/current/backup/)
- [K3s documentation](https://docs.k3s.io/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/)

## 3. Target lab architecture

We will use four Multipass VMs on the Intel MacBook Pro. The following host specifications were checked on **19 December 2026**:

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

- [ ] Check Multipass, Tailscale, and available Mac resources.
- [ ] Create the four Ubuntu VMs.
- [ ] Install K3s on the server VM.
- [ ] Join all three worker VMs.
- [ ] Verify all nodes are `Ready`.
- [ ] Record VM addresses, CPU, memory, and Kubernetes version.

### Phase 2 — Prepare Kubernetes storage and namespaces

- [ ] Inspect available StorageClasses.
- [ ] Understand the K3s local-path provisioner.
- [ ] Create the `postgres` namespace.
- [ ] Test PVC creation and binding.
- [ ] Document node-local storage behavior and limitations.

### Phase 3 — Install CloudNativePG

- [ ] Review the current CloudNativePG compatibility and installation documentation.
- [ ] Install the operator using a documented, version-controlled method.
- [ ] Verify operator Pods and CRDs.
- [ ] Confirm the Kubernetes API recognizes the CNPG `Cluster` resource.

### Phase 4 — Deploy a three-instance PostgreSQL cluster

- [ ] Add a declarative CloudNativePG `Cluster` manifest.
- [ ] Configure three instances and persistent storage.
- [ ] Configure scheduling rules so instances are spread across workers where possible.
- [ ] Create database credentials using Kubernetes Secrets (do not commit real passwords).
- [ ] Verify one primary and two streaming replicas.
- [ ] Inspect PVCs, Pods, Services, and PostgreSQL replication status.

### Phase 5 — Connect and test an application

- [ ] Deploy a simple sample application or PostgreSQL client Pod.
- [ ] Connect writes through the CloudNativePG read/write service (`-rw`).
- [ ] Connect read-only queries through the read-only service (`-ro`).
- [ ] Insert and query sample records.
- [ ] Verify data is replicated to standby instances.

### Phase 6 — High availability and failover exercises

- [ ] Record the current primary instance.
- [ ] Delete the primary Pod and observe operator recovery.
- [ ] Verify a standby is promoted and the `-rw` service points to the new primary.
- [ ] Verify application reconnection and data consistency.
- [ ] Perform a planned switchover.
- [ ] Stop a worker VM and observe Kubernetes scheduling, database health, and storage behavior.
- [ ] Restore the worker and verify replica recovery.
- [ ] Record recovery time and any data loss observed.

**Safety:** These are destructive lab exercises. Use disposable test data only. Never run failure tests against a production database.

### Phase 7 — Backup and recovery

- [ ] Learn the difference between a base backup and WAL archiving.
- [ ] Deploy an S3-compatible destination such as MinIO, or use an S3 bucket.
- [ ] Configure the currently recommended CloudNativePG backup plugin and version.
- [ ] Take an on-demand backup.
- [ ] Configure a scheduled backup.
- [ ] Restore into a separate PostgreSQL cluster.
- [ ] Practice point-in-time recovery (PITR).
- [ ] Document backup verification and recovery steps.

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

**Next step:** Start Phase 1 by checking the Mac and Multipass environment, then create the four VMs and rebuild K3s.
