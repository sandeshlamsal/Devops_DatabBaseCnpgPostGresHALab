# Standalone etcd quorum learning lab — VMware Fusion

**Status: DESIGN APPROVED; NOT YET DEPLOYED OR TESTED.** This isolated exercise does not convert the existing K3s SQLite datastore to etcd and does not change K3s or CloudNativePG.

## Purpose

Demonstrate Raft consensus and majority quorum. etcd is Kubernetes' distributed key-value datastore. Kubernetes persists API objects and cluster state there. A quorum is the majority of voting members required to commit changes consistently.

Formula: quorum = floor(N / 2) + 1.

## Selected design: three logical members on one VM

The Mac has 12 logical CPU cores and 32 GiB RAM. Current VMware VMs each have 2 vCPU and approximately 5.2 GiB RAM. To keep this lightweight, run three standalone etcd processes on the existing K3s server VM, 172.16.204.133.

| Member | Host | Client URL | Peer URL | Data directory |
|---|---|---|---|---|
| etcd-1 | k3s-server | 127.0.0.1:2379 | 127.0.0.1:2380 | /var/lib/etcd-lab/member1 |
| etcd-2 | k3s-server | 127.0.0.1:2479 | 127.0.0.1:2480 | /var/lib/etcd-lab/member2 |
| etcd-3 | k3s-server | 127.0.0.1:2579 | 127.0.0.1:2580 | /var/lib/etcd-lab/member3 |

Each process has its own member name, data directory, client port, and peer port. Bind listeners to loopback only. Select and record the exact etcd release and installation method during implementation.

### Resource approach

- Reuse the existing 2-vCPU, approximately 5.2-GiB K3s server VM.
- Run three small etcd processes with separate data directories.
- Keep client and peer listeners loopback-only.
- Monitor VM CPU, memory, disk space, and I/O.
- Do not increase VM allocations unless measurements show a need.
- This is a logical consensus demonstration, not a benchmark or production sizing recommendation.

All three members share one VM. A VM, kernel, or Mac failure stops all three. We simulate member failure by stopping individual etcd processes, not by powering off the VM.

## Quorum scenarios

| Voting members | Available members | Required quorum | Expected behavior |
|---:|---:|---:|---|
| 3 | 3 | 2 | Healthy; committed reads and writes succeed |
| 3 | 2 | 2 | Quorum remains; committed writes continue |
| 3 | 1 | 2 | Quorum lost; new writes cannot be committed |
| 3 | 0 | 2 | Cluster unavailable |
| 3 | 3 after recovery | 2 | Cluster healthy after members rejoin and catch up |

With three members, losing one is tolerated. Losing two removes the majority. When quorum is lost, linearizable reads and writes cannot complete; some serializable local reads may still return stale data.

### Why odd-sized clusters?

| Members | Majority quorum | Failures tolerated |
|---:|---:|---:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |
| 7 | 4 | 3 |

Two members provide no failure tolerance because both are needed for a majority. Four members tolerate no more failures than three while requiring a larger quorum. Three is the smallest useful odd-sized cluster for demonstrating one-member failure tolerance.

## Test plan

All tests are planned. Mark PASS only after capturing command output and timestamps.

### ETCD-Q-01 — All members healthy
1. Start all three independent members.
2. Check endpoint health and cluster membership.
3. Identify the elected leader.
4. Write a uniquely named test key.
5. Read it back and confirm the committed value.

Expected: three healthy members, one leader, successful committed write/read.

### ETCD-Q-02 — One member stopped
1. Start with all members healthy; stop etcd-3 only.
2. Confirm the other two remain healthy and retain a leader.
3. Commit a new test key through the surviving cluster.
4. Restart etcd-3 using its original configuration and data directory.
5. Verify it rejoins and catches up.

Expected: two of three satisfy quorum; committed writes continue.

### ETCD-Q-03 — Two members stopped
1. Start with all members healthy; stop two processes.
2. Leave one original member running.
3. Attempt a new write with a bounded client timeout.
4. Record the failure/timeout and verify the write was not committed.
5. Do not initialize a new cluster or delete member data.

Expected: one of three cannot satisfy the majority of two; new writes cannot be committed.

### ETCD-Q-04 — Restore quorum
1. Restart one stopped original member with its original name, cluster configuration, and data directory.
2. Wait for the two-member majority to re-form.
3. Check endpoint health and leader status.
4. Commit a new test key.
5. Restart the final member and verify all three are healthy and synchronized.

Expected: the original cluster regains quorum with two members; the third rejoins and catches up. Preserve all original data directories.

### ETCD-Q-05 — Four-member comparison (theory)
A four-member cluster needs three members for quorum and tolerates only one failure. It provides no additional failure tolerance over three members.

## Safety boundaries

- Do not modify the K3s datastore at /var/lib/rancher/k3s/server/db/state.db.
- Do not point K3s at this standalone etcd lab.
- Never share a data directory between members.
- Do not expose unauthenticated etcd ports to the network.
- Do not use destructive membership changes or force-new-cluster as a recovery shortcut.
- Do not delete data directories during quorum-loss tests.
- Use disposable test keys and values.
- Keep CNPG, PostgreSQL Pods, and PVCs untouched.
- This exercise is not a PostgreSQL backup.

## Relationship to the current K3s/CNPG lab

| Layer | Current state | Purpose |
|---|---|---|
| K3s datastore | Single K3s server using SQLite state.db | Kubernetes API state; no control-plane HA |
| Standalone etcd exercise | Three processes on one VM, isolated from K3s | Demonstrates Raft quorum only |
| CNPG | Three PostgreSQL instances with asynchronous streaming replication | Database availability |
| Database backup/DR | Not configured or restore-tested | Independent database recovery; still required |

The future K3s HA design, if implemented, should use three K3s server nodes with embedded etcd and a stable API endpoint. Three VMs on one Mac still do not protect against Mac/host failure.

## Completion tracker

- [ ] Record etcd version and installation method.
- [ ] Create three isolated member configurations and data directories.
- [ ] Verify all three members and leader election.
- [ ] Complete ETCD-Q-01.
- [ ] Complete ETCD-Q-02.
- [ ] Complete ETCD-Q-03.
- [ ] Complete ETCD-Q-04.
- [ ] Record resource use and observations.

**Current status:** design selected; no etcd process has been installed or started.
