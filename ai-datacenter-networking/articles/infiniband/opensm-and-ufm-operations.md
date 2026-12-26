# OpenSM and NVIDIA UFM Fabric Operations

> **Evidence Labels**: Conceptual engineering guide grounded in NVIDIA InfiniBand, OpenSM, SHARP, and UFM Enterprise documentation. All command blocks use standard upstream syntax and placeholder identifiers (`<hca>`, `<lid>`, `<guid>`, `<ufm-host>`); they are labeled as illustrative workflows rather than captured production benchmark outputs.

## 1. Overview

In InfiniBand fabrics, routing, addressing, partitioning, and topology management are **centralized** inside the **Subnet Manager (SM)** and its companion **Subnet Administrator (SA)** — typically implemented by **OpenSM** (open-source or switch-embedded) or **NVIDIA UFM (Unified Fabric Manager)** (an enterprise management platform built around OpenSM with telemetry, high availability, SHARP integration, and REST APIs).

- **Subnet Manager (SM)** actively discovers switches and Host Channel Adapters (HCAs), assigns Local Identifiers (LIDs), computes and programs Linear Forwarding Tables (LFTs), distributes Partition Keys (PKeys), and periodically sweeps the fabric for topology changes.
- **Subnet Administrator (SA)** runs inside the same process and serves read requests from endpoints — answering queries for Node Records, Port Info Records, multicast groups, and `PathRecord` lookups (destination LID, Service Level, MTU, rate, and PKey).

Operators typically choose among three deployment tiers: switch-embedded SM (minimal footprint for small pods), dedicated standalone OpenSM (lightweight CLI-managed control plane), or NVIDIA UFM Enterprise (centralized observability, HA, PKey lifecycle management, SHARP Aggregation Manager HA, and automation APIs).

## 2. Architecture

```mermaid
flowchart TB
    UFM["NVIDIA UFM Enterprise<br/>(Web UI, REST API, Telemetry, SHARP, HA)"] --> SM["OpenSM Core Engine<br/>(LID assignment, LFT routing, PKeys, AR)"]
    SM --> SW["InfiniBand Spine / Leaf Switches"]
    SM --> HCA["ConnectX HCAs (IB Mode)"]
```

Every InfiniBand switch exposes an internal logical management port called **port 0**. Management traffic (Subnet Management Packets, or **SMPs**, and Performance Management Packets, or **PMA** queries) terminates on port 0:

- **`base port 0`**: Typical on externally managed leaf switches without a local management CPU; handles subnet management traffic only.
- **`enhanced port 0`**: Typical on managed switches running a local switch OS (such as MLNX-OS or NVOS); behaves like a host-capable endpoint so switch-resident software (including an embedded SM) can send and receive management packets on the fabric.

In modern UFM Enterprise container deployments, operators can run the monolithic `ufm-enterprise` service (Web UI, authentication, model, OpenSM, telemetry, and SHARP AM together) or optionally split out **`ufm-infra`** so Web, authentication, and topology storage remain up on both active and standby nodes while the management engine fails over, reducing API recovery time.

## 3. How It Works

### 3.1 Discovery, Sweeps, and Addressing

1. **Discovery & Sweeps**: OpenSM sweeps the fabric using SMPs sent to every device's Subnet Management Agent (SMA) to enumerate switches, HCAs, ports, and links.
2. **Hardware Identity vs. Fabric Address**:
   - **Node GUID / Port GUID**: Persistent 64-bit hardware identifiers.
   - **System Image GUID**: Shared identifier across ports or adapters belonging to the same system. Note that in virtualized or PCIe passthrough environments where two ports of the same dual-port HCA are assigned to different VMs, the shared System Image GUID causes UFM's device/topology views to group both ports under a single host object, while `Ports`, `Cables`, and `HCAs` views still list individual ports.
   - **LID (16-bit)** and **GID (128-bit)**: OpenSM assigns each port a unicast LID (ports awaiting initialization show `Base lid: 65535` / `0xffff` and `SM lid: 0`). The port's GID combines the 64-bit `subnet_prefix` (commonly `0xfe80000000000000`) with the 64-bit Port GUID.
3. **Cached vs. Live SM State**: Ports retain their last assigned LID and cached `SM lid` even if the Master SM stops or is disabled. Confirming port state alone is never enough to prove an SM is alive — always probe the SM directly with `sminfo`.

