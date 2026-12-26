# InfiniBand Architecture Fundamentals

> **Evidence Labels**: Conceptual synthesis grounded in IBTA InfiniBand Architecture specification concepts.

## 1. Overview

**InfiniBand (IB)** is a purpose-built, high-speed, ultra-low-latency interconnect engineered specifically for HPC and large-scale AI supercomputers. Unlike Ethernet, IB implements **native RDMA**, **credit-based lossless flow control**, and **centralized subnet management** from the ground up.

## 2. Problem Statement

General-purpose Ethernet evolved for best-effort packet delivery, requiring layered add-ons (PFC, ECN, DCQCN) to run lossless RDMA. InfiniBand was designed from day one to avoid packet drops due to buffer overflow and minimize switch traversal latency.

## 3. Technical Background

| Concept | InfiniBand Equivalent | Ethernet / RoCEv2 Equivalent |
| :--- | :--- | :--- |
| Subnet-local address | **LID** (16-bit, assigned by SM) | MAC / IP |
| Global / cross-subnet address | **GID** (128-bit) | IPv6 / IPv4 |
| Flow control | **Credit-based** (per-VL, hop-by-hop) | PFC (`802.1Qbb`) + ECN/DCQCN |
| Control plane | Centralized **Subnet Manager (SM)** | Distributed **eBGP Unnumbered / EVPN** |
| Link CRC / End-to-end CRC | **VCRC** / **ICRC** | **FCS** / **ICRC** |
| Speed generations | HDR 200G → **NDR 400G** → **XDR 800G** | 200G → 400G → 800G |

## 4. Architecture

```mermaid
flowchart TB
    SM["Subnet Manager (OpenSM / UFM)<br/>Computes LFT routing & assigns LIDs"]
    SW["IB Switch Fabric<br/>(LRH/DLID forwarding + Credit-Based Flow Control)"]
    H1["HCA (ConnectX IB Mode)"]
    H2["HCA (ConnectX IB Mode)"]
    SM -.->|"SMP config"| SW & H1 & H2
    H1 <-->|"Credits + Data (VCRC/ICRC)"| SW
    SW <-->|"Credits + Data (VCRC/ICRC)"| H2
```

## 5. How It Works

- **Credit-Based Flow Control**: Before transmitting a packet, a sender **must hold a buffer credit** granted by the downstream switch's Virtual Lane (VL). No credit → no send → **zero buffer-overflow drops by construction**, without pause frames!
- **Subnet Manager (SM)**: Discovers the physical topology, assigns 16-bit **LIDs**, calculates loop-free Linear Forwarding Tables (**LFTs**), configures **Adaptive Routing**, and distributes **PKey** partitions.
- **SHARP**: NVIDIA *Scalable Hierarchical Aggregation and Reduction Protocol* offloads collective reductions (`AllReduce`) directly into IB switch ASICs.

## 6. Verification Commands

**[Illustrative — `infiniband-diags` / Linux Host]**
```bash
ibstat          # HCA port state (Active/LinkUp), rate, LID
iblinkinfo      # Full fabric physical link map & speeds
sminfo          # Active Subnet Manager LID, GUID, priority
ibdiagnet       # Comprehensive fabric health & error sweep
```

## 7. Common Failure Scenarios

1. **No Active SM (Port stuck in `Initializing`)**: HCAs never transition to `Active` without a running Subnet Manager.
2. **Symbol Errors / Bad Optics**: Degraded AOC/optical links cause slow collective performance or link flaps.
3. **Partition Key (`PKey`) Mismatch**: Hosts fail to communicate even with healthy physical links.
4. **Master/Standby SM Split**: Conflicting SM priorities or misconfigured failover during maintenance.

## 8. Troubleshooting Methodology

1. Confirm SM health (`sminfo`).
2. Verify all ports are `Active` / `LinkUp` at expected width/rate (`ibstat`, `iblinkinfo`).
3. Run `ibdiagnet` to locate symbol errors, link downgrades, and routing anomalies.
4. Validate end-to-end bandwidth with `ib_write_bw` and NCCL tests.

## 9. Design Trade-Offs

InfiniBand trades **higher CapEx, proprietary switch/software ecosystem, and specialized operations** for **deterministic ultra-low latency, native credit-based losslessness, SHARP in-network computing, and turnkey NVIDIA AI supercomputer integration**.

## 10. Interview Questions and Answers

1. **How does InfiniBand credit-based flow control differ from Ethernet PFC?**  
   IB uses proactive receiver-granted **credits** (sender cannot send without space), whereas PFC uses reactive **PAUSE** frames triggered *after* buffers pass `XOFF` (leaving headroom sizing and deadlock risk).
2. **What happens if the Subnet Manager stops running?**  
   Existing forwarding tables keep passing traffic temporarily, **but** no new nodes can join, failed links won't reroute, and ports stay `Initializing` after reboot.
3. **What is the role of `LID` vs `GID`?**  
   `LID` (16-bit) routes intra-subnet using `LRH`; `GID` (128-bit) identifies endpoints across subnets and maps to IP-like global routing.

## 11. References

- **IBTA InfiniBand Architecture Specification**
- **NVIDIA InfiniBand Fabric & `infiniband-diags` Documentation**
