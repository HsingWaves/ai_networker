# InfiniBand Switch Deployment, Bring-Up, and Fabric Diagnostics

> **Evidence Labels**: Every CLI invocation is marked **`[Verified]`** when it reflects standard upstream MLNX-OS, NVOS/NVUE, `infiniband-diags`, `rdma-core`, or `ibdiagnet` command syntax. Every example command output block is marked **`[Illustrative]`** and uses placeholder identifiers (`<spine-guid>`, `<leaf1-lid>`, `<hca-id>`, `<mgmt-ip>`, `<serial-number>`, etc.) rather than live cluster captures or fabricated benchmarks.

---

## 1. Overview & Problem Statement

Deploying an InfiniBand (IB) fabric is fundamentally different from standing up an Ethernet Leaf-Spine network. An IB switch does **not** run BGP, OSPF, or spanning tree, and it does not autonomously learn Layer 2 addresses from ingress frames. Without an active **Subnet Manager (SM)** discovering topology, assigning Local Identifiers (LIDs), and programming Linear Forwarding Tables (LFTs), every physically cabled switch and Host Channel Adapter (HCA) link remains stalled in the logical `Initializing` state — even when optics show `LinkUp` at full line rate.

During greenfield cluster bring-up and Day-2 incident triage, AI infrastructure engineers routinely face three overlapping challenges:

1. **Control-Plane vs. Data-Plane Ambiguity**: Ports cache their last assigned `Base lid` and `SM lid` even after a Master SM goes offline, masking control-plane outages behind `ACTIVE / LINK_UP` output.
2. **Physical-Layer Degradation Before Job Failure**: Marginal optical transceivers, dirty MPO/LC connectors, or bent Direct Attach Copper (DAC) cables accumulate Pre-FEC symbol errors long before a link drops — degrading collective operations (NCCL/MPI) with silent tail-latency spikes.
3. **Host-Side Bottlenecks Disguised as Fabric Bugs**: Incorrect PCIe lane seating, mismatched RDMA MTUs, Socket Direct single-harness cabling, or firmware drift between HCAs and switches can cap throughput well below IB link speed while `iblinkinfo` reports a clean 4X fabric.

This guide walks end-to-end through physical InfiniBand fabric bring-up, initial switch configuration (covering MLNX-OS with NVOS/NMX contrasts), transceiver/FEC/BER validation, subnet discovery and counter diagnostics, nine real-world failure modes, architectural trade-offs, and progressive interview questions. For deep dives into OpenSM high availability, SHARP aggregation, and UFM Enterprise telemetry, see [opensm-and-ufm-operations.md](./opensm-and-ufm-operations.md).

---

## 2. Physical InfiniBand Fabric Bring-Up Architecture

A typical two-tier InfiniBand AI pod connects compute-node HCAs (e.g., ConnectX-5/6/7/8 in native IB mode) to Leaf switches, which uplink symmetrically to Spine switches. Out-of-band (OOB) Ethernet management reaches the switch management CPU (`mgmt0`) and compute BMCs/SSH interfaces, while in-band IB management packets (SMPs and PMA queries) traverse the data fabric itself and terminate on every switch's internal logical **port 0**.

```mermaid
flowchart TB
    subgraph CTRL["Control & Management Plane"]
        OOB["OOB Management Switch (Ethernet)<br/>mgmt0 / SSH / Console"]
        UFM["NVIDIA UFM Enterprise / Standalone OpenSM<br/>(Master SM, Priority 15, Telemetry, SHARP AM)"]
    end

    subgraph FABRIC["InfiniBand Spine-Leaf Fabric (Quantum / Legacy Switch-IB)"]
        SPINE["Spine Switch (Managed)<br/>enhanced port 0 | MLNX-OS or NVOS/NMX<br/>Standby SM (e.g., Priority 13)"]
        LEAF1["Leaf Switch 01 (Externally Managed or Managed)<br/>base or enhanced port 0"]
        LEAF2["Leaf Switch 02 (Externally Managed or Managed)<br/>base or enhanced port 0"]
    end

    subgraph COMPUTE["Compute Tier (ConnectX HCAs in IB Mode)"]
        H1["Compute Node A<br/>HCA &lt;hca-id&gt;/1"]
        H2["Compute Node B<br/>HCA &lt;hca-id&gt;/1"]
        H3["Compute Node C<br/>HCA &lt;hca-id&gt;/1"]
    end

    OOB -. "Ethernet OOB (IP)" .-> SPINE
    OOB -. "Ethernet OOB (IP)" .-> UFM
    OOB -. "Ethernet OOB (IP)" .-> H1
    OOB -. "Ethernet OOB (IP)" .-> H2
    OOB -. "Ethernet OOB (IP)" .-> H3

    UFM -- "IB Link (SMP / SA / PMA)" --> LEAF2
    SPINE <-->|"4X IB Uplinks (EDR/HDR/NDR/XDR)"| LEAF1
    SPINE <-->|"4X IB Uplinks (EDR/HDR/NDR/XDR)"| LEAF2

    LEAF1 <-->|"4X IB Downlink"| H1
    LEAF1 <-->|"4X IB Downlink"| H2
    LEAF2 <-->|"4X IB Downlink"| H3
```

