# Mac, VMware, Docker, and K3s Resource Sizing Snapshot

**Captured:** 22 December 2026, 23:14 CST (Mac local time; equivalent to 23 December 2026, 05:14 UTC).  
**Purpose:** Record the measured host, VMware, Docker Desktop, Kubernetes guest, PostgreSQL, and local backup-service footprint before considering expansion from four to six VMware VMs.

> **Evidence boundary:** These are point-in-time measurements from the user's Mac and guest VMs. They are not a sustained benchmark, capacity guarantee, or production sizing recommendation. CPU usage changes over time. macOS memory accounting, compressed memory, swap, Docker's Linux VM, and VMware process RSS are different accounting views and must not be blindly added together.

## 1. Physical Mac host

| Resource / measurement | Observed value |
|---|---:|
| Hardware architecture | Intel / x86_64 |
| Logical CPUs | 12 |
| Installed physical memory | 34,359,738,368 bytes (32 GiB) |
| Filesystem capacity previously inventoried | 932 GiB |
| Free disk in this capture | Not measured |
| macOS memory-pressure utility output | "System-wide memory free percentage: 77%" |
| macOS `top` CPU idle, samples 2 and 3 | 85.79%, 85.77% |
| macOS `top` CPU user, samples 2 and 3 | 3.20%, 3.19% |
| macOS `top` CPU system, samples 2 and 3 | 11.0%, 11.2% |
| Load averages across three samples | 3.67 / 3.16 / 3.02; 3.34 / 3.10 / 3.00; 3.82 / 3.21 / 3.04 |
| `top` reported physical memory | 32 GiB used; approximately 3,674 MiB wired; approximately 3,752 MiB compressor; 20–23 MiB unused |
| `vm_stat` pages stored by compressor | 3,907,906 pages (about 14.91 GiB logical page content) |
| `vm_stat` pages occupied by compressor | 922,995 pages (about 3.52 GiB physical compressed footprint) |

### Swap

| Measurement | Observed value |
|---|---:|
| Configured swap | 4,096 MiB |
| Swap used | 3,230.25 MiB (about 3.15 GiB) |
| Swap free | 865.75 MiB (about 0.85 GiB) |
| Swap allocation occupied | About 78.9% |

The `vm_stat` Swapins and Swapouts counters are cumulative since boot; they are not current swap allocation. The current swap allocation above came from `sysctl vm.swapusage`. A single snapshot does not establish whether swap is actively churning. The memory-pressure utility's 77% free figure and `top`'s very small unused-page count are different macOS reporting views; record both rather than treating either as a complete memory-capacity measure.

## 2. VMware Fusion guests

Four VMware VM processes were present. The VM process RSS values from `ps` were:

| VM process PID | CPU at process snapshot | RSS |
|---:|---:|---:|
| 2369 | 10.6% | 6,594,532 KiB (~6.29 GiB) |
| 2391 | 13.7% | 5,587,400 KiB (~5.33 GiB) |
| 3029 | 30.5% | 3,870,284 KiB (~3.69 GiB) |
| 5706 | 10.7% | 5,563,836 KiB (~5.31 GiB) |
| **Total** | **Not additive as host CPU capacity** | **21,616,052 KiB (~20.61 GiB RSS)** |

VM process RSS is an operating-system process metric, not an exact count of unique guest physical memory consumed. It may not map one-to-one to configured guest RAM and must not be added directly to Docker container memory or guest `free` output.

### Configured VM inventory

| VM / node | Role | vCPU | Configured guest RAM | Virtual disk | Guest root filesystem |
|---|---|---:|---:|---:|---:|
| `master` (.133) | K3s server / control plane | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| `k3s-worker1` (.134) | K3s worker / CNPG | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| `k3s-worker2` (.135) | K3s worker / CNPG | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| `k3s-worker3` (.136) | K3s worker / CNPG | 2 | ~5.2 GiB | 30 GB | 28 GiB |
| **Total** | **1 server + 3 workers** | **8** | **~20.8 GiB** | **120 GB** | **112 GiB** |

The configured VM allocation is about 66.7% of the host's logical CPU count and 65% of installed RAM. The nominal difference between host RAM and configured guest RAM is not guaranteed free memory; macOS, VMware, Docker Desktop, and other processes also need resources.

### Guest operating-system snapshots

