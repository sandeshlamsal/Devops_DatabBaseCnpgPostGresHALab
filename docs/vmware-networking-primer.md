# VMware Fusion Networking Primer for the K3s HA Lab

> **Status (23 December 2026): investigation and design only.** This document records observed VMware Fusion networking facts and explains the proposed network design for a future three-server K3s cluster with embedded etcd. No VMnet configuration has been edited, no DHCP pool has been changed, no static VIP has been reserved, and HAProxy/Keepalived have not been installed. The K3s cluster is still one SQLite-backed server plus three agents.

This guide is written as a beginner's introduction to the VMware networking concepts used by this lab. It separates what has actually been observed from what is only planned.

## 1. The big picture

A VMware virtual machine (VM) needs a virtual network connection just as a physical computer needs an Ethernet or Wi-Fi connection. VMware Fusion provides virtual networks called **VMnets**. A VMnet can provide a private network between VMs, DHCP address assignment, NAT access to the outside network, and optionally a host-side virtual network adapter.

Our K3s VMs currently use VMware's VMnet8 network:

```text
                         Physical Mac
                  macOS / VMware Fusion 26.5.0
                              |
                  Host-side VMnet8 network
                  172.16.204.1/24 (bridge101)
                              |
                  VMware VMnet8 private subnet
                       172.16.204.0/24
                              |
              +---------------+----------------+
              |               |                |
          master           worker1           worker2          worker3
       172.16.204.133   172.16.204.134   172.16.204.135   172.16.204.136
        K3s server         K3s agent        K3s agent        K3s agent
              |
       Current API endpoint:
       https://172.16.204.133:6443
```

VMnet8 is configured for **NAT**. NAT means guests can use the private VMnet8 subnet and VMware's NAT service to reach external networks. It does not mean the VMs have public IP addresses. The private addresses remain on the lab subnet.

All four VMs and the Garage backup service are on one physical Mac. A three-server etcd cluster on these VMs can teach quorum and member-failure behavior, but it will not protect against failure of that Mac.

## 2. VMware networking vocabulary

| Term | Plain-language meaning | How it relates to this lab |
|---|---|---|
| **VMnet** | A VMware-defined virtual network, similar to a virtual switch/network segment. | VMnet8 is the K3s lab network. |
| **VMnet8** | Commonly used by Fusion as a NAT network; its actual settings are configurable. | Our VMnet8 subnet is `172.16.204.0/24`. |
| **NAT** | Network Address Translation. Guests use private addresses and a gateway translates traffic for external access. | VMware NAT gateway is `172.16.204.2`. |
| **DHCP** | Automatically leases IP addresses to VMs. | VMnet8 DHCP pool is currently `.128–.254`. |
| **Host virtual adapter** | A virtual network interface that lets macOS communicate with the VMnet subnet. | The host address observed on `bridge101` is `172.16.204.1`. |
| **Bridge** | A layer-2 forwarding construct that connects network interfaces. | macOS shows `bridge101` with multiple `vmenet` members. |
| **vmenet interface** | A VMware-created virtual network interface on macOS. | `vmenet1` is shown as a member of `bridge101`. |
| **Subnet / CIDR** | A range of IP addresses that share a network prefix. | `172.16.204.0/24` has netmask `255.255.255.0`. |
| **Default gateway** | The next-hop router a guest uses to reach destinations outside its local subnet. | VMware NAT gateway: `172.16.204.2`. |
| **MAC address** | A layer-2 hardware/interface address. | VMware bridge output includes MAC addresses in its address cache. |
| **VIP** | Virtual IP address that can move between hosts during failover. | `172.16.204.137` is a candidate API VIP only; not reserved or configured. |
| **HAProxy** | TCP proxy/load balancer that forwards connections to healthy API servers. | Proposed listener is VIP port `6444`, forwarding to K3s API port `6443`. |
| **Keepalived / VRRP** | Mechanism for electing an owner of a shared VIP and moving it after failure. | Proposed for the API VIP; VMware packet behavior still needs testing. |

### VMnet1 versus VMnet8

The Mac currently has two VMware private subnets visible:

| Network | Subnet | Host-side address | Configuration purpose |
|---|---|---|---|
| VMnet1 | `172.16.249.0/24` | `172.16.249.1` on `bridge100` | DHCP/private network; no NAT setting was shown in the inspected networking file |
| VMnet8 | `172.16.204.0/24` | `172.16.204.1` on `bridge101` | DHCP + NAT; used by the K3s lab |

Do not assume VMnet1 and VMnet8 are interchangeable. Our K3s node addresses, DHCP leases, and NAT gateway all point to VMnet8.

## 3. Current VMnet8 settings — observed facts

### 3.1 VMware networking file

File inspected:

`/Library/Preferences/VMware Fusion/networking`

Relevant observed lines:

```ini
answer VNET_8_DHCP yes
answer VNET_8_HOSTONLY_NETMASK 255.255.255.0
answer VNET_8_HOSTONLY_SUBNET 172.16.204.0
answer VNET_8_NAT yes
answer VNET_8_VIRTUAL_ADAPTER yes
```