### Same-Leaf vs. Cross-Leaf Forwarding Behavior

- **Intra-Leaf Path (1 Switch Hop)**: Traffic between Compute Node A and Compute Node B enters Leaf 01, matches Node B's destination LID in Leaf 01's LFT, and exits directly down to Node B. It never touches the Spine.
- **Cross-Leaf Path (3 Switch Hops)**: Traffic between Compute Node A and Compute Node C exits Leaf 01 via an SM-selected uplink to the Spine, traverses the Spine's LFT down to Leaf 02, and exits Leaf 02 to Node C.
- **Two Independent Address Spaces**: Keep an explicit inventory separating Ethernet OOB management IPs (`mgmt0`, host management NICs) from IB fabric identities (64-bit persistent **GUIDs**, 16-bit SM-assigned **LIDs**, and 128-bit **GIDs**).

---

## 3. Switch Initial Bring-Up & Subnet Manager Enablement

### 3.1 Platform Families: MLNX-OS vs. NVOS (NVUE / NMX)

| Aspect | MLNX-OS (Classic Managed IB) | NVOS / NVUE (Quantum-2 / Quantum-X800 / NMX) |
| :--- | :--- | :--- |
| **Typical Hardware** | Legacy Switch-IB (e.g., SB7700/SB7800) and earlier Quantum switches | Newer Quantum-2 / Quantum-X800 platforms and NMX-C / rack-scale IB domains |
| **CLI Paradigm** | Imperative Cisco-like (`configure terminal`, `show ...`, `write memory`) | Declarative NVUE (`nv set ...`, `nv config apply`, `nv show ...`) |
| **Management Interface** | Dedicated Ethernet `mgmt0` + internal IB `enhanced port 0` | Dedicated Ethernet `eth0` / `mgmt` + internal IB `enhanced port 0` |
| **Fabric SM Role** | Embedded SM useful for lab bootstrap; offloaded to UFM in production | Typically managed externally by UFM/OpenSM; switch OS focuses on platform & telemetry |

### 3.2 Serial Console & OOB Management Bootstrap

When bringing up a managed switch from bare metal, connect over the RJ45/USB serial console using standard UART parameters: **115200 bps, 8 data bits, no parity, 1 stop bit, flow control `None`**.

If you are rebuilding a lab switch from scratch, wipe prior configuration and reboot before applying a clean baseline. Always type confirmation prompts (`YES`) manually rather than pasting multi-line scripts across a reboot.

**`[Verified]` MLNX-OS initial factory reset and OOB setup syntax:**

```text
enable
configure terminal
reset factory
```

After reboot, decline the interactive setup wizard if applying explicit CLI automation, then configure hostname, static `mgmt0`, default gateway, SSH, and persistent save:

```text
enable
configure terminal
hostname <spine-hostname>
no interface mgmt0 dhcp
no interface mgmt0 zeroconf
interface mgmt0
  ip address <mgmt-ip> <subnet-mask>
  no shutdown
  exit
ip default-gateway <gateway-ip>
ssh server enable
exit
write memory
```

Verify the switch OS release, hardware inventory (chassis, fans, PSUs, ASIC revision), and running configuration:

```text
show version
show inventory
show running-config
```

### 3.3 Management Port (`mgmt0`) vs. IB Data Ports vs. Internal `port 0`

Engineers coming from Ethernet often confuse the three distinct port types on an InfiniBand switch:

1. **Out-of-Band Ethernet (`mgmt0`)**: Carries SSH, SNMP/gNMI, Syslog, NTP, and Web/REST traffic. It has zero visibility into IB data forwarding and cannot carry RDMA traffic.
2. **Front-Panel IB Ports (`IB1/1`–`IB1/N`)**: High-speed optical/DAC ports that carry both RDMA data traffic (VL0–VL14 depending on QoS/SL mapping) and control-plane management packets (**VL15** is strictly reserved for Subnet Management Packets and is not subject to normal credit-based data flow blockage).
3. **Internal Logical `port 0`**: Every IB switch exposes a virtual `port 0` defined by the IBTA Architecture Specification. All management packets addressed to the switch itself terminate here:
   - **`base port 0`**: Exposed by externally managed switches lacking a local management CPU (e.g., unmanaged Leaf switches). Supports subnet management termination only (`SwitchInfo.EnhancedPort0 = 0`).
   - **`enhanced port 0`**: Exposed by managed switches running MLNX-OS or NVOS (`SwitchInfo.EnhancedPort0 = 1`). Provides host-like send/receive capability so switch-resident processes — such as an embedded SM — can participate on the IB fabric.

### 3.4 Subnet Manager Enablement & Priority Strategy

Before enabling an SM, inspect an uninitialized HCA port to confirm the classic pre-SM signature: `Physical state: LinkUp`, `State: Initializing`, `Base lid: 65535` (`0xffff`), and `SM lid: 0`.

**`[Verified]` MLNX-OS SM verification and enablement syntax:**

```text
show ib sm
show ib sm sm-priority
configure terminal
  ib sm sm-priority 13
  ib sm
  exit
write memory
```

**`[Verified]` Confirm switch IB uplink state, speed, width, MTU, and error counters:**

```text
show interfaces ib 1/1
```

**`[Illustrative]` Excerpt of healthy switch IB interface output (placeholder values):**

```text
IB1/1 state:
    Logical port state      : Active
    Physical port state     : LinkUp
    Current line rate       : <line-rate> Gbps
    Speed                   : <edr|hdr|ndr>
    Width                   : 4X
    Max supported MTUs      : 4096
    MTU                     : 4096
    Operational VLs         : VL0 - VL7
    RX errors               : 0
    Symbol errors           : 0
    VL15 dropped packets    : 0
    TX discarded packets    : 0
```

#### Why Assign Priority `13` to a Switch SM?

OpenSM/MLNX-OS SM election priority ranges from **`0` to `15`** (higher value wins; ties break in favor of the numerically **lower Port GUID**).

- **Tier `15` (Reserved for Primary UFM / Dedicated SM)**: Allows the central management node to serve as Master SM once deployed.
- **Tier `14` (Reserved for Secondary / Standby UFM HA Node)**: Deterministic automatic failover target.
- **Tier `13` (Embedded Switch SM Bootstrap)**: Safe for initial fabric bring-up and emergency fallback while guaranteeing deterministic hierarchy.

> **Operational Warning**: When transitioning control from an embedded switch SM to **NVIDIA UFM Enterprise in Management Mode**, disable all other running SMs *before* starting UFM. Relying on priority `15` alone during UFM startup can prevent UFM from taking ownership cleanly if another active Master SM is already holding the fabric.

---

## 4. Optical Transceiver, Link Training, FEC & BER Inspection

### 4.1 Local Host HCA State (`rdma`, `ibstat`, `ibv_devinfo`)

Local read commands inspect kernel/driver state without transmitting packets across the IB fabric — safe to run frequently even on massive clusters.

**`[Verified]` Local HCA and RDMA link inspection commands:**

```bash
rdma link show <hca-id>/1
ibstat <hca-id>
ibv_devinfo -d <hca-id>
```

**`[Illustrative]` Healthy vs. Waiting-for-SM `ibstat` comparison:**

```text
# Before SM initialization (physical layer up, logical layer waiting)
CA '<hca-id>'
    CA type: <ca-type>
    Number of ports: 1
    Firmware version: <fw-ver>
    Node GUID: <hca-node-guid>
    Port 1:
        State: Initializing
        Physical state: LinkUp
        Rate: <rate-gbps>
        Base lid: 65535
        SM lid: 0
        Port GUID: <hca-port-guid>
        Link layer: InfiniBand

# After SM initialization
    Port 1:
        State: Active
        Physical state: LinkUp
        Base lid: <assigned-lid>
        SM lid: <master-sm-lid>
```

Key fields to verify:
- **`State: Active` / `Physical state: LinkUp`**: Both logical and physical link training completed.
- **`max_mtu` vs. `active_mtu` (via `ibv_devinfo`)**: For AI training workloads, verify `active_mtu: 4096 (5)`.
- **`fw_ver`**: Record exact HCA firmware revision to compare across homogeneous compute racks.

### 4.2 Fabric-Wide Link Width, Speed & Topology (`iblinkinfo`, `ibnetdiscover`)

**`[Verified]` Fabric link and topology discovery commands:**

```bash
iblinkinfo -C <hca-id> -P 1
ibnetdiscover -C <hca-id> -P 1
```