| Guest | vCPU | RAM total | Used | Available | Swap | 1-minute load average | Root used / free |
|---|---:|---:|---:|---:|---:|---:|---:|
| K3s server | 2 | 5.2 GiB | 1.6 GiB | 3.6 GiB | 0 | 0.19 | 4.2 / 23 GiB |
| Worker 1 | 2 | 5.2 GiB | 1.0 GiB | 4.2 GiB | 0 | 0.39 | 6.4 / 20 GiB |
| Worker 2 | 2 | 5.2 GiB | 1.0 GiB | 4.2 GiB | 0 | 0.15 | 5.7 / 21 GiB |
| Worker 3 | 2 | 5.2 GiB | 1.0 GiB | 4.2 GiB | 0 | 0.12 | 5.6 / 21 GiB |

Guest disk figures are rounded as reported by `df -h /`. Each guest had no swap configured. These low guest load averages and available-memory figures describe the guests at capture time; they do not negate host swap usage.

## 3. Docker Desktop and containers

### Docker Engine

| Measurement | Observed value |
|---|---:|
| Docker Engine | 29.8.2 |
| Containers total | 20 |
| Containers running | 4 |
| Memory visible to Docker | 12,537,991,168 bytes (~11.68 GiB) |

Docker's visible memory is the memory limit/capacity reported to the Docker Linux environment. It is not the amount currently consumed by containers and is not an additional host RAM allocation to add to the container totals.

### Container usage snapshot

| Container | CPU snapshot 1 | CPU snapshot 2 | Memory snapshot 1 | Memory snapshot 2 |
|---|---:|---:|---:|---:|
| `garage-s3` | 0.02% | 0.01% | 20.85 MiB | 20.79 MiB |
| `kind-control-plane` | 39.78% | 24.86% | 1.208 GiB | 1.208 GiB |
| `kind-worker` | 4.56% | 4.40% | 384.9 MiB | 388 MiB |
| `kind-worker2` | 2.73% | 4.62% | 333 MiB | 335.7 MiB |
| **Total reported container memory** | — | — | **~1.90 GiB** | **~1.91 GiB** |

The two Docker CPU snapshots are instantaneous samples, not sustained averages. The kind control-plane is the largest Docker container by both memory and observed CPU. Garage is very small in this capture (about 21 MiB).

### Container limits

Docker inspection returned `MemoryLimit=0` and `NanoCPUs=0` for all four running containers. In this inspection output, zero means no per-container memory or CPU limit was configured. They share the Docker environment's available resources.

### Docker Desktop host processes

The listed macOS Docker Desktop processes included several `com.docker.backend` processes, Docker Desktop UI/helper processes, `com.docker.virtualization`, and `com.docker.build`. Their individual RSS values were small in the `ps` output, but these process rows do **not** reveal the complete memory footprint of Docker Desktop's Linux VM. Do not present their summed RSS as total Docker Desktop memory.

### Docker disk footprint

| Docker storage category | Total size | Reclaimable |
|---|---:|---:|
| Images | 10.69 GB | 5.265 GB (49%) |
| Containers | 20.48 MB | 16 MB (78%) |
| Local volumes | 12.99 GB | 1.263 GB (9%) |
| Build cache | 2.539 GB | 1.474 GB |

These are Docker's reported storage accounting values, not a complete Mac free-disk measurement. No cleanup was performed as part of this sizing exercise.

## 4. PostgreSQL, CNPG, and Garage workload

| Component | Current allocation / state |
|---|---|
| CNPG operator | 1.31.0 |
| Source PostgreSQL cluster | `postgres-ha`, 3 instances |
| Source PostgreSQL PVCs | 3 × 5 GiB = 15 GiB requested |
| Isolated restore cluster | `postgres-restore-test`, 1 instance |
| Restore PVC | 1 × 5 GiB = 5 GiB additional requested while retained |
| Total database PVC requests | 20 GiB while source and restore clusters coexist |
| Per-instance PostgreSQL requests | 100m CPU, 256 MiB memory |
| Per-instance PostgreSQL limits | 1 CPU, 1 GiB memory |
| Source cluster aggregate requests | 300m CPU, 768 MiB memory |
| StorageClass | `local-path`, RWO, node-local |
| Replication | Asynchronous streaming |
| Garage | Single Docker container, Garage v2.6.0 |
| Garage replication factor | 1 |
| Garage endpoint | `http://172.16.204.1:3900` |
| Garage reported capacity | 931.5 GiB (reported capacity, not separately reserved disk) |
| Garage data/metadata persistence | Host directories under `$HOME/garage-s3/` |