The settings are prefixed with `answer`. A grep looking for lines beginning with `VNET_` therefore returned no matches; that was a pattern mismatch, not an empty configuration file.

### 3.2 VMnet8 NAT configuration

File inspected:

`/Library/Preferences/VMware Fusion/vmnet8/nat.conf`

Relevant observed values:

| NAT setting | Observed value |
|---|---|
| `useMacosVmnetVirtApi` | `1` |
| `ip` (NAT gateway) | `172.16.204.2` |
| `netmask` | `255.255.255.0` |
| `device` | `vmnet8` |
| `hostIp` | `172.16.204.1` |
| `resetConnectionOnLinkDown` | `1` |
| IPv6 NAT | Disabled (`natIp6Enable = 0`) |

**Important:** VMware is configured to use the macOS network virtualization API for NAT. We must not assume that every behavior of a traditional bridged Ethernet network is available. In particular, multicast and VRRP forwarding must be tested rather than inferred from an interface's `MULTICAST` flag.

The inspected `[incomingtcp]` and `[incomingudp]` sections contained only commented examples. No explicit incoming port-forward rules were present in the displayed configuration. Do not add port forwards for the internal K3s API as a substitute for a private, stable API endpoint.

### 3.3 DHCP configuration and address pool

The inspected VMnet8 DHCP configuration showed:

| Setting | Observed value |
|---|---|
| Subnet | `172.16.204.0/24` |
| DHCP range | `172.16.204.128–172.16.204.254` |
| Router / DNS option | `172.16.204.2` |
| VMware host address | `172.16.204.1` |

The DHCP configuration includes a generated-file warning. **Do not edit generated DHCP configuration files directly.** Any future pool change must be planned, backed up, made through the supported VMware configuration method, and validated after service restart.

The lease database contained current leases for `.133`, `.134`, `.135`, and `.136`. Older leases for `.128–.132` had ended. No lease for `.137` was found in the inspected output. A missing DHCP lease does **not** prove that an address is unused: a device could have a manually configured static address.

## 4. Current macOS interface findings

### 4.1 Host-side addresses

The following were observed from macOS `ifconfig` output:

| Interface | Observed IPv4 | What we know |
|---|---|---|
| `bridge100` | `172.16.249.1/24` | Host-side interface for the other VMware subnet |
| `bridge101` | `172.16.204.1/24` | Host-side interface for the K3s VMnet8 subnet |
| `vmenet2` | `100.70.107.122` | Separate virtual interface; not part of the documented K3s subnet |
| `vmenet1` | No IPv4 displayed | Active; shown as a member of `bridge101` |
| `vmenet3–vmenet6` | No IPv4 displayed | Shown as members of `bridge101`; exact per-interface purpose not yet established |

The `bridge101` output showed these members: `vmenet1`, `vmenet2`, `vmenet5`, `vmenet3`, `vmenet6`, and `vmenet4`. It also showed an address cache entry mapping VMware NAT MAC `00:50:56:ED:7F:7F` to `vmenet1`. The `vmenet1` interface itself displayed MAC `f6:6f:95:c7:d5:e3`.

These observations establish that `bridge101` is active, has the host IP `172.16.204.1`, and includes `vmenet1`. They do not fully explain the role of every bridge member or prove how guest multicast packets are forwarded.

### 4.2 VMware service status

Command used:

```bash
sudo "/Applications/VMware Fusion.app/Contents/Library/vmnet-cli" --status
```

Observed output:

```text
DHCP service on vmnet1 is running
Hostonly virtual adapter on vmnet1 is disabled
DHCP service on vmnet8 is running
NAT service on vmnet8 is running
Hostonly virtual adapter on vmnet8 is disabled
Some/All of the configured services are not running
```

There is a status discrepancy worth documenting: the networking file says `VNET_8_VIRTUAL_ADAPTER yes`, and `bridge101` is active with `172.16.204.1`, while `vmnet-cli --status` reports the “Hostonly virtual adapter” as disabled. We have not resolved the exact meaning of this status label in this Fusion build. Do not change network services merely to make these messages agree.

### 4.3 Commands used to inspect the host

These commands are read-only:

```bash
# VMware service state
sudo "/Applications/VMware Fusion.app/Contents/Library/vmnet-cli" --status

# Host interfaces and IPv4 addresses
ifconfig | grep -E '^(vmenet[0-9]+|bridge[0-9]+):|inet '

# VMnet8 bridge membership and address cache
ifconfig bridge101

# VMnet8 virtual interface
ifconfig vmenet1

# VMware network definitions
sudo cat "/Library/Preferences/VMware Fusion/networking"

# VMnet8 NAT configuration
sudo cat "/Library/Preferences/VMware Fusion/vmnet8/nat.conf"

# VMnet8 DHCP/NAT service processes
ps aux | grep '[v]mnet-dhcpd.*vmnet8'
ps aux | grep '[v]mnet-natd.*vmnet8'
```