### 3.2 Routing Engines and LFT Programming

OpenSM calculates loop-free **Linear Forwarding Tables (LFTs)** and pushes one static egress-port table per switch (each switch simply looks up the destination LID and forwards out the programmed port; switches do not learn addresses autonomously):

| Routing Engine | Best Fit | Key Behavior |
| :--- | :--- | :--- |
| `minhop` | Small, irregular, or lab fabrics | Selects shortest hop-count paths; does not optimize for symmetric link balance or real-time congestion. |
| `updn` | Hierarchical tree / multi-tier fabrics | Enforces an up-then-down turn rule to guarantee deadlock-free credit-based routing across tiers. |
| `ftree` | Symmetric Clos / fat-tree AI clusters | Balances unicast paths symmetrically across all spines to maximize bisection utilization. |

On standard static LFTs, a given destination LID maps to a single fixed egress port even when equal-cost paths exist. On **Adaptive Routing (AR)**-capable switches (such as NVIDIA Quantum series) with supporting SM and HCA configuration, traffic toward the same destination LID can be dynamically spread across multiple SM-permitted egress ports based on real-time congestion.

### 3.3 OpenSM High Availability, Keys, and Reload Behavior

InfiniBand SMs elect a single **Master** (`SMINFO_MASTER`); other enabled SMs remain in **Standby** (`SMINFO_STANDBY`):

- **Election rules**: `sm_priority` ranges from `0` to `15` (higher wins). If two SMs tie at the highest priority, the numerically lower **Port GUID** wins.
- **Health polling**: Standby SMs query the Master every `sminfo_polling_timeout` milliseconds (commonly `5000` ms) and declare failover after `polling_retry_number` consecutive missed replies (commonly `4`).
- **Authentication keys**: `m_key` protects port-modifying SMPs; `sm_key` authenticates inter-SM communication; `sa_key` authenticates trusted SA requests.
- **Hot reload vs. restart**: In `opensm.conf`, parameters such as `m_key`, `sm_key`, `sa_key`, `sm_priority`, `sminfo_polling_timeout`, and `polling_retry_number` support runtime reload via `SIGHUP` (triggering a full sweep without stopping OpenSM). Parameters such as `subnet_prefix` are **not** hot-reloadable and require restarting OpenSM (or the `ufm-enterprise` service).
- **UFM Management mode constraint**: When starting UFM Enterprise in Management mode, **disable all other running SMs in the fabric first**. Setting UFM's priority to `15` does not substitute for stopping an existing active SM during startup, because an active external SM prevents UFM from taking control cleanly.

### 3.4 UFM Enterprise: Telemetry, SHARP, Partitioning, and REST API

- **Telemetry**: Modern UFM uses Primary and Secondary Telemetry microservices (replacing legacy standalone Telemetry Agent/History processes) to poll port counters and persist historical trends (configurable in `gv.cfg`, e.g., `history_enabled = true` and `history_sample_rate = 30`). Operators track `Port TX/RX Data Rate`, cumulative data counters, `Symbol Error Counter`, and `Port RX Error` to correlate job throughput drops with fabric health.
- **SHARP (Scalable Hierarchical Aggregation and Reduction Protocol)**: Offloads supported collective reductions (such as `Allreduce`) from CPUs/GPUs into switch ASIC aggregation engines arranged in a tree (leaf switches aggregate locally, spine switches combine subtotals and broadcast results downward).
  - **Control vs. data plane**: Switch ASICs execute the reduction on the data plane; the **Aggregation Manager (`sharp_am`)** integrated into UFM allocates trees and switch resources on the control plane.
  - **Hardware modes**: Low-latency aggregation targets small messages (supported on ConnectX-5 and later); streaming aggregation pipelines large messages (requiring ConnectX-6 or later HCAs and SHARP-capable Quantum/Quantum-2 switches).
  - **Application integration**: MPI workloads enable SHARP through HCOLL (e.g., `mpirun -x HCOLL_ENABLE_SHARP=2 ...`), while NCCL workloads use CollNet plus the RDMA/SHARP plugin (e.g., `export NCCL_COLLNET_ENABLE=1`).
  - **HA requirement**: Cross-host automatic failover for `sharp_am` requires UFM Enterprise; community OpenSM does not provide automatic AM takeover and requires manual AM restart on the new Master host.