**`[Illustrative]` `iblinkinfo` output showing 4X link state and peer mapping:**

```text
Switch: <leaf1-guid> <leaf1-name>:
    <leaf1-lid>   1[  ] ==( 4X   <lane-gbps> Gbps Active/  LinkUp)==>  <hca1-lid>  1[  ] "<node1> <hca-id>" ( )
    <leaf1-lid>  36[  ] ==( 4X   <lane-gbps> Gbps Active/  LinkUp)==>  <spine-lid> 1[  ] "<spine-desc>" ( )
```

Confirm every cabled link negotiates full lane width (`4X`) and expected per-lane signaling rate (for example, EDR uses `25.78125 Gbps` per lane with 64b/66b encoding ≈ 100 Gbps aggregate; HDR uses ~50G PAM4 per lane ≈ 200G aggregate; NDR uses ~100G PAM4 per lane ≈ 400G aggregate). Any link showing `1X` or `2X` indicates degraded width reduction (bad lane, dirty ferrule, or damaged copper twinax).

> **Scale Caution**: `ibhosts`, `ibswitches`, `ibnetdiscover`, and `iblinkinfo` walk the fabric hop-by-hop sending SMP queries to every device's Subnet Management Agent (SMA). Even `ibswitches` runs a full `ibnetdiscover` sweep before filtering output. Avoid running them in tight loops on multi-thousand-GPU fabrics; use UFM REST APIs or cached topology files instead.

### 4.3 Deep Cable, Transceiver & BER Validation (`ibdiagnet --get_cable_info`)

For production acceptance testing and optical fault isolation, `ibdiagnet` (part of Mellanox OFED / DOCA-OFED) collects transceiver EEPROM/DOM telemetry, link training metrics, firmware versions, and Forward Error Correction (FEC) counters across the entire subnet in a single structured pass.

**`[Verified]` Full fabric diagnostic and cable telemetry collection:**

```bash
ibdiagnet --get_cable_info --extended_speeds all -o /tmp/ibdiagnet_out
```

Key generated files in the output directory include:
- `ibdiagnet2.cables`: Transceiver part number, vendor, cable length, DOM temperature, supply voltage, RX optical power, and TX bias current per port.
- `ibdiagnet2.db_csv` / `ibdiagnet2.pm`: Full port counters, BER estimates, and FEC statistics.
- `ibdiagnet2.sm`: Detected SM instances, priorities, and states (flags rogue/duplicate SMs immediately).
- `ibdiagnet2.log`: Consolidated summary of errors and warnings (MTU mismatches, symbol errors, link width reductions, duplicate GUIDs).

### 4.4 Pre-FEC vs. Post-FEC BER Thresholds

Modern high-speed IB links (HDR/NDR/XDR using PAM4 modulation) rely heavily on **RS-FEC (Reed-Solomon Forward Error Correction)** to recover from transient bit flips without dropping packets:

| Metric | What It Measures | Engineering Threshold Guidance | Operational Action |
| :--- | :--- | :--- | :--- |
| **Pre-FEC (Raw) BER** | Bit error rate *before* FEC correction (reflects raw optical/copper signal integrity). | Healthy links: typically `< 1E-7` to `< 1E-8` (varies by platform/speed spec). Warning band: rising above `1E-6` to `1E-5`. | Early-warning indicator! Inspect/clean fiber end-faces, verify bend radius, check optical RX power in `ibdiagnet2.cables`, and schedule preventive swap before link flaps. |
| **Post-FEC (Effective) BER** | Residual uncorrectable error rate *after* FEC decoding. | Must remain effectively zero (`< 1E-15` target / zero uncorrectable codewords). | Any non-zero uncorrectable FEC error means corrupted frames are being discarded or retransmitted — **replace cable/transceiver immediately** and isolate port if flapping. |
| **Raw BER vs. Eff BER** | `ibdiagnet` / switch telemetry reports `Raw BER` (Pre-FEC) and `Eff BER` (Post-FEC). | Always trend deltas over time (not just static lifetime totals). | A rising Pre-FEC BER with flat zero Post-FEC BER tells you *degradation is occurring* while FEC is still masking it from NCCL. |

---

## 5. Fabric Discovery, Routing & Counters

### 5.1 Query Method Classification

Understanding **where** a command gets its data prevents misdiagnosis during an outage:

| Command | Primary Purpose | Mechanism | Works When Master SM Is Down? |
| :--- | :--- | :--- | :--- |
| `rdma link show` / `ibstat` / `ibv_devinfo` | Local port state, LID, MTU, GUID, FW | Local kernel/driver read | Yes (shows cached state) |
| `sminfo` | Live Master SM check (LID, GUID, priority, state) | Direct query to cached SM LID | Times out (proves SM is dead) |
| `saquery` | Query SA records (Node, PathRecord, Multicast, PKey) | Query to Subnet Administrator | No (times out) |
| `ibhosts` / `ibswitches` / `ibnetdiscover` / `iblinkinfo` | Inventory, adjacency, link width/speed | Hop-by-hop SMA walk | Partially (only initialized ports) |
| `ibroute` / `ibtracert` | Inspect switch LFTs & trace hop-by-hop path | Direct SMP read of switch LFTs | Yes (reads cached switch tables) |
| `perfquery -x` | Extended hardware error & traffic counters | PMA query to target port | Yes (by LID or DR path) |
| `ibping` | Verify IB management-plane reachability | Client/server MAD ping | Yes (if LFTs are programmed) |

### 5.2 Verifying the Live Master SM (`sminfo`) & SA (`saquery`)

**`[Verified]` Master SM and Subnet Administrator queries:**

```bash
# Confirm live responsiveness of the Master SM (do not trust cached sm_lid alone)
sminfo -C <hca-id> -P 1

# Query SA for NodeRecords, PathRecords, or specific PKey table info
saquery -C <hca-id> -P 1 --node-records
saquery -C <hca-id> -P 1 PathRecord --src-lid <src-lid> --dst-lid <dst-lid>
```

**`[Illustrative]` Healthy `sminfo` output:**

```text
sminfo: sm lid <master-sm-lid> sm guid <spine-guid>, activity count <counter> priority 13 state 3 SMINFO_MASTER
```

If `sminfo` returns `Connection timed out` on `dport (Lid <sm-lid>)`, the cached SM is unreachable or stopped — even if `rdma link show` still displays `ACTIVE / LINK_UP`.

### 5.3 Inspecting LFT Forwarding Tables (`ibroute`) & Path Tracing (`ibtracert`)

Because InfiniBand switches forward deterministically using SM-programmed **Linear Forwarding Tables (LFTs)**, reading a switch's LFT tells you *exactly* which egress port handles any destination LID.

**`[Verified]` LFT inspection and hop-by-hop path tracing:**

```bash
# Dump unicast LFT entries of a switch by its port 0 LID
ibroute -C <hca-id> -P 1 <switch-lid>

# Trace hop-by-hop path between source LID and destination LID
ibtracert -C <hca-id> -P 1 <src-lid> <dst-lid>
```

**`[Illustrative]` Same-Leaf (1-switch) vs. Cross-Leaf (3-switch) `ibtracert` output:**

```text
# Same-Leaf path: 1 switch traversed
From ca {<src-guid>} portnum 1 lid <src-lid>-<src-lid> "<node-a> <hca-id>"
[1] -> switch port {<leaf1-guid>}[1] lid <leaf1-lid>-<leaf1-lid> "<leaf1-name>"
[3] -> ca port {<dst-same-guid>}[1] lid <dst-same-lid>-<dst-same-lid> "<node-b> <hca-id>"
To ca {<dst-same-guid>} portnum 1 lid <dst-same-lid>-<dst-same-lid> "<node-b> <hca-id>"

# Cross-Leaf path: 3 switches traversed (Leaf -> Spine -> Leaf)
From ca {<src-guid>} portnum 1 lid <src-lid>-<src-lid> "<node-a> <hca-id>"
[1] -> switch port {<leaf1-guid>}[1] lid <leaf1-lid>-<leaf1-lid> "<leaf1-name>"
[36] -> switch port {<spine-guid>}[1] lid <spine-lid>-<spine-lid> "<spine-name>"
[3] -> switch port {<leaf2-guid>}[36] lid <leaf2-lid>-<leaf2-lid> "<leaf2-name>"
[1] -> ca port {<dst-cross-guid>}[1] lid <dst-cross-lid>-<dst-cross-lid> "<node-c> <hca-id>"
To ca {<dst-cross-guid>} portnum 1 lid <dst-cross-lid>-<dst-cross-lid> "<node-c> <hca-id>"
```

*Reading tip*: The number in brackets *before* the arrow (`[36] ->`) is the **egress port** of the previous hop; the number *after* the switch GUID (`[1]`) is the **ingress port** of the next hop.

### 5.4 Extended Performance Counters (`perfquery -x`)

**`[Verified]` Query extended 64-bit port counters and clear after baseline (use `-R` only during maintenance/controlled tests):**