The commands above inspect the Mac. Linux guest commands such as `ip addr`, `ip route`, and `ip neigh` must be run inside a VM over SSH.

## 5. Current K3s node addressing

The current address plan is sequential:

| Address | Current / proposed use | Status |
|---|---|---|
| `172.16.204.133` | `master` — current K3s server; proposed etcd voter 1 | In use |
| `172.16.204.134` | `k3s-worker1` — current agent; proposed server / etcd voter 2 | In use |
| `172.16.204.135` | `k3s-worker2` — current agent; proposed server / etcd voter 3 | In use |
| `172.16.204.136` | `k3s-worker3` — remains a worker agent in the proposed design | In use |
| `172.16.204.137` | Candidate K3s API VIP | **Not reserved; not configured** |
| `172.16.204.138` | Possible future infrastructure address | Unassigned / not validated |
| `172.16.204.139` | Possible future infrastructure address | Unassigned / not validated |

All current VM IPs are inside the DHCP pool `.128–.254`. The current leases show the four VM addresses, but this alone does not establish whether the guest addresses are configured as DHCP reservations or manually assigned.

### VIP safety gate

The candidate `.137` is also inside the active DHCP range. Before assigning it to Keepalived, we must:

1. Check the full current lease table and any static addresses in use.
2. Prove there is no responding host or duplicate address on the subnet using more than one check.
3. Choose and document a supported way to exclude/reserve the VIP so DHCP cannot lease it to another device.
4. Back up the relevant VMware configuration before any change.
5. Verify the DHCP pool and leases after any approved change.

Previous checks found no `.137` lease, ping replies, or ARP/neighbour entry at the times checked. These are encouraging observations, **not proof** that the address is safe. No DHCP range change or VIP reservation has been made.

## 6. Why networking matters for three-server K3s / embedded-etcd HA

### 6.1 What etcd quorum does

The Kubernetes API stores cluster state in its datastore. In a K3s embedded-etcd HA design, the three K3s server nodes also run etcd members.

For three voting members:

- All three healthy: quorum is 2 of 3.
- One member unavailable: the remaining two can still form quorum.
- Two members unavailable: only one remains, so quorum is lost and new etcd writes cannot be committed.

Each server must have stable, reachable node addressing and reliable direct connectivity to the other etcd members. The etcd peer and client paths are separate from the client-facing API load balancer.

### 6.2 Why a stable Kubernetes API endpoint is a separate requirement

Today, the K3s API is reached at:

`https://172.16.204.133:6443`

The existing agents are configured to register against the current server address. If the only server at `.133` becomes unavailable, the other servers in a future HA design may still have etcd quorum, but clients and agents that only know `.133` do not automatically know which other API server to contact.

A stable API endpoint gives agents, joining servers, and administrator kubeconfigs one address that remains valid when the active endpoint owner or an individual API server changes.

**Important distinction:** the API VIP/load balancer does not create etcd quorum and does not replace the direct server-to-server etcd network. It is the stable front door to the Kubernetes API. etcd HA and API endpoint HA are two related but different parts of the design.

### 6.3 Proposed target topology — not implemented

The current plan reuses the four existing VMs rather than immediately adding two more guests:

```text
                    Mac / VMware VMnet8
                       172.16.204.0/24
                              |
                Candidate API VIP: .137:6444
                     (not configured)
                              |
                 +------------+------------+
                 |            |            |
              HAProxy      HAProxy      HAProxy
              Keepalived   Keepalived   Keepalived
                 |            |            |
              master       worker1       worker2
               .133          .134          .135
             K3s server    K3s server    K3s server
             etcd voter 1  etcd voter 2  etcd voter 3
                             |            /
                  ---- embedded etcd ----/
                       3 members, quorum 2

                 worker3 .136 remains K3s agent
```

Planned roles:

- `master` (.133): K3s server and etcd voter 1.
- `k3s-worker1` (.134): convert to K3s server and etcd voter 2.
- `k3s-worker2` (.135): convert to K3s server and etcd voter 3.
- `k3s-worker3` (.136): remain a K3s agent.
- Preserve `lab-role=postgres-worker` on worker1, worker2, and worker3 so all three remain eligible for the three CNPG PostgreSQL instances. Server nodes are not automatically dedicated/unschedulable; scheduling policy must be deliberate.

No K3s server conversion, embedded-etcd migration, HAProxy installation, Keepalived installation, VIP assignment, or kubeconfig migration has occurred.

## 7. Proposed API traffic flow and ports

The current design proposal uses HAProxy on all three server nodes, with a shared VIP managed by Keepalived:

```text
Mac kubectl / K3s agents / joining K3s servers
                    |
        https://172.16.204.137:6444
              (candidate VIP)
                    |
             Keepalived VIP owner
                    |
               HAProxy :6444
                    |
          +---------+---------+
          |         |         |
       .133:6443  .134:6443  .135:6443
       K3s API    K3s API    K3s API
```