At the capture time, source PostgreSQL Pods were 2/2 Running on workers 1, 2, and 3; the restore Pod was also 2/2 Running on worker 1. A completed Garage connectivity-test Pod remained in the namespace. The restore cluster is an additional live workload and should be included in resource measurements while it remains deployed.

Garage's replication factor 1 and host-local persistence mean the backup target shares the same physical Mac failure domain as K3s and PostgreSQL. It is useful for S3-compatible backup/restore practice but is not an independent disaster-recovery copy.

## 5. Capacity interpretation

### What the evidence supports

- The four K3s guests had several GiB of available guest memory and low load averages at the capture time.
- The Mac CPU was mostly idle in the three `top` samples (about 76.6% to 85.8% idle).
- Docker containers used about 1.9 GiB at the snapshots. The kind control-plane accounts for most of that; Garage uses about 21 MiB.
- The host had 3.23 GiB of swap allocated as used, approximately 78.9% of the configured 4 GiB swap. This warrants monitoring before adding more guests.
- The Mac's memory-pressure utility reported a 77% system-wide free-memory percentage, while `top` showed a compressed-memory footprint of about 3.75 GiB and very little unused memory. These views should be tracked together and rechecked over time.
- Docker per-container CPU and memory limits were not set.
- The six-VM K3s proposal's 12-vCPU allocation equals all 12 logical host CPUs. This is virtual CPU allocation, not a dedicated-core reservation.

### What the evidence does not establish

- It does not establish sustained CPU contention, active swap thrashing, memory pressure over time, or the full Docker Desktop Linux VM memory footprint.
- It does not establish remaining Mac disk capacity at capture time.
- It does not prove that the host can safely run six VMs under PostgreSQL backup, restore, and failure-test load.
- It does not justify adding all six VM allocations and container memory as if they were separate, non-overlapping physical RAM consumers.

### Recommendation / capacity gate

Keep the current four VMware VMs and Garage configuration for now. Do not add the two planned K3s server VMs based only on the guest-level free-memory readings. First establish whether swap usage is stable or increasing over repeated intervals, capture host CPU/memory while the restore cluster and backup workload are active, and remeasure free disk. The kind cluster is the largest removable Docker workload in the current snapshot; decide whether it is still needed before changing it. No containers, VMs, limits, or storage were changed for this assessment.

## 6. Repeatable collection commands

Run these from the Mac terminal. They are read-only except for waiting 60 seconds between swap measurements.

```bash
echo "===== HOST ====="
date
sysctl -n hw.ncpu
sysctl -n hw.memsize
sysctl vm.swapusage
memory_pressure -Q
top -l 3 -s 10 | grep -E "CPU usage|PhysMem|Load Avg"

echo
echo "===== DOCKER ====="
docker info --format 'Engine={{.ServerVersion}} Containers={{.Containers}} Running={{.ContainersRunning}} TotalMemoryVisibleToDocker={{.MemTotal}}'
docker stats --no-stream
docker system df

echo
echo "===== VMWARE PROCESSES ====="
ps -axo pid,%cpu,%mem,rss,comm | grep 'vmware-vmx' | grep -v grep

echo
echo "===== K3S GUESTS ====="
for node in k3s-server k3s-worker1 k3s-worker2 k3s-worker3; do
  echo "----- $node -----"
  ssh -o ConnectTimeout=5 "$node" 'echo CPU=$(nproc); free -h; uptime; df -h /'
done

echo
echo "===== SWAP TREND ====="
sysctl vm.swapusage
sleep 60
sysctl vm.swapusage
```

## 7. Lab facts versus production guidance

**Implemented and measured in this lab:** four VMware VMs; one SQLite-backed K3s server and three workers; three-instance CNPG source cluster; one-instance restore cluster at the time of capture; Docker Desktop with Garage and three kind containers; local-path PostgreSQL volumes; single-node Garage with replication factor 1.

**Not implemented or not proven:** three-server K3s embedded-etcd HA; independent physical hosts; distributed/HA PostgreSQL storage; Docker resource isolation; off-Mac backup destination; production-grade DR; sustained performance benchmark; measured RPO/RTO.

Production sizing must be based on workload measurements, service-level objectives, failure-domain design, and capacity headroom—not by copying these lab allocations.
