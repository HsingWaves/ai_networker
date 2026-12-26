# ECMP Hash Polarization and Adaptive Routing

> **Evidence Labels**: Theoretical networking analysis grounded in public RFCs, NVIDIA Spectrum-X architecture whitepapers, and Ultra Ethernet Consortium (UEC 1.0) specifications.

## 1. Overview

**ECMP (Equal-Cost Multi-Path)** distributes flows across identical-cost uplinks in a Spine-Leaf Clos fabric using header hashing. While effective for web/enterprise micro-flows, **RoCEv2 elephant flows** frequently suffer from **hash collisions and polarization**, leaving some links saturated at 100% while parallel uplinks sit nearly idle.

## 2. Problem Statement

AI training generates a relatively small number of **long-lived, high-bandwidth elephant flows** (each often consuming 100G–400G) launched simultaneously at collective barriers. Because standard ECMP pins an entire flow to a single path:
- Two flows colliding on one spine uplink halve both flows' throughput and trigger ECN/PFC.
- Static UDP destination port (`4791`) reduces header entropy.
- Under synchronous barriers, a single congested flow drags down completion time for **all** participating GPUs.

## 3. Technical Background

Switches hash a configurable tuple (typically Src IP, Dst IP, IP Protocol, Src Port, Dst Port) modulo the number of ECMP next-hops. In RoCEv2:
- `Protocol` is always `17` (UDP).
- `Dst Port` is always `4791`.
- If two flows share the same GPU pair or low-entropy UDP source port, hash diversity collapses.

When multiple switch tiers reuse the same hash seed and tuple fields, **hash polarization** occurs: a subset of flows repeatedly hashes onto the same narrow subtree across Leaf and Spine layers.

## 4. Architecture

```mermaid
flowchart LR
    subgraph ECMP["Static Flow-Based ECMP"]
        F1["Elephant Flow A (200G)"] -->|"Hash -> Link 1"| L1["Spine Link 1 (SATURATED)"]
        F2["Elephant Flow B (200G)"] -->|"Collision -> Link 1"| L1
        L2["Spine Link 2 (IDLE 0%)"]
    end
    subgraph AR["Adaptive Routing / Packet Spraying"]
        PA["Flow A packets"] -.->|"Dynamic load-aware"| S1["Spine Link 1 (50%)"]
        PA -.->|"Dynamic load-aware"| S2["Spine Link 2 (50%)"]
    end
```

## 5. How It Works

Mitigation strategies operate across four coordinated mechanisms:

1. **Entropy / Hashing (Host & Switch)**: Vary **UDP source port per QP** on the RNIC; split large transfers across multiple QPs (`NCCL_IB_QPS_PER_CONNECTION`); enable **symmetric/enhanced hashing** and unique per-switch hash seeds across tiers.
2. **Adaptive Routing (AR) + Packet Spraying + DDP**: Hardware switches (such as **NVIDIA Spectrum-4 / SN5000** or **Spectrum-6 / SN6000** platforms, including high-density pluggable and co-packaged optics variants) monitor real-time egress queue depth and dynamically steer packets across least-congested paths. Because per-packet spraying can deliver packets out of order, compatible receiving SuperNICs (e.g., BlueField-3/ConnectX SuperNICs) use **Direct Data Placement (DDP)** to write each packet directly to its target host/GPU memory offset by sequence and address — absorbing reordering in hardware without Go-Back-N stalls.
3. **Congestion Control Feedback (ECN/CNP vs. Telemetry)**: Rather than relying solely on binary congestion marks, modern AI fabrics feed richer queue/load state back to the sender's Reaction Point (RP) for precise rate pacing.
4. **Packet Trimming**: When switch buffers are exhausted and a packet would otherwise be dropped, the switch trims most of the payload, retains the header (plus a small prefix), re-marks DSCP, and forwards it. A compatible receiver immediately detects the trimmed frame and triggers early retransmission.

### Conventional ECN/CNP vs. In-Band Telemetry (e.g., IFA2 / DOCA PCC)

| Attribute | Conventional ECN / CNP | In-Band Telemetry (e.g., IFA2 Probe) |
| :--- | :--- | :--- |
| **Carrying Packet** | Ordinary IP data packet using ECN header bits | Dedicated probe packet carrying a telemetry header |
| **Switch (CP) Action** | Marks ECN when queue threshold is exceeded | Writes queue/congestion telemetry into the probe and forwards it |
| **Receiver (NP) Action** | Returns a CNP notifying the sender of congestion | Sends a dedicated response packet carrying telemetry data |
| **Feedback Richness** | Binary congestion signal (no queue depth/utilization) | Detailed queue/link state for finer-grained pacing |
| **RP Rate Decision** | Adjusts rate via algorithm state (e.g., DCQCN) | Computes rate-reduction magnitude and recovery timing from telemetry |