Why use port `6444` on the proxy? Each K3s API server already listens on `6443`. A proxy listening on `6444` avoids trying to bind HAProxy and the local K3s API to the same port on a server. This is a design choice for this lab, not a K3s requirement.

The VIP and DNS name (if one is adopted) must be included in the K3s API certificate's TLS Subject Alternative Names (SANs) before clients connect using that name/address. The currently observed server command includes the existing server address `172.16.204.133`; the proposed VIP is not yet in the certificate configuration.

### Network paths to account for

Confirm the actual K3s CNI and firewall state before creating rules. The following are the planned/typical paths relevant to this design:

| Port / protocol | Purpose | Path |
|---|---|---|
| TCP `6443` | K3s Kubernetes API on each server | API proxy to each server; direct admin access only where required |
| TCP `6444` | Proposed HAProxy frontend | Agents, joining servers, and admin clients to VIP |
| TCP `2379` | etcd client traffic | K3s server / etcd member paths as required |
| TCP `2380` | etcd peer replication | Directly between the three server nodes |
| UDP `8472` | Flannel VXLAN, if that backend is in use | Between Kubernetes nodes |
| TCP `10250` | Kubelet API | Kubernetes control plane to nodes as required |
| IP protocol `112` | VRRP (not TCP or UDP) | Between Keepalived peers if VRRP is used |
| TCP `22` | SSH administration | Mac/admin host to VM nodes |

Do not open etcd ports to untrusted networks. Restrict traffic to the VMnet8 lab subnet and the specific peer/node paths needed. Confirm whether the cluster actually uses Flannel VXLAN before relying on UDP `8472`.

## 8. Keepalived, VRRP, multicast, and VMware NAT — an unresolved design question

Keepalived can use VRRP to decide which server owns a VIP. The other servers monitor the VRRP advertisements and take over if the current owner becomes unavailable.

VRRP commonly uses IP protocol number `112`. It is not a TCP or UDP port. Depending on the network, VRRP advertisements can use multicast or a configured unicast peer arrangement.

What we have learned so far:

- macOS reports `bridge101` as `MULTICAST` capable.
- VMware VMnet8 NAT is configured with `useMacosVmnetVirtApi = 1`.
- The bridge has multiple virtual interface members.
- These facts do **not** prove that guest-to-guest VRRP multicast packets are forwarded.
- They also do not prove that unicast VRRP protocol 112 will be permitted end-to-end.

Therefore, do not install/configure Keepalived on the production path until we test the actual packet behavior between the three proposed server VMs. If multicast is not carried, we will evaluate unicast VRRP and verify protocol 112, firewall behavior, failover, and duplicate-VIP prevention. If the VMnet implementation does not support the required behavior, we must choose a different supported endpoint mechanism rather than pretending that Keepalived works.

## 9. Planned endpoint validation tests

These are test cases to execute only after the VIP address is protected from DHCP and the design is implemented. No test below has passed yet.

| Test ID | Test | What must be demonstrated |
|---|---|---|
| API-ENDPOINT-01 | All API backends healthy | VIP:6444 reaches the API; HAProxy sees all three backends healthy; TLS validates |
| API-ENDPOINT-02 | Stop HAProxy on the VIP owner | VIP moves to another eligible server; API becomes reachable through the same endpoint |
| API-ENDPOINT-03 | Make the VIP owner unavailable | Another Keepalived peer acquires the VIP without a duplicate owner |
| API-ENDPOINT-04 | Make one API backend unavailable | HAProxy marks that backend unhealthy while other backends remain usable |
| API-ENDPOINT-05 | Restore failed proxy/server | Restored node rejoins; only one node owns the VIP; all healthy backends return |
| API-ENDPOINT-06 | Move clients to the endpoint | Agents, joining servers, and Mac kubeconfig use the stable endpoint rather than a single server IP |

For every test, record preconditions, safety checks, exact commands, expected output, actual terminal output, interpretation, cleanup/rollback, and pass/fail status. Never record expected output as if it were observed.

## 10. Current state versus planned state

| Area | Current verified state | Planned state |
|---|---|---|
| VMware network | VMnet8 NAT, DHCP, `172.16.204.0/24` | Keep VMnet8 unless testing shows a network limitation |
| Current K3s topology | One SQLite-backed server + three agents | Three K3s servers with embedded etcd + one remaining agent |
| Server addresses | .133, .134, .135 are current VM addresses | Reuse as three server/etcd member addresses |
| API endpoint | `.133:6443` | Candidate VIP `.137:6444` through HAProxy |
| VIP | None configured | Keepalived/VRRP or another validated mechanism |
| DNS | No stable API DNS name confirmed | Optional lab DNS name, consistently resolvable by Mac and guests |
| DHCP | Pool .128–.254 | Protect the chosen VIP from DHCP before assignment |
| VRRP | Not tested | Validate multicast/unicast packet delivery and failover |
| TLS SAN | Existing server address configured | Add VIP/DNS SAN before clients use new endpoint |
| Embedded etcd | Not enabled; current datastore is SQLite | Three voters, quorum 2/3 |