- **PKey Partitioning**: InfiniBand's logical isolation mechanism (analogous to Ethernet VLANs) uses a 16-bit Partition Key stored in every HCA port's PKey table:
  - **MSB (1 bit)**: Membership type — `1` = **Full**, `0` = **Limited**.
  - **Lower 15 bits**: Partition number (e.g., default partition `0x7fff`; with Full bit set it reads back as `0xffff`). A service partition `0x1666` appears as `0x1666` for Limited members and `0x9666` (`0x1666 | 0x8000`) for Full members.
  - **Communication matrix**: `Full ↔ Full` and `Full ↔ Limited` are **permitted**; `Limited ↔ Limited` is **blocked** (typically manifesting as RDMA connection setup failure such as status 12 or no data flow).
  - **Management**: Configure via UFM GUI/REST API or OpenSM's `partitions.conf` followed by `SIGHUP`, then confirm active entries in host sysfs.
- **REST API & Scheduler Integration**: UFM exposes HTTPS REST endpoints (commonly used by Slurm prologs/epilogs, Kubernetes operators, and CI validation pipelines) to query inventory/alarms/telemetry and automate tenant PKey creation or port isolation. Use token-based authentication, strict TLS verification, and least-privilege roles in production.

### 3.5 Centralized Prometheus and Grafana Monitoring

Because every InfiniBand switch and HCA responds to SMP/PMA queries over the fabric, a single management host with one IB port (via its `/dev/infiniband/umad*` device) can monitor the entire cluster **without deploying exporters on compute nodes**:

| Collection Command | Data Read | Typical Prometheus Metric | Operational Signal |
| :--- | :--- | :--- | :--- |
| `ibnetdiscover -C <hca> -P 1 -p` | Nodes, links, and link rates | `ib_fabric_nodes`, `ib_fabric_links`, `ib_fabric_link_speed_gbps` | Missing nodes, dropped links, unexpected speed downgrade |
| `smpquery -C <hca> -P 1 portinfo <lid> <port>` | Logical port state (`4` = `Active`) | `ib_ca_port_state` | Ports stuck in `Initializing` or `Down` |
| `perfquery -C <hca> -P 1 -x <lid> <port>` | Extended 64-bit TX/RX counters | `ib_ca_port_xmit_data_bytes_total`, `ib_ca_port_rcv_data_bytes_total` | Link utilization, straggler detection |
| `perfquery -C <hca> -P 1 <lid> <port>` | Standard error counters | `ib_ca_port_symbol_error_total` | Rising symbol errors, `link_downed`, `xmit_discards` |
| `sminfo -C <hca> -P 1` | Master SM GUID, LID, priority, state | `ib_sm_info`, `ib_sm_priority`, `ib_sm_state` | Unexpected Master failover / `expected_master` mismatch |

Track **counter saturation** as well: legacy 32-bit PMA counters wrap or saturate quickly on high-speed links, so always prefer extended 64-bit counters (`perfquery -x`) and alert on deltas rather than raw totals.

## 4. Verification Commands

All commands below use placeholder names (`<hca>`, `<lid>`, `<src_lid>`, `<dst_lid>`, `<ufm-host>`). Run read-only commands first when triaging live production clusters.

### 4.1 Local HCA and Port Health

**[Illustrative — Standard IB Host CLI (Local Read, No Fabric Packets)]**
```bash
# Map RDMA device names to IPoIB network interfaces
ibdev2netdev

# Check port state, physical state, rate, Base LID, SM LID, and Port GUID
ibstat <hca>

# Single-line kernel RDMA subsystem view
rdma link show <hca>/1

# Confirm active RDMA MTU (typically 4096 bytes)
ibv_devinfo -d <hca>
```

Healthy initialized ports report `State: Active`, `Physical state: LinkUp`, a valid `Base lid` (not `65535`), a non-zero `SM lid`, and `active_mtu: 4096`.

### 4.2 Subnet Discovery and Topology Inspection

**[Illustrative — Standard IB Discovery CLI (Hop-by-Hop SMA Queries)]**
```bash
# Full topology dump with concise single-line port pairs
ibnetdiscover -C <hca> -P 1 -p

# Fabric-wide link width, per-lane signaling rate, and state
iblinkinfo -C <hca> -P 1

# Filtered CA and switch inventories
ibhosts -C <hca> -P 1
ibswitches -C <hca> -P 1
```

