# RoCEv2 Architecture and Lossless Ethernet

> **Evidence Labels**: Protocol specifications are sourced from public standards (IBTA Annex A17, RFC 3168, IEEE 802.1Qbb, DCQCN). CLI inspection syntax marked **`[Verified]`** reflects standard public tool interfaces (`DOCA-OFED` / `rdma-core` / `iproute2` / Cumulus Linux 5.x NVUE). Configuration blocks and placeholder values are **`[Illustrative — Verify Against Target Switch/DOCA-OFED Version]`**. No synthetic or proprietary benchmark measurements are reported.

## 1. Overview

**RoCEv2 (RDMA over Converged Ethernet version 2)** brings Remote Direct Memory Access (RDMA) to routable Layer-3 Ethernet fabrics by encapsulating InfiniBand transport headers inside IPv4/IPv6 and UDP (destination port **`4791`**). Combined with **Lossless Ethernet** mechanisms — **PFC (IEEE 802.1Qbb)**, **ECN (RFC 3168)**, and **DCQCN** — RoCEv2 enables the low-latency, high-throughput east-west communication required by distributed AI training clusters (e.g., NCCL collectives) and NVMe-oF storage.

## 2. Problem Statement

Traditional TCP/IP stacks incur high CPU overhead, multiple memory copies, context switches, and software-driven interrupt latency. In synchronous distributed AI training:
- Hundreds or thousands of GPUs run collective operations (`AllReduce`, `AllGather`, `AlltoAll`) at the end of every step.
- Synchronized bursts create **many-to-one incast** congestion inside leaf/spine switch buffers.
- Because classic RDMA Reliable Connection (`RC`) transport often uses **Go-Back-N retransmission**, even a small packet-drop rate collapses effective throughput across the entire job — stalling every GPU waiting for the slowest rank.

## 3. Technical Background

RDMA addresses TCP/IP bottlenecks via three pillars:
1. **Kernel Bypass**: Applications submit work requests directly to the RNIC via RDMA Verbs, bypassing the OS kernel network stack. (Control-plane setup—creating Protection Domains, Queue Pairs, and registering Memory Regions—still involves the kernel, and receiver-side completion polling/wakeup still uses some CPU.)
2. **Zero-Copy**: The RNIC reads/writes directly to registered host memory (or GPU HBM with **GPUDirect RDMA**) without intermediate user-to-kernel buffer copies.
3. **Hardware Offload**: Transport reliability, packetization, and integrity checking (`ICRC`) run in RNIC silicon.

*(Packaging note: NVIDIA has transitioned from standalone `MLNX_OFED` to **`DOCA-OFED`** profiles under `DOCA-Host`, providing the `mlx5` driver, Verbs libraries, and tools such as `mlnx_qos`, `mlxlink`, `ibv_devinfo`, and `perftest`.)*

### 3.1 One-Sided vs. Two-Sided Operations & Completion Semantics

| Operation | Category | Remote App Participation | Remote App Notification | Primary Use Case |
| :--- | :--- | :---: | :---: | :--- |
| **`Send / Receive`** | Two-sided | Required (pre-posted `RQ` buffer) | **Yes** | Control messages, notifications, small metadata |
| **`RDMA Write`** | One-sided | None during transfer | **No** (standard Write) | Bulk gradient/tensor pushes, storage writes |
| **`RDMA Read`** | One-sided | None during transfer | **No** | Bulk pulls when initiator drives scheduling |

For a standard Reliable Connection (`RC`) **`RDMA Write`**, the RNIC sends an automatic transport-layer `RC ACK` back to the initiator so the initiator writes a `CQE` into its local `CQ`. That **transfer completion does not notify the remote application**—if the peer must act on the new data, the sender issues a separate notification (e.g., a small `Send` or out-of-band message) *after* confirming its own `CQE`.

### 3.2 Four-Layer Host NIC Identity Mapping

Before troubleshooting RoCEv2, resolve all four names of the same adapter on each host:

| Layer | Object | Example (`[Illustrative]`) | Why It Matters |
| :--- | :--- | :--- | :--- |
| **1. Physical / PCIe** | PCIe BDF & device ID | `0000:03:00.0` (`mlx5` vendor/device) | Hardware model, NUMA affinity, `mlxconfig` target |
| **2. Linux Netdev** | Ethernet interface | `eth_roce0` (`MTU 9000`) | IP/MAC, `mlnx_qos`, `ethtool -S`, `lldptool` |
| **3. RDMA Device/Port** | HCA & port number | `mlx5_0/1` (`ACTIVE` / `LINK_UP`) | `perftest -d/-i`, `NCCL_IB_HCA`, `cma_roce_tos` |
| **4. GID Layer** | RoCEv2 GID table entry | `GID[3]` (`::ffff:<ipv4>`, RoCE v2) | Endpoint addressing (RoCEv2 sets IB `LID = 0`) |

| Transport | Underlying Network | Encapsulation | Routable (L3) | ECMP Support | Key Trade-Off |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **InfiniBand** | Native IB fabric | `LRH` (+ `GRH`) + IB Transport | Subnet/Router | Native AR | Lowest latency & credit-based lossless, higher cost/proprietary ecosystem |
| **iWARP** | Ethernet (TCP) | Eth + IP + TCP + MPA/DDP/RDMAP | Yes | Yes | Works over lossy Ethernet, higher latency/complexity from TCP |
| **RoCEv1** | Ethernet (L2) | Eth (`0x8915`) + `GRH` + IB Transport | **No** | **No** | Confined to a single VLAN/L2 domain |
| **RoCEv2** | Ethernet (L3) | Eth + IP + **UDP `4791`** + IB Transport | **Yes** | **Yes** | Industry-standard AI Ethernet; requires lossless tuning |

## 4. Architecture

### 4.1 RoCEv2 Packet Encapsulation Stack

```mermaid
flowchart LR
    ETH["Ethernet<br/>MAC / EtherType<br/>(optional 802.1Q PCP)"]
    IP["IPv4 / IPv6<br/>Src/Dst IP<br/>DSCP | ECN (2-bit)"]
    UDP["UDP<br/>Src: Entropy (QP)<br/>Dst: 4791"]
    BTH["IB BTH (12B)<br/>Opcode | PKey<br/>DestQP | PSN"]
    EXT["Ext Header<br/>e.g. RETH (Write)<br/>VAddr | RKey | Len"]
    PAY["RDMA Payload"]
    ICRC["ICRC (4B)<br/>End-to-End"]
    FCS["FCS (4B)<br/>Link-Level"]

    ETH --> IP --> UDP --> BTH --> EXT --> PAY --> ICRC --> FCS
```