```bash
perfquery -C <hca-id> -P 1 -x <target-lid> <target-port>
# To read and reset counters in a controlled test window:
# perfquery -C <hca-id> -P 1 -x -R <target-lid> <target-port>
```

Critical counters to monitor (always compute **deltas** across a known interval):
- **`SymbolErrorCounter` / `LinkErrorRecoveryCounter`**: Physical-layer bit/symbol errors and link re-training events.
- **`LinkDownedCounter`**: Hard link drops. Even `1` increment during a training run can abort an NCCL collective.
- **`PortRcvErrors` / `PortRcvRemotePhysicalErrors`**: Corrupted incoming frames or upstream physical faults propagated downstream.
- **`PortXmitDiscards`**: Outbound drops (often downstream stall, VL15 congestion, or credit timeout).
- **`PortXmitWait`**: Backpressure ticks — port had packets queued but lacked credits to transmit. Useful for spotting **congestion / incast / PFC-analog head-of-line blocking** inside credit-based IB flows.
- **`VL15Dropped`**: Dropped subnet management packets — severe warning that SM sweeps or SA queries may time out.

### 5.5 Management-Plane Reachability Probe (`ibping`)

`ibping` verifies management-plane (MAD) connectivity across the fabric without needing IPoIB or RDMA Queue Pair setup. Run the responder on the target node and the client from the source node.

**`[Verified]` `ibping` server and client syntax:**

```bash
# Terminal A (target node responder - runs in foreground)
ibping -S -C <hca-id> -P 1

# Terminal B (source node probe using destination LID)
ibping -C <hca-id> -P 1 -L <dst-lid> -c 4
```

**`[Illustrative]` Healthy `ibping` output:**

```text
Pong from <target-host> (Lid <dst-lid>): time <rtt-ms> ms
--- <target-host> (Lid <dst-lid>) ibping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 4000 ms
```

> **Note**: `ibping` includes userspace MAD daemon scheduling latency; use `perftest` (`ib_write_lat`, `ib_send_lat`, `ib_write_bw`) for true RDMA data-plane latency and bandwidth validation.

---

## 6. Common Failure Scenarios & Remediation Playbook

| # | Scenario | Observable Symptom | Root Cause | Diagnostic Check | Remediation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Port Stuck in `Initializing` (vs. `Active`)** | `Physical state: LinkUp`, `State: Initializing`, `Base lid: 65535`, `SM lid: 0`. | Physical link trained, but no SM has discovered/armed the port yet. | `ibstat <hca-id>`, `show ib sm`, `ibdiagnet` SM check. | Enable SM on switch or verify UFM/OpenSM service health; verify no broken uplink isolates the node from the Master SM. |
| **2** | **Missing or Hung Master SM** | Existing hosts still show `ACTIVE / LINK_UP`, but new nodes never initialize and `sminfo` times out. | Cached `Base lid` / `SM lid` masks a stopped SM process or crashed management CPU. | `sminfo -C <hca-id> -P 1` (timeout on cached SM LID). | Restore primary SM / verify HA failover (`sm_priority` and `polling_retry_number`); check VL15 drop counters. |
| **3** | **Cable / Optical Transceiver & FEC Errors** | Intermittent job hangs, slow collective tail latency, rising `SymbolErrorCounter`, degraded `Pre-FEC BER`. | Dirty fiber end-face, bent cable, failing laser/CDR, or loose QSFP latch. | `ibdiagnet --get_cable_info`, `perfquery -x <lid> <port>`, `iblinkinfo` (check for `1X`/`2X`). | Clean optical ferrules with approved swabs, reseat transceiver, replace marginal cable, and isolate port if `Post-FEC` errors > 0. |
| **4** | **LID / GUID Drift or Duplicate GUID** | Host unreachable by historical scripts; `ibdiagnet` reports duplicate GUIDs; LFT points to unexpected node. | HCA swap/RMA changes Port GUID; SM reassigns LIDs after fabric rebuild or unmanaged `guid2lid` reset. | `ibhosts`, `ibswitches`, `saquery --node-records`, `ibroute`. | Always track inventory by **GUID** (not transient LID), persist `guid2lid` on OpenSM/UFM, and remove duplicate spoofed/cloned VM GUIDs. |
| **5** | **PKey Partition Isolation** | RDMA QP setup fails (e.g., error status 12 / connection rejected) despite clean `ibping` and `ibtracert`. | Both endpoints hold **Limited** membership (MSB = 0) in the same PKey (e.g., `0x1666`), or belong to different PKeys. | Inspect `/sys/class/infiniband/<hca>/ports/1/pkeys/*` and UFM/OpenSM `partitions.conf`. | Ensure communicating peers are **Full ↔ Full** (MSB = 1, e.g., `0x9666`) or **Full ↔ Limited**; apply via UFM or `SIGHUP` to OpenSM. |
| **6** | **RDMA MTU Mismatch** | `ibping` succeeds, control plane looks healthy, but large RDMA writes stall or drop. | One port or switch interface along the path is capped at `2048` (or lower) while peers negotiate `4096`. | `ibv_devinfo -d <hca-id>` (`active_mtu` vs `max_mtu`), `show interfaces ib X/Y`, `ibdiagnet`. | Standardize all IB switch ports and HCAs to `4096` (MTU code `5`) and confirm end-to-end `active_mtu` matches. |
| **7** | **Link Flapping & Port Downed Events** | `LinkDownedCounter` increments repeatedly; OpenSM constantly re-sweeps fabric and stalls jobs. | Marginal optics, unstable power/thermal event on transceiver, or buggy firmware/auto-neg loop. | `perfquery -x`, switch logs, `ibdiagnet2.cables` (temperature/voltage/RX power). | Quarantine/disable flapping port to stabilize the SM sweep loop first; then check cooling, swap optics/cable, and re-enable for burn-in. |
| **8** | **Firmware Version (`fw_ver`) Mismatch** | Inconsistent Adaptive Routing/SHARP behavior, missing capabilities, or unexplained link-training instability on specific racks. | Mixed ConnectX or switch ASIC firmware levels after partial RMA or incomplete rolling upgrades. | `ibstat <hca-id>`, `ibv_devinfo`, `ibdiagnet` FW report. | Align cluster to the validated DOCA-OFED/MLNX-OS/NVOS firmware matrix during maintenance windows. |
| **9** | **Socket Direct Single-PCIe Harness Bottleneck** | IB port reports full 100G/200G `Active / LinkUp`, UFM raises `PCI Width/Speed Degradation`, throughput caps at ~50–60% of line rate. | Auxiliary PCIe x8 harness on a Socket Direct adapter is disconnected or seated in a degraded slot. | `lspci -vv` (check `LnkSta` width/speed per PCIe function), UFM PCIe health alarms. | Seat both main and auxiliary PCIe cards into matched NUMA-local x8/x16 slots and verify both links train to expected Gen/width. |

