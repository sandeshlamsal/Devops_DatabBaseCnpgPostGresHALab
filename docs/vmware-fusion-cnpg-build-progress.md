# VMware Fusion K3s + CloudNativePG Lab — Build Progress

**Last updated:** 21 December 2026  
**Status:** Three PostgreSQL instance Pods are Running and distributed one per worker. Primary/standby roles, PVC binding, replication, and failover checks for this VMware rebuild are the next validation steps.

> **Scope:** This document records the current VMware Fusion rebuild. It is separate from the earlier Multipass lab history documented elsewhere in this repository. Do not treat results from the older Multipass environment as verification of this VMware environment.

## 1. Lab environment

The lab is hosted on an Intel MacBook Pro and managed from the Mac terminal over SSH (with Tailscale available for remote access).

| VM role | Hostname | IP address | Resources |
|---|---|---:|---|
| K3s server / control plane | `master` | `172.16.204.133` | 2 vCPU, 5.2 GiB RAM, 30 GB virtual disk |
| Worker 1 | `k3s-worker1` | `172.16.204.134` | 2 vCPU, 5.2 GiB RAM, 30 GB virtual disk |
| Worker 2 | `k3s-worker2` | `172.16.204.135` | 2 vCPU, 5.2 GiB RAM, 30 GB virtual disk |
| Worker 3 | `k3s-worker3` | `172.16.204.136` | 2 vCPU, 5.2 GiB RAM, 30 GB virtual disk |

- Hypervisor: VMware Fusion.
- Guest OS: Ubuntu 26.04.1 LTS, x86_64.
- Kubernetes distribution: K3s `v1.37.4+k3s1`.
- Container runtime: containerd `2.3.8-k3s1`.
- Login account: `sandesh`.
- SSH key authentication and passwordless sudo were configured for lab administration. The passwordless sudo rule is for this isolated lab only and is not a production recommendation.

### Verified Kubernetes foundation

All four nodes joined the same K3s cluster and were reported `Ready`:

| Node | Address | Role | Status |
|---|---:|---|---|
| `master` | `172.16.204.133` | control-plane | Ready |
| `k3s-worker1` | `172.16.204.134` | worker | Ready |
| `k3s-worker2` | `172.16.204.135` | worker | Ready |
| `k3s-worker3` | `172.16.204.136` | worker | Ready |

The K3s default `local-path` StorageClass is installed and is the default StorageClass. It uses the `rancher.io/local-path` provisioner and has `WaitForFirstConsumer` volume binding. Storage expansion is not enabled.

## 2. CloudNativePG operator

CloudNativePG operator version `1.31.0` was installed using the official release manifest:

```bash
sudo kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.31/releases/cnpg-1.31.0.yaml
```

Verified operator state:

- Namespace: `cnpg-system`.
- Deployment: `cnpg-controller-manager`, 1/1 available.
- Controller manager Pod: Running on `k3s-worker3`.
- CNPG CustomResourceDefinitions are registered, including `clusters.postgresql.cnpg.io`.

The operator running on worker 3 does not mean PostgreSQL itself is restricted to worker 3. The operator reconciles CNPG resources and manages database instances across eligible Kubernetes workers.

## 3. PostgreSQL Cluster configuration

A namespace named `postgres-db` was created for this VMware rebuild. The CNPG resource is named `postgres-ha`.

The applied configuration:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-ha
  namespace: postgres-db
spec:
  instances: 3

  affinity:
    enablePodAntiAffinity: true
    topologyKey: kubernetes.io/hostname
    nodeSelector:
      lab-role: postgres-worker

  bootstrap:
    initdb:
      database: app
      owner: app

  storage:
    storageClass: local-path
    size: 5Gi

  resources:
    requests:
      memory: 256Mi
      cpu: 100m
    limits:
      memory: 1Gi
      cpu: "1"