> **Operational Caution**: Both `ibhosts` and `ibswitches` execute a full `ibnetdiscover` sweep across every reachable node and filter the output afterward. Running them frequently in large multi-thousand-HCA clusters adds unnecessary management query load to SMAs.

### 4.3 SM Election, SA Queries, and Path Verification

**[Illustrative — Standard SM/SA & Path CLI]**
```bash
# Query the Master SM (add a target <sm_lid> to inspect a Standby SM)
sminfo -C <hca> -P 1
sminfo -C <hca> -P 1 <sm_lid>

# Query Subnet Administrator records
saquery -C <hca> NR
saquery -C <hca> PIR
saquery -C <hca> -p --src-to-dst <src_lid>:<dst_lid>

# Inspect a switch's LFT and trace hop-by-hop egress ports
ibroute -C <hca> -P 1 <switch_lid>
ibtracert -C <hca> -P 1 <src_lid> <dst_lid>

# Resolve LID to GID and verify management-plane reachability
ibaddr -C <hca> <lid>
ibping -C <hca> -P 1 -L <dst_lid> -c 2
```

### 4.4 Diagnostics, Counters, and PKey Verification

**[Illustrative — Standard Diagnostics & PKey Readback CLI]**
```bash
# Full fabric health, BER, duplicate GUID, routing, and optical cable report
ibdiagnet --get_cable_info

# Read standard error counters and 64-bit extended traffic counters
perfquery -C <hca> -P 1 <lid> <port>
perfquery -C <hca> -P 1 -x <lid> <port>

# Inspect active non-zero PKey entries on a host port
grep -Hvi 0x0000 /sys/class/infiniband/<hca>/ports/1/pkeys/*
```

### 4.5 OpenSM, UFM, and Switch SM Control

**[Illustrative — Service Status, Reload & Switch CLI]**
```bash
# Standalone OpenSM service status and hot reload (for runtime-updatable keys)
systemctl status opensm
pkill -HUP -x opensm

# Containerized UFM status and license check
systemctl is-active ufm-enterprise
docker exec ufm /opt/ufm/scripts/show_ufm_status.sh -e
docker exec ufm /opt/ufm/scripts/show_license.sh

# Illustrative UFM REST API read-only health check (token/TLS placeholders)
curl -sk -H "Authorization: Basic <token>" \
  "https://<ufm-host>/ufmRest/app/ufm_version"
```

On MLNX-OS switches with an embedded SM:

**[Illustrative — Switch CLI (MLNX-OS)]**
```text
show ib sm
show ib sm sm-priority
show interfaces ib 1/1
```

## 5. Common Failure Scenarios

1. **Suboptimal Routing Engine**: Running `minhop` instead of `ftree` on a symmetric fat-tree topology causes asymmetric link utilization and spine congestion during collective workloads.
2. **Standby SM Priority Conflict**: Misconfigured `sm_priority` values (or unexpected Port GUID tie-breakers) trigger unplanned Master elections or preemption during maintenance windows.
3. **UFM Startup Blocked by an Existing SM**: Starting UFM Enterprise in Management mode while a switch-embedded SM or standalone OpenSM is still active prevents clean takeover; disable all external SMs first rather than relying on priority `15` alone.
4. **Silent Link Degradation and Counter Saturation**: Rising BER, symbol errors, or `link_downed` counts on a degraded optic or DAC stall collective jobs until `ibdiagnet`, `perfquery`, or UFM isolates the port. Unmonitored 32-bit counters can saturate and mask ongoing errors.
5. **Stale Cached `sm_lid` After SM Outage**: `rdma link show` and `ibstat` can continue displaying `ACTIVE` and the previous `SM lid` even after the SM stops. Always confirm live responsiveness with `sminfo`.
6. **PKey Misconfiguration and `Limited ↔ Limited` Isolation**: Assigning two communicating tenant ports as `Limited` members blocks traffic between them (commonly causing RDMA connection setup failure, e.g., status 12). Verify exact port GUIDs, PKey index alignment (`--pkey_index`), and sysfs PKey tables after every change.
7. **PCIe Width/Speed Degradation Capping Throughput**: An HCA can report `Active / LinkUp` at full InfiniBand line rate while host-to-NIC throughput stalls at half rate (and UFM raises `PCI Width Degradation` or `PCI Speed Degradation` alarms) when a PCIe slot or Socket Direct auxiliary harness is disconnected or downgraded.
8. **Stopped `sharp_am` / Topology Init Failure**: If `sharp_am` exits due to topology mismatch or unsupported hardware, UFM raises an alarm and jobs cannot use in-network aggregation until the issue is resolved.
9. **Excessive Discovery Load on Large Fabrics**: Unthrottled scripts repeatedly calling `ibhosts`, `ibswitches`, or `ibnetdiscover` saturate switch and HCA SMAs during sweeps or outages.
10. **Non-Hot-Reloadable Config Changes**: Editing `subnet_prefix` (or virtualization settings) in `opensm.conf` and sending only `SIGHUP` leaves the old runtime value active; a full SM/UFM restart is required.

