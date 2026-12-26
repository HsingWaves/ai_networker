# AI Data Center Networking Interview Playbook (30-Day Capstone)

> **Purpose**: Single-page executive synthesis tying together **NVIDIA Lab 2**, **NVIDIA Lab 3**, **RoCEv2 / Lossless Ethernet**, **InfiniBand**, **GPU/NCCL**, and **Network Automation** for English engineering interviews.

## 1. Honest Positioning Statement

> "I am a CCNP Enterprise-certified software engineer transitioning into AI Data Center Networking. I combine classic routing/switching fundamentals and Python/Ansible automation with deep configuration-level mastery of Cumulus Linux 5.12.1 EVPN-VXLAN fabrics (MLAG and No-MLAG multi-VRF) and standards-accurate knowledge of RoCEv2, PFC, ECN, DCQCN, InfiniBand, and NCCL troubleshooting — clearly distinguishing between my hands-on virtual lab work and production hardware concepts."

## 2. Core Numbers & Facts Cheat Sheet (Verified Standards)

| Protocol / Standard | Key Exact Fact |
| :--- | :--- |
| **RoCEv1** | EtherType **`0x8915`**, Layer-2 only (no IP routing, no ECMP) |
| **RoCEv2** | IP + **UDP port `4791`** (`0x12B7`), routable Layer-3, ECMP capable |
| **`perftest` Control Port** | **TCP `18515`** (version, QPN, PSN, RKey, VAddr, GID exchange) |
| **RoCEv2 Write Opcode** | BTH Opcode **`0x0a` (10)** = RC RDMA Write Only |
| **RoCEv2 CNP Opcode** | BTH Opcode **`0x81`** (receiver RNIC → sender QP) |
| **ECN Marking** | **RFC 3168**, 2-bit IP header (`01/10` ECT, **`11` CE** stamped on **egress**) |
| **PFC** | **IEEE 802.1Qbb**, per-priority hop-by-hop pause (monitored on **ingress**) |
| **Golden Threshold Rule** | **`Kmin < Kmax < PFC XOFF`** |
| **VXLAN Port** | **UDP `4789`**, +50 bytes outer header overhead (no dot1q) |
| **BGP Unnumbered** | **RFC 5549** IPv4 NLRI over IPv6 link-local RAs |

## 3. Portfolio Cross-Links

- **Primary Lab Projects**:
  - [NVIDIA Lab 2 — MLAG + EVPN L2VNI + Ansible NVUE](../../labs/nvidia-lab2-mlag-evpn/README.md) (14 docs, 12 scenarios, 32 Q&As)
  - [NVIDIA Lab 3 — No-MLAG + 4-Way ECMP + Multi-VRF + ASA + NetQ](../../labs/nvidia-lab3-nomlag-multi-vrf-evpn/README.md) (14 docs, 12 scenarios, 32 Q&As)
  - [Hypothesis-Driven Lab Technical Validation (H01–H10)](../../labs/lab-technical-validation.md)
  - [Lab 2 vs. Lab 3 Comparison](../../labs/lab2-vs-lab3-comparison.md)
- **Foundational Articles**:
  - [RoCEv2 Architecture & Lossless Ethernet](../rdma-rocev2/rocev2-architecture-and-lossless-ethernet.md)
  - [PFC Deep Dive](../lossless-ethernet/pfc-deep-dive-and-deadlock-prevention.md) | [ECN/CNP Tuning](../lossless-ethernet/ecn-cnp-and-watermark-tuning.md) | [DCQCN](../lossless-ethernet/dcqcn-congestion-control-explained.md)
  - [Spine-Leaf & Rail-Optimized](../fabric-design/spine-leaf-clos-and-rail-optimized.md) | [ECMP & Adaptive Routing](../fabric-design/ecmp-polarization-and-adaptive-routing.md)
  - [InfiniBand Fundamentals](../infiniband/infiniband-architecture-fundamentals.md) | [IB vs RoCEv2](../infiniband/infiniband-vs-rocev2-tradeoffs.md) | [OpenSM & UFM](../infiniband/opensm-and-ufm-operations.md)
  - [GPU Topology & Parallelism](../gpu-networking/gpu-topology-and-parallelism-comms.md) | [GPUDirect RDMA](../gpu-networking/gpudirect-rdma-and-storage.md) | [NCCL Troubleshooting](../nccl/nccl-collectives-and-troubleshooting.md)
  - [perftest Benchmarking](../troubleshooting/rdma-perftest-benchmarking-guide.md) | [Troubleshooting Runbook](../troubleshooting/lossless-network-troubleshooting-runbook.md)

## 4. High-Signal Interview Habits

1. **Always layer your answer**: L1/Optics → L2/Bond/MLAG → L3/ECMP → Lossless Counters (`PFC`/`ECN`/`CNP`) → `perftest` → NCCL/GPU.
2. **Never fabricate metrics**: Say clearly what is a virtual lab capture, what is theoretical, and what you would measure live.
3. **Talk in trade-offs**: Every design decision (MLAG vs No-MLAG, IB vs RoCEv2, PFC vs ECN, Symmetric vs Asymmetric IRB) has a clear pro/con.