```

Worker nodes were labeled `lab-role=postgres-worker` so the PostgreSQL instances are scheduled on workers rather than the control-plane node.

### Storage allocation

The manifest requests one 5 GiB PVC per PostgreSQL instance: **15 GiB total requested capacity** across the three instances. This is a requested capacity, not a claim that 15 GiB of physical disk is already consumed.

## 4. Verified PostgreSQL Pod placement

On 21 December 2026, the following output was observed while watching the Pods:

```text
NAME            READY   STATUS    RESTARTS   AGE     IP          NODE
postgres-ha-1   1/1     Running   0          10m     10.42.1.4   k3s-worker1
postgres-ha-2   1/1     Running   0          9m20s   10.42.2.4   k3s-worker2
postgres-ha-3   1/1     Running   0          8m23s   10.42.4.6   k3s-worker3
```

**Verified at this checkpoint:**

- Three PostgreSQL Pods exist.
- All three Pods are `Running` and `1/1 Ready`.
- All three show zero restarts in the observed output.
- Exactly one PostgreSQL Pod is placed on each worker node.
- Pod IPs at the time of observation are recorded above; Pod IPs are ephemeral and may change.

This confirms the desired one-instance-per-worker placement for this observation. The anti-affinity configuration expresses a scheduling preference; always inspect actual placement rather than assuming it.

### Important: instance number is not database role

The suffixes `-1`, `-2`, and `-3` identify CNPG instance Pods. They do **not** establish which Pod is primary. The primary can change during failover or switchover. Determine roles from CNPG labels/status and PostgreSQL replication state before recording a primary or standby assignment.

## 5. Next verification steps

The following checks are **not yet recorded as verified for this VMware rebuild**. Run them from the Mac terminal:

```bash
ssh sandesh@172.16.204.133 '
echo "===== CNPG CLUSTER ====="
sudo -n kubectl get cluster postgres-ha -n postgres-db

echo
echo "===== INSTANCE ROLES ====="
sudo -n kubectl get pods -n postgres-db \
  -L cnpg.io/instanceRole -o wide

echo
echo "===== PVC STORAGE ====="
sudo -n kubectl get pvc -n postgres-db

echo
echo "===== SERVICES ====="
sudo -n kubectl get svc -n postgres-db
'
```

Record the observed results before marking these checks complete:

- [ ] CNPG cluster reports healthy / all three instances ready.
- [ ] One primary and two standby roles are identified from live cluster state.
- [ ] All three 5 GiB PVCs are Bound to the expected StorageClass.
- [ ] CNPG read/write and read-only Services are present.
- [ ] PostgreSQL streaming replication is confirmed from the primary and standby instances.
- [ ] A controlled test write is visible on both standbys.
- [ ] A controlled Pod-level failover is tested and documented.
- [ ] Backup and restore are configured and tested.

## 6. Lab limitations and production comparison

### Current lab implementation

- One K3s server/control-plane VM and three worker VMs.
- All four VMs run on one physical Mac through VMware Fusion.
- PostgreSQL uses three CNPG-managed instances, currently one Pod per worker.
- PostgreSQL storage uses K3s `local-path` PVCs.

The `local-path` provisioner stores each volume on the node where it is provisioned. A PostgreSQL Pod restart on the same worker is not the same test as losing that worker and recovering its data on another node. A worker outage can make its local volume unavailable to a replacement Pod on a different worker.

The single Mac is also a shared physical failure domain. A Mac, host-storage, or host-power failure can take down the entire lab. This environment is for learning and controlled experiments; it is not production-grade infrastructure HA or disaster recovery.

### Production architecture considerations — not implemented here

A production design would need independently placed Kubernetes nodes across appropriate failure domains, storage with documented durability and availability guarantees, monitored replication and failover, tested backups and point-in-time recovery, secret management, security controls, and operationally tested application reconnect behavior. Those capabilities must be implemented and verified separately; they are not provided merely by running three PostgreSQL Pods.

## 7. Safe operating rules

- Use disposable test data for failover and recovery exercises.
- Do not delete PVCs as part of a Pod-level failover test.
- Do not simulate worker loss until the local-path storage implications and recovery procedure are understood.
- Never commit passwords, Kubernetes Secret values, private keys, SSH keys, or kubeconfig credentials.
- Capture actual command output and dates. Mark a test complete only after its evidence is observed.
- Keep VMware rebuild results separate from historical Multipass results.