> **Interoperability Note**: Standard RoCEv2 ECN/CNP works across vendors. Full enhanced Spectrum-X features (adaptive routing + hardware DDP + telemetry-based PCC + Spectrum-X NCCL plugin) require paired NVIDIA switches and SuperNICs running matching software/firmware. **Ultra Ethernet Consortium (UEC 1.0)** standardizes multi-path transport, congestion control, and packet trimming to bring comparable capabilities to cross-vendor ecosystems.

> **Packet Trimming vs. PFC**: PFC pauses upstream transmitters to *prevent* drops; Packet Trimming accelerates *recovery* after payload must be shed (for example, in lossy multi-TC RoCE profiles). Enabling PFC alone does **not** automatically enable Packet Trimming — both switches and endpoints must share matching DSCP/trimming configuration.

### Switch + Upper-Layer Coordination
On Spectrum-X platforms, upper-layer plugins (such as the **Spectrum-X NCCL plugin**) can consume fabric load and throughput awareness to adjust multi-NIC traffic sharing while observability tools record bandwidth dips, retransmissions, and faults.

## 6. Configuration Examples

**[Illustrative — Verify Against Target Switch/OFED Version]**
```bash
# On host: split transfers across multiple QPs per connection for ECMP entropy
export NCCL_IB_QPS_PER_CONNECTION=4
```
*(Switch-side ECMP hashing fields, hash seeds, Packet Trimming DSCP values, and Spectrum-X AR profiles are platform-specific — verify against exact Cumulus Linux 5.x + switch ASIC documentation.)*

## 7. Verification Commands

**[Verified — Cumulus Linux 5.x CLI]**
```bash
nv show interface brief
sudo vtysh -c "show ip route bgp"
```
- Confirm all expected ECMP next-hops are installed before testing load balance.

**[Illustrative — Host Multi-Flow Validation]**
- Check per-uplink Tx counters (via switch CLI or Prometheus/gNMI) during multi-flow `ib_write_bw -q 16` or NCCL `all_reduce_perf`.
- Sustained imbalance >15–20% across equal uplinks indicates flow collision or polarization.

## 8. Common Failure Scenarios

1. **Same Hash Seed Across Tiers**: Leaf and Spine compute identical hash outputs, repeatedly mapping the same subset of flows onto the same narrow subtree (*hash polarization*).
2. **Single QP Bandwidth Bottleneck**: Using `-q 1` in `perftest` produces only one flow and fails to reveal ECMP capacity.
3. **Spraying Without Reorder Tolerance**: Enabling naive packet spraying to a legacy RNIC without hardware OOO/DDP support triggers false PSN drops and Go-Back-N retransmissions.
4. **Mismatched Packet Trimming Marking**: Enabling trimming on switches without matching DSCP recognition on endpoints turns early-recovery hints into silent payload loss.

## 9. Troubleshooting Methodology

1. Confirm all ECMP paths are installed (`show ip route bgp`).
2. Compare single-flow vs. multi-QP throughput (`-q 1` vs. `-q 16`).
3. Measure per-port Tx utilization across all spine uplinks simultaneously.
4. Check `ECN`/`PFC` spikes concentrated on a single uplink while sibling uplinks stay empty.
5. Verify firmware/driver compatibility across switches and SuperNICs before enabling AR, telemetry CC, or Packet Trimming.

## 10. Design Trade-Offs

| Technique | Pros | Cons |
| :--- | :--- | :--- |
| **Multi-QP + Src-Port Entropy** | Works on standard switches | Still probabilistic; tail collisions remain |
| **Adaptive Routing + Spraying + DDP** | Near-100% link utilization across Clos paths | Requires compatible ASIC + OOO/DDP-capable SuperNIC |
| **ECN/CNP (DCQCN)** | Cross-vendor interoperability | Coarse binary feedback during rapid bursts |
| **Telemetry CC (e.g., IFA2/PCC)** | Fast, informed sender rate pacing | Vendor-coupled endpoint/switch stack today |

## 11. Interview Questions and Answers

1. **Is ECMP packet-level or flow-level load balancing?**  
   Standard ECMP is **flow-level** (to preserve packet ordering).
2. **Why does RoCEv2 have lower hash entropy than general TCP traffic?**  
   UDP protocol (`17`) and destination port (`4791`) are fixed across all RoCEv2 traffic.
3. **Why can naive packet spraying break standard RoCEv2?**  
   Out-of-order arrivals look like missing PSNs to strict Go-Back-N RC transport unless the RNIC supports hardware out-of-order placement/reassembly (DDP).
4. **How does Packet Trimming complement congestion control?**  
   Instead of silently dropping congested packets and waiting for a full timeout, trimming keeps the header, marks DSCP, and lets the receiver request immediate retransmission.

## 12. References

- **NVIDIA Spectrum-X Architecture Whitepaper** — *Adaptive Routing, DDP & Congestion Control*
- **NVIDIA Cumulus Linux Documentation** — *Packet Trimming & RoCE Profiles*
- **Ultra Ethernet Consortium (UEC 1.0)** — *Multipath Transport & Modern AI Fabrics*