---

## 7. Design Trade-Offs

| Decision | Option A | Option B | Engineering Guidance |
| :--- | :--- | :--- | :--- |
| **SM Placement** | Switch-embedded SM (MLNX-OS) | Dedicated UFM / OpenSM server | Use embedded SM only for tiny pods or lab bring-up. Production AI clusters require dedicated redundant UFM/OpenSM nodes for routing performance, telemetry, REST automation, and SHARP AM HA. |
| **Static LFT vs. Adaptive Routing (AR)** | Static LFT (`minhop` / `ftree`) | Dynamic Adaptive Routing (AR) | Static LFTs give predictable path tracing (`ibtracert` matches exact data path) and zero out-of-order packets. AR maximizes bisection utilization on congested AI training fabrics (Quantum series+) when supported by HCAs/NCCL. |
| **Diagnostic Scope** | Local reads (`ibstat`, `rdma link`) | Full fabric walks (`iblinkinfo`, `ibnetdiscover`) | Local reads send zero fabric traffic and scale infinitely. Reserve full SMP walks and `ibdiagnet` sweeps for bring-up, maintenance, or targeted fault windows; use UFM telemetry for continuous 24/7 monitoring. |
| **Managed vs. Unmanaged Leaf Switches** | Externally managed (`base port 0`) | Locally managed (`enhanced port 0`, MLNX-OS/NVOS) | Externally managed leaves reduce unit cost and OS upgrade surface but require an active SM/UFM for all configuration and monitoring. Managed switches allow independent OOB SSH diagnostics when the IB fabric is fractured. |

---

## 8. Progressive Interview Questions & Answers

### Q1 (Junior): Why can an InfiniBand host show `Physical state: LinkUp` while remaining unusable (`State: Initializing`)?
**Answer**: `LinkUp` confirms physical-layer electrical/optical signaling and lane training are complete. Moving the logical port state from `Initializing` to `Active` requires an active **Subnet Manager (SM)** to discover the port via SMPs, assign a valid 16-bit **LID** (replacing the unassigned placeholder `65535` / `0xffff`), program switch LFTs, and transition the port to `Armed` and then `Active`.