*(Note: IP replaces InfiniBand's GRH in RoCEv2 — there is no GRH inside the RoCEv2 UDP payload. `Send` operations omit RETH. The outer IP/UDP headers serve the switch fabric for forwarding, QoS, and ECMP; the inner BTH/RETH headers serve the RNIC for QP dispatch and memory placement.)*

### 4.2 End-to-End Lossless Ethernet Closed Loop (ECN + CNP + DCQCN + PFC)

```mermaid
sequenceDiagram
    participant TX as Sender RNIC<br/>(DCQCN RP)
    participant SW as Ethernet Switch<br/>(ECN + PFC Queue)
    participant RX as Receiver RNIC<br/>(DCQCN NP)

    TX->>SW: RoCEv2 data (UDP 4791, DSCP 26 / TC 3)
    Note over SW: Queue crosses Kmin..Kmax (below PFC!)
    SW->>RX: Marks IP ECN = CE (11) (does NOT drop)
    RX->>SW: Generates CNP (Opcode 0x81, UDP 4791)
    SW->>TX: Forwards CNP
    Note over TX: DCQCN reduces injection rate (alpha factor)
    Note over SW: If microburst still hits PFC XOFF threshold:
    SW-->>TX: Sends hop-by-hop PFC PAUSE (802.1Qbb) for TC 3
    Note over TX: Pauses TC 3 only; resumes on XON / timeout
```

### 4.3 Reference Three-Queue Traffic Isolation (`[Illustrative]`)

| Traffic Type | Typical IP Marking | Switch Priority → Queue | Scheduling | ECN / PFC Policy |
| :--- | :--- | :--- | :--- | :--- |
| **RoCEv2 Data** | `DSCP 26`, `ECT(0)` (`ToS 106`) | `P3 → TC 3` | `ETS` / `DWRR` | **ECN enabled** (`RED` disabled); **PFC enabled** on `P3` |
| **CNP Feedback** | `DSCP 48` | `P6 → TC 6` | **`strict-priority`** | **PFC disabled** on `P6` (never pause congestion feedback) |
| **Ordinary IP / UDP** | `DSCP 0`, `Not-ECT` (`ToS 0`) | `P0 → TC 0` | `ETS` / `DWRR` | Lossy queue; drops allowed on overload; **PFC disabled** |

> **Bit Layout Note (`ToS 106`)**: The IPv4/IPv6 Traffic Class byte packs a 6-bit **DSCP** (`011010` = `26`) plus a 2-bit **ECN** field (`10` = `ECT(0)`). During congestion, a switch flips only the lower 2 bits to `11` (`CE`), leaving `DSCP 26` untouched. Packets carrying `00` (`Not-ECT`) are **never** marked `CE`—even if ECN is enabled on their egress queue.

## 5. How It Works

- **UDP Destination Port `4791`**: Assigned by IANA for RoCEv2. Source port is typically hashed from the QP/connection tuple so ECMP can spread flows while keeping packets of a single QP ordered.
- **DSCP → Traffic Class Mapping**: Hosts mark RoCEv2 traffic with a dedicated DSCP (commonly `26` / `AF31` or `48` / `CS6` depending on design). Switches map that DSCP to a dedicated lossless traffic class (e.g., `TC 3`), isolating it from lossy TCP/management queues.
- **ECN (RFC 3168) — Primary Proactive Control**: When the switch **egress** queue exceeds `Kmin`, it probabilistically marks the IP header ECN bits to `11` (`CE`). At `Kmax`, 100% of packets are marked.
- **CNP (Opcode `0x81`)**: On receiving a `CE`-marked RoCEv2 packet, the **receiver RNIC** (not the switch) sends a Congestion Notification Packet back to the sender's QP.
- **DCQCN Rate Control**: The sender (*Reaction Point*) decreases rate using congestion parameter `α` when CNPs arrive, and gradually recovers rate when CNP-free intervals elapse.
- **PFC (IEEE 802.1Qbb) — Last-Resort Safety Net**: Operates **hop-by-hop** on the **ingress** buffer pool. If a burst grows past the PFC `XOFF` threshold despite ECN, the switch sends a PFC PAUSE frame upstream for that priority only. Reserved **Headroom** above `XOFF` absorbs frames already in flight on the wire; on Cumulus Linux 5.x Spectrum platforms, setting `cable-length` lets the NOS compute `port-buffer`, `XOFF`, and `XON` automatically.
- **ECN / RED Separation & Hardware Rounding**: Keep `RED` random dropping **disabled** on lossless RoCE queues. Note that ASICs quantize byte thresholds into internal cell/page units, so operational readback values often round slightly above the configured byte target.
- **Golden Rule of Thresholds**: **ECN `Kmin`/`Kmax` MUST sit below the PFC `XOFF` threshold** so endpoints slow down *before* hop-by-hop pausing triggers HOL blocking.
- **GPUDirect RDMA vs. Host-Memory Staging**: Using RoCEv2 with NCCL does **not** automatically guarantee GPUDirect RDMA is active. Without matching GPU/NIC/driver/PCIe topology support (and `nvidia_peermem` or `dma-buf`), tensors stage through pinned host memory on both ends before traversing the RDMA network.
- **Control Plane vs. Data Plane**: Tools such as `perftest` exchange QP numbers, initial `PSN`, `RKey`, `VAddr`, and `GID` over an out-of-band TCP port (default `18515`) while RDMA data traverses `UDP 4791`. In distributed AI training, frameworks (PyTorch/MPI) distribute dynamic rendezvous info for `rank 0`.

## 6. Configuration Examples

> **`[Illustrative — Verify Against Target Switch/DOCA-OFED Version]`**: Placeholder interface names, HCA names, and cable lengths must be adapted to your platform.

### 6.1 NVIDIA Cumulus Linux 5.x (NVUE RoCE Lossless Profile)
```shell
# Enable Cumulus lossless RoCE template (maps DSCP/TC, PFC, ECN, buffer pools)
nv set qos roce state enabled
nv set qos roce mode lossless

# Specify lossless priority and longest link cable length (NOS computes buffer/XOFF/XON)
nv set qos pfc default-global switch-priority 3
nv set qos pfc default-global cable-length 3
nv config apply -y
```
*(Exact NVUE syntax and default thresholds vary by Cumulus Linux 5.x minor release and Spectrum ASIC platform — verify with `nv config diff` before applying and consult official NVIDIA Cumulus Linux 5.x documentation.)*

### 6.2 Linux Host / NVIDIA ConnectX (`mlnx_qos`, `cma_roce_tos` & DCBX)
```bash
# Confirm RDMA device <-> netdev mapping and active RoCEv2 mode
ibdev2netdev
rdma link show
cma_roce_mode -d <hca_name> -p 1 -m 2     # 2 = RoCEv2
cma_roce_tos  -d <hca_name> -p 1 -t 106   # Default ToS 106 = DSCP 26 + ECT(0) for RDMA CM (-R)

# Set MTU 9000 and OS-controlled DSCP-based QoS (matches P3 lossless, P6 strict CNP)
ip link set dev <roce_iface> mtu 9000
mlnx_qos -i <roce_iface> --dcbx=os
mlnx_qos -i <roce_iface> --dscp2prio=flush
mlnx_qos -i <roce_iface> --dscp2prio=set,26,3
mlnx_qos -i <roce_iface> --dscp2prio=set,48,6
mlnx_qos -i <roce_iface> --trust=dscp
mlnx_qos -i <roce_iface> --prio_tc=0,0,0,3,0,0,6,0 --tsa=ets,ets,ets,ets,ets,ets,strict,ets --tcbw=50,0,0,50,0,0,0,0
mlnx_qos -i <roce_iface> --pfc=0,0,0,1,0,0,0,0
```
*(In automated fabrics, switches advertise PFC/ETS/APP via IEEE **DCBX** over LLDP, and hosts run `lldpad` with `willing=yes` via `lldptool` to adopt peer parameters—while keeping DSCP trust mapping, `cma_roce_tos`, `MTU`, and DCQCN `RP`/`NP` locally configured.)*

## 7. Verification Commands

All commands below are **`[Verified]`** standard CLI interfaces; replace `<placeholders>` with your host/switch identifiers.

| Layer | Command (`[Verified]`) | What to Verify |
| :--- | :--- | :--- |
| Switch RoCE Profile | `nv show qos roce` | `state enabled`, `mode lossless`, priority/DSCP/ETS/pool mapping |
| Switch PFC / ECN | `nv show interface <swp> qos pfc` / `nv -o json show interface <swp> qos congestion-control` | `cable-length`, `XOFF`/`XON`, `ecn: enable`, `red: disable`, rounded byte thresholds |
| Host RDMA & GID | `ibstat`, `ibv_devinfo`, `rdma link show`, `ibdev2netdev` | Link `ACTIVE` / `LINK_UP`, RoCEv2 IPv4 GID index, RDMA MTU |
| Host QoS & ToS | `mlnx_qos -i <iface>`, `cma_roce_tos -d <hca> -p 1` | `trust: dscp`, `DSCP 26→P3`, `DSCP 48→P6`, PFC on `P3` only, default ToS `106` |
| DCBX Peer TLVs | `lldptool -t -n -i <iface> -V PFC` (also `ETS-CFG`, `APP`) | Switch advertises `UDP 4791→P3`, expected PFC/ETS policy |
| Jumbo Frame Path | `ping -c 2 -W 1 -M do -s 8972 <dst_ip>` | `0%` packet loss (9000-byte unfragmented IP packet end-to-end) |
| NIC Counters | `ethtool -S <iface> \| grep -iE 'pfc\|ecn\|cnp\|drop\|crc\|pause\|out_of_buffer'` | Zero `rx_crc_errors`, zero `rx_out_of_buffer`, ECN/CNP deltas match under load |
| Packet Capture | `tcpdump -i <iface> udp port 4791 -c 20` | Dst port `4791`, DSCP `26`, IP ECN (`CE`), BTH Opcode `0x0a` / CNP `0x81` |
| Micro-benchmark | `ib_write_bw -d <hca> -i 1 -x <gid_idx> -R -q 16 --report_gbits` | Bandwidth near line rate across multiple QPs (`-R` uses RDMA CM default ToS) |
| Latency | `ib_read_lat -d <hca>` / `ib_send_lat -d <hca> -R` | Baseline `t_avg` and tail latency (`P99`) stability |

## 8. Common Failure Scenarios

1. **PFC Deadlock**: Circular dependency of switches pausing each other causes throughput to drop to zero. Mitigate with loop-free Clos design, ECN proactive control, and **PFC watchdog**.
2. **PFC Pause Storm**: A faulty RNIC continuously emits PAUSE frames, propagating backpressure up the leaf-spine tree and stalling healthy jobs. Isolate by walking `PFC tx/rx` counters hop-by-hop toward the source port.
3. **ECN Threshold Misconfiguration**: `Kmin` set *above* PFC causes constant pausing and HOL blocking; `Kmin` set *too low* over-throttles healthy bandwidth.
4. **DSCP-to-TC Mismatch / Missing `ECT`**: Host marks DSCP `26` (or forgets to set `ToS 106` so traffic sends `DSCP 0` / `Not-ECT`), landing RoCE silently in the lossy best-effort queue (`TC 0`) without ECN marking or PFC protection.
5. **CNP Starvation or Accidental Pausing**: If CNPs (`DSCP 48`) are placed in a congested best-effort queue or have PFC enabled, congestion feedback stalls and senders fail to slow down.
6. **MTU Mismatch / Fragmentation**: Host sends 4 KB RDMA payloads across a `1500`-MTU link, causing severe drop/retransmission penalties.
7. **ECMP Hash Polarization**: Because UDP Dst port is fixed at `4791`, elephant flows collide onto one uplink unless NICs vary UDP Src port per QP or switches deploy Adaptive Routing / packet spraying.

## 9. Troubleshooting Methodology

1. **Confirm & Scope**: Reproduce with `perftest` (`ib_write_bw` / `ib_read_lat`) and compare against NCCL `all_reduce_perf`. Separate single-node vs. fabric-wide issues.
2. **Check L1 / Optics**: Inspect CRC errors, link flaps, and optical DOM power levels (`mlxlink` / `ethtool -m`).
3. **Check Lossless Counters**: Inspect `PFC tx/rx`, `ECN marked`, `CNP sent/received`, and buffer drops across both endpoints and transit switches.
4. **Packet Capture**: Capture `udp port 4791` (and separate management TCP control ports like `perftest`'s `18515`) to verify DSCP, ECN `CE`, PSN sequence gaps, and CNP Opcode `0x81`.
5. **One Variable at a Time**: Never change ECN, PFC, and MTU simultaneously; re-run baseline tests after each isolated change.

## 10. Design Trade-Offs

| Approach | Strength | Weakness | Best Fit |
| :--- | :--- | :--- | :--- |
| **Lossless RoCEv2 (PFC+ECN+DCQCN)** | Near-IB performance on standard Ethernet; multi-tenant capable | Operational tuning complexity; PFC deadlock/storm risk | Large AI training & cloud GPU fabrics |
| **Lossy RoCE (LRO)** | No PFC headaches | Go-Back-N collapse under severe incast | Small, lightly loaded clusters with tolerant hardware |
| **InfiniBand** | Native credit-based lossless, lowest tail latency, UFM | Higher CapEx, single-vendor ecosystem | HPC & turnkey NVIDIA AI superclusters |
| **Ultra Ethernet (UEC)** | Designed for Link-Local Retry (LLR), packet spraying, modern congestion control | Emerging ecosystem / newer silicon | Next-generation 800G/1.6T AI Ethernet fabrics |

**Topology & Feature Note**: Large AI Ethernet fabrics typically pair **two-tier Clos** topologies (`1:1` non-oversubscribed for training) with **Rail optimization** (connecting same-numbered GPU NICs to the same leaf so intra-rail DP/PP collectives avoid the spine). Modern enhanced platforms (e.g., Spectrum-X) add **per-packet Adaptive Routing** with **Direct Data Placement (DDP)** for out-of-order tolerance and **Packet Trimming** (retaining headers while discarding payload under severe buffer pressure to accelerate retransmission).

## 11. Interview Questions and Answers

1. **Why does RoCEv2 use UDP port `4791` instead of EtherType `0x8915`?**  
   RoCEv1 (`0x8915`) is Layer-2 only and cannot traverse routers or use IP ECMP. RoCEv2 encapsulates IB transport in IP/UDP (`4791`), enabling Layer-3 Clos scaling and ECMP.  
   *Follow-up*: How does the RNIC help ECMP distribute multiple QPs? (Unique UDP source port per QP.)

2. **Who sets the ECN `CE` mark vs. who generates the `CNP`?**  
   The **switch** sets IP header ECN `CE` (`11`) on egress queue congestion; the **receiver RNIC** generates the `CNP` (Opcode `0x81`) back to the sender.  
   *Follow-up*: What happens if the switch drops CNP packets under congestion? (Sender never slows down — put CNPs in a high-priority queue!)

3. **Why must ECN `Kmin/Kmax` sit below the PFC `XOFF` threshold?**  
   So DCQCN smoothly throttles senders *before* hop-by-hop PFC pausing activates, avoiding HOL blocking and pause storms.

4. **Why is PFC called a double-edged sword?**  
   It prevents buffer-overflow drops locally, but hop-by-hop backpressure can trigger HOL blocking, deadlocks, and pause storms across the fabric.

5. **What is the difference between `ICRC` and `FCS`?**  
   `FCS` protects a single Ethernet hop and is rewritten at every switch; `ICRC` is end-to-end across IP/UDP/IB headers and payload, masking mutable transit fields (like TTL and ECN).

6. **What does `tcp.port == 18515` carry when running `perftest`?**  
   Out-of-band TCP control-plane setup (version negotiation, QP numbers, PSN, RKey, VAddr, GID), while actual RDMA data travels on `udp.port == 4791`.

7. **How do you tell whether slow NCCL training is caused by the network or the GPU/application?**  
   Run `ib_write_bw` / `ib_read_lat` first. If `perftest` hits line rate with zero drops/low PFC while NCCL is slow, investigate NCCL topology awareness, PCIe/NVLink affinity, or GPU stragglers.

8. **What happens if TCP traffic shares the same lossless queue as RoCEv2?**  
   TCP reacts to congestion differently than DCQCN and can fill the lossless buffer pool, triggering spurious PFC pauses that degrade RDMA training jobs.

9. **What is a PFC watchdog?**  
   A switch safeguard that monitors how long a queue stays paused; if it exceeds a threshold, the switch temporarily drops packets or disables PFC on that queue to break deadlocks.

10. **How does Ultra Ethernet (UEC) aim to improve upon RoCEv2?**  
    Through Link-Local Retry (LLR), native packet spraying / out-of-order tolerance, and fine-grained telemetry-driven congestion control instead of relying solely on PFC/ECN.

11. **Why does `ToS 106` matter in RoCEv2, and why won't a `Not-ECT` packet be marked `CE`?**  
    `106` in binary is `011010_10`: upper 6 bits `011010` = `DSCP 26` (maps to the lossless queue) and lower 2 bits `10` = `ECT(0)` (signals ECN capability). Per RFC 3168, a switch only sets `CE` (`11`) when **both** egress-queue ECN is enabled **and** the packet carries `ECT(0)`/`ECT(1)`; `Not-ECT` (`00`) packets are never marked.

12. **For a one-sided `RDMA Write`, does a local `CQE` mean the remote application has processed the data?**  
    No. A local `CQE` confirms only that the remote RNIC validated `RKey`/range/permissions, wrote the bytes into the registered `MR`, and returned an `RC ACK`. The remote application is not notified unless the sender issues a separate business-level notification afterward.

## 12. References

- IBTA InfiniBand Architecture Specification — **Annex A17 (RoCEv2)**
- IETF **RFC 3168** — *The Addition of Explicit Congestion Notification (ECN) to IP*
- **IEEE 802.1Qbb** — *Priority-based Flow Control (PFC)*
- Zhu et al., **SIGCOMM 2015** — *Congestion Control for Large-Scale RDMA Deployments (DCQCN)*
- **NVIDIA Cumulus Linux 5.x Documentation** — *RoCE / Lossless Ethernet Configuration*
- **NVIDIA `DOCA-OFED` (formerly `MLNX_OFED`) & `perftest` Documentation**