## 6. Design Trade-Offs

| Option | Footprint & Cost | Observability & APIs | HA & SHARP AM HA | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Switch-Embedded SM** | Zero extra servers | Basic switch CLI | Basic priority-based SM failover; no platform telemetry | Small lab pods and bootstrap bring-up |
| **Standalone OpenSM (HA Pair)** | Low (2 lightweight hosts) | CLI + DIY Prometheus/Grafana exporter | Priority-based SM failover; manual `sharp_am` failover | Cost-sensitive clusters with strong Linux automation |
| **NVIDIA UFM Enterprise (HA Pair)** | Dedicated HA servers + per-HCA license | Full GUI, telemetry history, cable reports, REST API | Automated SM HA + official cross-host `sharp_am` HA; optional `ufm-infra` split | Production multi-hundred/thousand-node AI GPU clusters |

## 7. Interview Questions and Answers

1. **How does `OpenSM` compare with `BGP/EVPN`?**  
   OpenSM is a centralized SDN-like controller that sweeps the fabric, computes global forwarding tables from one vantage point, and programs every switch LFT. BGP/EVPN uses distributed per-node control-plane peering to exchange reachability state.
2. **Which routing algorithm fits a symmetric Clos / fat-tree InfiniBand cluster best?**  
   `ftree` (fat-tree routing), which symmetrically balances unicast paths across all spines to minimize congestion hotspots.
3. **What is the difference between the SM and the SA?**  
   The SM actively discovers devices, assigns LIDs, and programs switch LFTs and port PKeys. The SA responds to client queries (`saquery`) for topology records and `PathRecord` attributes (LID, SL, MTU, rate, PKey).
4. **How does InfiniBand PKey membership enforce isolation?**  
   A 16-bit PKey consists of a 1-bit MSB membership flag (`1` = Full, `0` = Limited) and a 15-bit partition ID. `Full ↔ Full` and `Full ↔ Limited` can communicate, while `Limited ↔ Limited` is blocked — allowing shared service endpoints (Full) to serve mutually isolated tenants (Limited).
5. **Why can `ibstat` show `State: Active` even when the Master SM is down?**  
   HCA ports cache their assigned `Base lid` and `SM lid` and remain `Active` on already-configured links after an SM stops. Always verify active SM responsiveness with `sminfo`.
6. **Which `opensm.conf` changes apply via `SIGHUP` versus requiring a restart?**  
   Runtime-updatable parameters (`sm_priority`, `m_key`, `sm_key`, `sa_key`, `sminfo_polling_timeout`, `polling_retry_number`, and `partitions.conf`) reload on `SIGHUP` with a sweep; structural parameters like `subnet_prefix` require restarting OpenSM or `ufm-enterprise`.
7. **Why can a single management host monitor an entire IB fabric without host-side exporters?**  
   Every switch and HCA exposes SMP/PMA agents on the fabric. A central collector attached through one IB `umad` device can poll `ibnetdiscover`, `smpquery`, `perfquery`, and `sminfo` across the subnet and export unified metrics to Prometheus and Grafana.

## 8. References

- **NVIDIA UFM Enterprise User Manual**
- **NVIDIA SHARP Deployment and Administration Guide**
- **OpenSM (`linux-rdma/opensm`) Documentation**
- **NVIDIA DOCA / MLNX_OFED InfiniBand Diagnostic Tools (`infiniband-diags`) Reference**