### Q2 (Junior–Mid): What is the practical difference between `mgmt0`, front-panel IB ports, and internal `port 0` on an IB switch?
**Answer**: `mgmt0` is an out-of-band Ethernet IP interface for SSH, NTP, and switch management. Front-panel IB ports carry RDMA data (VL0–VL14) and control traffic (VL15). Internal logical `port 0` terminates IB management packets addressed to the switch itself — `base port 0` handles subnet management only on externally managed switches, while `enhanced port 0` adds host-like send/receive capability so switch-resident software (like an embedded SM) can communicate over the fabric.

### Q3 (Mid): During an outage, `rdma link show` on compute nodes still reports `ACTIVE / LINK_UP` and `sm_lid 1`. Does that prove the Subnet Manager is healthy?
**Answer**: No. HCA ports **cache** their last assigned LID and `SM lid` even if the Master SM dies or is disabled. You must actively probe the SM with `sminfo -C <hca-id> -P 1` (or `saquery`) and verify a live `SMINFO_MASTER` response rather than relying on local cached link state.

### Q4 (Mid–Senior): Why does `ibdiagnet` track both Pre-FEC (Raw) BER and Post-FEC (Effective) BER, and which one triggers a proactive cable swap?
**Answer**: Pre-FEC BER measures raw bit flips arriving *before* Reed-Solomon error correction; Post-FEC BER measures uncorrectable residual errors *after* decoding. Rising Pre-FEC BER (e.g., creeping toward `1E-6` / `1E-5`) acts as an early warning of dirty optics or degrading transceivers while FEC is still hiding errors from applications. Post-FEC errors > 0 mean actual frame corruption/loss is occurring and require immediate replacement/isolation.

### Q5 (Senior): Why can running `ibswitches` repeatedly in a Cron script hurt a 4,000-GPU InfiniBand cluster?
**Answer**: `ibswitches` and `ibhosts` do not query a central cache — they execute a full hop-by-hop `ibnetdiscover` walk across the fabric, sending SMP queries to every reachable switch and HCA Subnet Management Agent (SMA), and only filter the printed output afterward. Frequent polling adds unnecessary VL15 management traffic and CPU load to the fabric; production monitoring should query UFM telemetry/REST APIs or Prometheus exporters instead.

### Q6 (Staff / Principal): Two hosts pass `ibping` and `ibtracert`, yet an NCCL/RDMA application fails connection setup immediately. Walk through the top three causes you check first.
**Answer**:
1. **PKey Partition Isolation**: Verify `/sys/class/infiniband/<hca>/ports/1/pkeys/*` on both nodes — two **Limited** members (MSB = 0) cannot communicate even in the same partition ID.
2. **Active RDMA MTU Mismatch**: Check `ibv_devinfo -d <hca-id>` for `active_mtu` (e.g., `4096`) and confirm no transit switch port is capped lower.
3. **Host-Side / Upper-Layer Transport Issues**: Check `fw_ver` parity, `gid_index`/subnet prefix consistency, `PortXmitDiscards`/`LinkDownedCounter` deltas via `perfquery -x`, and PCIe link width/speed (`lspci -vv`) to rule out Socket Direct single-harness bottlenecks.

---

## 9. Official References

- **InfiniBand Trade Association (IBTA)**: *InfiniBand Architecture Specification Volume 1 & 2* (Switch `port 0`, SMP/SMA, LFT forwarding, PKey partitioning, VL15).
  - https://www.infinibandta.org/ibta-specifications-download/
- **NVIDIA Networking Documentation — MLNX-OS & NVOS/NVUE**: Switch bring-up, `show ib sm`, interface management, and Quantum-X800 platform guides.
  - https://docs.nvidia.com/networking/
- **NVIDIA DOCA-OFED / `ibdiagnet` User Manual**: Cable/DOM telemetry (`--get_cable_info`), Pre-FEC/Post-FEC BER thresholds, and fabric validation.
  - https://docs.nvidia.com/networking/display/ofedv24100700/ibdiagnet
- **`linux-rdma/rdma-core` & `infiniband-diags` Upstream**: `ibstat`, `iblinkinfo`, `ibnetdiscover`, `sminfo`, `saquery`, `ibroute`, `ibtracert`, `perfquery`, and `ibping`.
  - https://github.com/linux-rdma/rdma-core
- **`linux-rdma/perftest` Upstream**: RDMA data-plane latency and bandwidth benchmarking (`ib_send_lat`, `ib_write_bw`, etc.).
  - https://github.com/linux-rdma/perftest
- **Related Internal Guide**: [opensm-and-ufm-operations.md](./opensm-and-ufm-operations.md) — OpenSM HA, SHARP Aggregation Manager, PKey lifecycle, and UFM Enterprise telemetry.