## 11. Safe next steps

Proceed in this order; do not skip the address and network validation gates:

1. Finish read-only discovery of the guest NIC names, MAC addresses, routes, and neighbor tables on `.133`, `.134`, and `.135`.
2. Map the VMware bridge members and VMnet8 behavior sufficiently to understand the guest network path.
3. Recheck the candidate VIP `.137` for conflicts and determine a supported DHCP exclusion/reservation approach. Do not assign it while it remains in the dynamic pool.
4. Test guest-to-guest multicast and unicast IP protocol 112 without enabling Keepalived VIP ownership.
5. Review host memory pressure and resource headroom before converting worker1 and worker2 into K3s servers.
6. Back up the K3s SQLite datastore and server token, then plan the documented single-server SQLite-to-embedded-etcd conversion with a rollback gate.
7. Join the other two servers, verify three etcd members and quorum, and check CNPG/worker scheduling.
8. Implement and test the stable API endpoint, including TLS SANs and client migration.

Do not restart VMware networking, edit generated DHCP files, change VM network adapters, change K3s configuration, or run failure injection as part of this discovery stage.

## 12. References

- [VMware Fusion documentation](https://docs.vmware.com/en/VMware-Fusion/index.html)
- [K3s — High Availability with Embedded etcd](https://docs.k3s.io/datastore/ha-embedded)
- [K3s — Network requirements](https://docs.k3s.io/installation/requirements)
- [K3s — Server configuration reference](https://docs.k3s.io/reference/server-config/)
- [Keepalived documentation](https://www.keepalived.org/manpage.html)
- [RFC 5798 — Virtual Router Redundancy Protocol (VRRP)](https://www.rfc-editor.org/rfc/rfc5798)

---

**Documentation rule:** this file is a living lab record. When a setting changes, capture the command and actual output, update the observed-facts sections, and keep proposed architecture clearly labeled until it has been implemented and tested.


## 13. Connectivity and preliminary firewall validation — 23 December 2026

This section records the read-only checks performed while evaluating VMnet8 for the proposed three-server embedded-etcd design. The tests were run against the three proposed server nodes:

| Node | Current hostname | VMnet8 address | Proposed role |
|---|---|---:|---|
| Server 1 | `master` | `172.16.204.133` | K3s server / etcd voter 1 |
| Server 2 | `k3s-worker1` | `172.16.204.134` | Proposed K3s server / etcd voter 2 |
| Server 3 | `k3s-worker2` | `172.16.204.135` | Proposed K3s server / etcd voter 3 |

These checks do not change VM networking, firewall rules, or K3s configuration.

### 13.1 Direct route selection — observed PASS

Command run from the Mac:

```bash
for node in 172.16.204.133 172.16.204.134 172.16.204.135; do
  echo
  echo "===== ROUTES FROM $node ====="
  ssh "sandesh@$node" \
    'ip route get 172.16.204.133;
     ip route get 172.16.204.134;
     ip route get 172.16.204.135'
done
```

Actual observed route results (condensed without changing the route values):

| Source | Destination | Observed route |
|---|---|---|
| .133 | .134 | `172.16.204.134 dev ens33 src 172.16.204.133` |
| .133 | .135 | `172.16.204.135 dev ens33 src 172.16.204.133` |
| .134 | .133 | `172.16.204.133 dev ens33 src 172.16.204.134` |
| .134 | .135 | `172.16.204.135 dev ens33 src 172.16.204.134` |
| .135 | .133 | `172.16.204.133 dev ens33 src 172.16.204.135` |
| .135 | .134 | `172.16.204.134 dev ens33 src 172.16.204.135` |

Each node also reported its own address as a local route via `lo`. All inter-node routes select `ens33` and the node's own VMnet8 address as source. No gateway hop appears in these route lookups.

**Interpretation:** Linux route selection is consistent with direct same-subnet communication over VMnet8. A route lookup alone does not prove that packets reach the peer; the ICMP test below provides that additional evidence.

### 13.2 Bidirectional ICMP reachability — observed PASS

Command run from the Mac; each source VM pinged all three addresses, including itself:

```bash
for node in 172.16.204.133 172.16.204.134 172.16.204.135; do
  echo
  echo "===== PING TEST FROM $node ====="
  ssh "sandesh@$node" '
    for target in 172.16.204.133 172.16.204.134 172.16.204.135; do
      echo "--- $target ---"
      ping -c 3 -W 2 "$target"
    done
  '
done
```

Actual observed results:

| Source | Destination | Packets transmitted | Packets received | Loss | Observed average RTT |
|---|---|---:|---:|---:|---:|
| .133 | .133 | 3 | 3 | 0% | 0.479 ms |
| .133 | .134 | 3 | 3 | 0% | 1.075 ms |
| .133 | .135 | 3 | 3 | 0% | 0.703 ms |
| .134 | .133 | 3 | 3 | 0% | 0.571 ms |
| .134 | .134 | 3 | 3 | 0% | 0.422 ms |
| .134 | .135 | 3 | 3 | 0% | 0.742 ms |
| .135 | .133 | 3 | 3 | 0% | 0.648 ms |
| .135 | .134 | 3 | 3 | 0% | 0.824 ms |
| .135 | .135 | 3 | 3 | 0% | 0.075 ms |

**Actual result:** all nine ping checks received 3/3 replies; all reported 0% packet loss. The observed average RTTs ranged from 0.075 ms to 1.075 ms.

**Interpretation:** basic IPv4/ICMP connectivity between the three proposed server nodes is working at the time of the test. This is useful baseline evidence for the etcd network design, but ICMP success does not prove TCP ports 2379/2380 or VRRP protocol 112 are permitted.

### 13.3 etcd port listener check — observed PASS for no existing listener

Command run from the Mac:

```bash
for node in 172.16.204.133 172.16.204.134 172.16.204.135; do
  echo
  echo "===== ETCD PORT CHECK: $node ====="
  ssh "sandesh@$node" \
    'sudo ss -lntp | grep -E ":(2379|2380)\\b" || echo "No listeners on 2379/2380"'
done
```

Actual observed output on each node:

```text
===== ETCD PORT CHECK: 172.16.204.133 =====
No listeners on 2379/2380

===== ETCD PORT CHECK: 172.16.204.134 =====
No listeners on 2379/2380

===== ETCD PORT CHECK: 172.16.204.135 =====
No listeners on 2379/2380
```

**Interpretation:** no process was listening on TCP 2379 or 2380 on the three nodes at test time. This is consistent with the current SQLite-backed K3s setup and indicates no existing listener conflict. It does not test whether a future etcd process could bind successfully under all conditions, nor whether network firewalls permit peer traffic.

### 13.4 Preliminary nftables inspection — incomplete evidence; no firewall PASS assigned

A read-only firewall inspection was requested using:

```bash
for node in 172.16.204.133 172.16.204.134 172.16.204.135; do
  echo
  echo "===== FIREWALL: $node ====="
  ssh "sandesh@$node" '
    echo "--- UFW ---"
    sudo ufw status verbose
    echo "--- nftables ---"
    sudo nft list ruleset
  '
done
```

The output subsequently shared included K3s-managed nftables chains, including `KUBE-ROUTER-INPUT`, `KUBE-ROUTER-FORWARD`, `KUBE-NWPLCY-COMMON`, `KUBE-PROXY-FIREWALL`, and Kubernetes service/NAT chains. The shown IPv4 base-chain excerpts included `policy accept`; the K3s network-policy common chain included handling for invalid and established/related traffic and ICMP echo requests. The pasted excerpt also included IPv6 K3s-managed chains.

**Evidence limitation:** the shared output did not include a clearly attributable UFW status for each of the three nodes, nor a complete, separately labeled nftables ruleset for every node. Therefore this inspection is recorded as **incomplete**, not as proof that all relevant traffic is allowed. Kubernetes-generated chains are not a substitute for checking the complete host firewall policy. Do not edit K3s-managed nftables chains directly.

A compact follow-up inspection can capture the UFW status and base-chain policies separately on each node:

```bash
for node in 172.16.204.133 172.16.204.134 172.16.204.135; do
  echo
  echo "===== FIREWALL SUMMARY: $node ====="
  ssh "sandesh@$node" '
    echo "--- UFW ---"
    sudo ufw status verbose
    echo "--- nftables base chains ---"
    sudo nft list ruleset | grep -E "table (inet|ip) |chain (INPUT|input|FORWARD|forward|OUTPUT|output)|hook (input|forward|output)|policy (accept|drop)"
  '
done
```

This follow-up command has been provided but its output has not yet been recorded. Do not mark the host-firewall review complete until the per-node results are captured and interpreted.

### 13.5 What these tests establish — and what remains untested

| Requirement | Current evidence | Status |
|---|---|---|
| Direct same-subnet route selection | All six inter-node lookups use `ens33` | PASS |
| Basic IPv4 peer reachability | All nine ICMP checks 3/3, 0% loss | PASS |
| No pre-existing etcd port listener | No TCP 2379/2380 listeners on all three nodes | PASS |
| Complete UFW/nftables review | Shared output is incomplete and not attributable to all nodes | INCOMPLETE |
| TCP 2379 client connectivity | Not tested; no etcd listener currently exists | NOT TESTED |
| TCP 2380 peer connectivity | Not tested; no etcd listener currently exists | NOT TESTED |
| VRRP IP protocol 112, multicast/unicast | Not tested | NOT TESTED |
| Candidate VIP .137 ownership/conflict and DHCP exclusion | Not proven; .137 remains inside DHCP pool | NOT READY |

The next network-validation step is to finish the compact per-node firewall summary, then plan non-disruptive TCP and VRRP packet-path tests. Because there is no etcd listener yet, a failed TCP connection to 2379/2380 at this stage would not by itself indicate a firewall block. Use a controlled temporary listener or an approved packet-level test when ready; do not start an etcd migration just to test the network.

**Overall status:** route selection and ICMP reachability are confirmed for the three proposed server nodes. The host firewall review is still incomplete, and etcd TCP/VRRP traffic is not yet validated. No firewall, VMnet, DHCP, K3s, or VIP configuration has been changed.


### 13.4.1 Per-node UFW and nftables base-chain summary — observed 23 December 2026

The compact summary command was run from the Mac against all three proposed server nodes. The actual UFW result was the same on each:

```text
===== FIREWALL SUMMARY: 172.16.204.133 =====
--- UFW ---
Status: inactive

===== FIREWALL SUMMARY: 172.16.204.134 =====
--- UFW ---
Status: inactive

===== FIREWALL SUMMARY: 172.16.204.135 =====
--- UFW ---
Status: inactive
```

The filtered nftables output showed the following base-chain policies on each node:

| Node | UFW | IPv4 filter base-chain policy | IPv4 NAT base-chain policy |
|---|---|---|---|
| `master` .133 | Inactive | INPUT, FORWARD, OUTPUT: `accept` | PREROUTING, OUTPUT, POSTROUTING: `accept` |
| `k3s-worker1` .134 | Inactive | INPUT, FORWARD, OUTPUT: `accept` | PREROUTING, OUTPUT, POSTROUTING: `accept` |
| `k3s-worker2` .135 | Inactive | INPUT, FORWARD, OUTPUT: `accept` | PREROUTING, OUTPUT, POSTROUTING: `accept` |

The output also showed iptables-nft-managed tables and Kubernetes-related chains. One excerpt from the earlier full ruleset showed OUTPUT traffic jumping to `KUBE-FIREWALL`, and new connections jumping to `KUBE-PROXY-FIREWALL` and `KUBE-SERVICES`. The displayed `KUBE-PROXY-FIREWALL` and `KUBE-FIREWALL` chains were empty in that excerpt.

The command emitted warnings including:

- `table ... is managed by iptables-nft, do not touch!`
- `XT target MASQUERADE not found`
- `XT target DNAT not found`

These warnings are recorded as observed command output. They are not, by themselves, proof that the node firewall is blocking the required traffic or that Kubernetes networking is broken. They do mean the ruleset should not be modified manually as part of this exercise. K3s/iptables-nft owns or manages portions of the ruleset; use supported configuration mechanisms and investigate compatibility warnings separately if they affect observed networking.

**Interpretation:** UFW is inactive on all three nodes, and the displayed nftables base-chain policies are `accept`. This is positive evidence that there is no default-drop policy at those displayed base chains. It is not a blanket guarantee that every packet is accepted: traffic can still be affected by rules and jumps in the complete chains, Kubernetes network policy, routing, VMware forwarding, or service listeners.

**Updated firewall-review status:** the per-node UFW and base-chain summary is now captured. The host-firewall review is **PARTIALLY VALIDATED**: UFW is inactive and the displayed base policies accept traffic, but the complete effective rule paths for etcd TCP 2379/2380 and VRRP IP protocol 112 have not been exercised. Do not add firewall rules based only on these summaries, and do not flush or edit Kubernetes-managed nftables/iptables-nft chains.


## 14. Packet capture with tcpdump — tool availability and VRRP investigation

### 14.1 What tcpdump does

`tcpdump` is a command-line packet capture and inspection tool. It listens on a selected network interface and displays packets that match a capture filter. It is useful when a route or firewall summary is not enough to explain what is actually crossing a network.

For this lab, tcpdump helps investigate:

- Whether packets from one VM arrive at another VM's network interface.
- Whether a TCP connection attempt reaches the destination and whether a reply returns.
- Whether VRRP advertisements (IPv4 IP protocol number 112) are visible between proposed Keepalived peers.
- Whether multicast or unicast traffic is visible on the VMnet8 guest interfaces.
- Capturing packets to a file for later inspection, without needing to change K3s or VMware configuration.

A packet capture is observational. It does not create a listener, open a firewall, enable multicast forwarding, or prove that an application is healthy.

### 14.2 Installation / availability — observed 23 December 2026

No installation was required for the checks below. The read-only availability command was run from the Mac:

```bash
echo "===== MAC ====="
command -v tcpdump || echo "tcpdump not installed"

for node in 172.16.204.133 172.16.204.134 172.16.204.135; do
  echo
  echo "===== $node ====="
  ssh "sandesh@$node" '
    command -v tcpdump || echo "tcpdump not installed"
    ip maddr show dev ens33
  '
done
```

Actual observed executable paths:

| System | tcpdump path | Result |
|---|---|---|
| Mac | `/usr/sbin/tcpdump` | Installed |
| master .133 | `/usr/bin/tcpdump` | Installed |
| worker1 .134 | `/usr/bin/tcpdump` | Installed |
| worker2 .135 | `/usr/bin/tcpdump` | Installed |

The same command showed multicast memberships on each guest's `ens33` interface:

| Node | Observed IPv4 multicast membership |
|---|---|
| master .133 | `224.0.0.1` |
| worker1 .134 | `224.0.0.1` |
| worker2 .135 | `224.0.0.1` |

The output also listed IPv6 multicast memberships and link-layer multicast addresses. The presence of `224.0.0.1` membership shows that the interface has an IPv4 multicast membership; it does **not** prove that VMware VMnet8 forwards VRRP advertisements between guests.

### 14.3 Basic capture syntax

Run packet captures on the VM whose interface you want to observe. Linux guest captures require elevated privileges, hence `sudo`.

```bash
# List capture interfaces
sudo tcpdump -D

# Capture on the VMnet8 guest interface; do not resolve names
sudo tcpdump -ni ens33

# Capture only IPv4 VRRP packets (IP protocol number 112)
sudo tcpdump -ni ens33 'ip proto 112'

# Capture traffic to/from one peer
sudo tcpdump -ni ens33 'host 172.16.204.134'

# Capture TCP etcd peer-port traffic
sudo tcpdump -ni ens33 'tcp port 2380'

# Stop an interactive capture with Ctrl-C
```

Option meanings:

- `-i ens33`: capture on the specified interface.
- `-n`: keep addresses and ports numeric; avoid name lookups.
- `-v` / `-vv`: show more packet details.
- `-c 20`: stop after 20 matching packets.
- `-w capture.pcap`: save packets for later analysis instead of printing decoded output.
- `-r capture.pcap`: read a previously saved capture.
- `timeout 20`: bound the capture duration to 20 seconds (Linux guest command).

### 14.4 VRRP baseline capture — completed 23 December 2026

Command issued from the Mac to capture on master:

```bash
ssh -tt sandesh@172.16.204.133 \\
  'sudo timeout 20 tcpdump -ni ens33 "ip proto 112"'
```

Actual startup and completion output supplied:

```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens33, link-type EN10MB (Ethernet), snapshot length 262144 bytes

0 packets captured
0 packets received by filter
0 packets dropped by kernel
Connection to 172.16.204.133 closed.
```

Result: the capture attached to `ens33` and completed its 20-second timeout. No IPv4 IP-protocol-112 packets were observed during this interval, and tcpdump reported no packets dropped by the capture process.

Interpretation: this is a **passive baseline**, not a VRRP forwarding test. Keepalived is not installed/configured and no VRRP advertisements were being generated. Therefore, zero packets are expected and do not show that VMware VMnet8 blocks VRRP. A later controlled test must generate known protocol-112 traffic and capture simultaneously at sender and receiver before drawing a forwarding conclusion. Do not assign the candidate VIP or enable Keepalived ownership as part of passive discovery.

Command issued from the Mac to capture on master:

```bash
ssh -tt sandesh@172.16.204.133 \\
  'sudo timeout 20 tcpdump -ni ens33 "ip proto 112"'
```

Actual startup output supplied:

```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens33, link-type EN10MB (Ethernet), snapshot length 262144 bytes
```

This confirms tcpdump started and attached to `ens33`. The user has not yet supplied the command's final packet counters (for example, packets captured / received by filter), so the capture result is **PENDING**. Do not record this as a zero-packet capture or as evidence that VRRP is blocked.

Because Keepalived is not installed/configured and no VRRP advertisements are expected from this lab yet, an empty timed capture would be a baseline observation only. It would not establish whether VMnet8 can forward VRRP. A later controlled test must generate known VRRP-like protocol-112 traffic or use a carefully planned Keepalived test, while capturing simultaneously on the sender and receiver. Do not assign the candidate VIP or enable Keepalived ownership as part of passive discovery.

### 14.5 Save and inspect a short capture

For a short diagnostic capture that can be examined later:

```bash
# On a Linux guest; capture for at most 20 seconds
sudo timeout 20 tcpdump -ni ens33 -s 0 -w /tmp/vrrp-baseline.pcap 'ip proto 112'

# Read the saved capture
sudo tcpdump -nn -r /tmp/vrrp-baseline.pcap
```

The capture file contains network metadata and potentially packet payloads. Keep it local to the lab, review it before sharing, and remove it when no longer needed. Avoid capturing all traffic for long periods; use a narrow filter and short duration.

### 14.6 Safety and interpretation

- Prefer a specific interface, narrow filter, and bounded capture duration.
- Use `sudo` only for the capture command that needs packet access.
- A packet visible on the sender does not prove it reached the receiver; capture at both ends when validating delivery.
- No packets in a capture can mean no sender was active, the filter was wrong, the interface was wrong, or packets did not reach that observation point. It does not by itself identify the cause.
- Seeing multicast membership or the `MULTICAST` interface flag does not prove multicast forwarding across VMware's virtual network.
- Do not edit nftables, VMware networking, DHCP, or K3s settings to make a capture show packets.
- Packet capture does not replace an application-level check: TCP listeners, TLS validation, HAProxy health, Keepalived state, and actual VIP failover must each be tested separately.

Reference: [tcpdump Linux manual](https://man7.org/linux/man-pages/man8/tcpdump.8.html).
