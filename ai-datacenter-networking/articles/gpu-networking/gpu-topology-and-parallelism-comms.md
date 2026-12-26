# GPU Topology, Parallelism, and AI Collective Communications

> **Evidence Labels**: Conceptual engineering reference grounded in NVIDIA NCCL, NVLink, PCIe topology legends, and distributed training design principles.

## 1. Overview

Understanding **how distributed LLM training maps onto intra-node and inter-node networks** enables network engineers to distinguish real fabric issues from PCIe/NVLink bottlenecks and design the right Clos/rail topology. In production clusters, **Rank alignment** maps processes cleanly to hardware: `Global Rank` / `Local Rank` → `GPU` → adjacent `HCA/NIC` → `Rail`.

## 2. Scale-Up vs. Scale-Out Networking

```mermaid
flowchart TB
    subgraph Node["Scale-Up (Intra-Node, ultra-high BW)"]
        G0["GPU 0"] <-->|"NVLink / NVSwitch"| G1["GPU 1"]
        G0 ---|"PCIe Gen5"| N0["NIC 0 (400G/800G)"]
        G1 ---|"PCIe Gen5"| N1["NIC 1 (400G/800G)"]
    end
    N0 <-->|"Scale-Out: Rail 0 Leaf (RoCEv2 / IB)"| R0["Rail 0 Fabric"]
    N1 <-->|"Scale-Out: Rail 1 Leaf (RoCEv2 / IB)"| R1["Rail 1 Fabric"]
```

## 3. Parallelism Strategies & Network Impact

| Strategy | What It Splits | Dominant Collective | Preferred Domain | Network Sensitivity |
| :--- | :--- | :--- | :--- | :--- |
| **Data Parallelism (DP / DDP)** | Training batch (full model replica per GPU) | `AllReduce` (bucketed gradient sync) | Scale-out (nodes) | High BW; overlaps with backward pass |
| **Sharded DP (FSDP / ZeRO-3)** | Parameters, gradients & optimizer state | `AllGather` + `ReduceScatter` | Scale-out (nodes) | Sustained high BW across layers |
| **Tensor Parallelism (TP)** | Matrix layers intra-layer | `AllReduce` / `AllGather` (2× fwd + 2× bwd per layer) | **Scale-up (NVLink)** | Extreme latency sensitivity (blocking!) |
| **Pipeline Parallelism (PP)** | Model layers across stages | Point-to-point `Send/Recv` | Scale-out | Moderate BW; sensitive to pipeline bubbles |
| **Expert Parallelism (EP / MoE)** | Mixture-of-Experts tokens | **`AlltoAll`** | Scale-out | Heavy **many-to-many incast**; stresses ECMP/AR |

### Gradient Bucketing (DP/DDP)
Frameworks like PyTorch DDP group gradients into **buckets** rather than launching one collective per layer:
- A **smaller first bucket** (e.g., ~1 MiB target) kicks off communication early to overlap with backward computation.
- **Larger subsequent buckets** (e.g., ~25 MiB target) amortize collective launch overhead.
- **The framework decides how gradients are packed into buckets; NCCL decides how each bucket is sliced across channels and transferred.**

### Collective Algorithms: Tree vs. Ring (`AllReduce`)
- **Tree (`Reduce` → `Broadcast`)**: Aggregates upward to the root and copies back downward. Depth grows logarithmically with participant count, making it strong for **medium message sizes** where latency matters.
- **Ring (`ReduceScatter` → `AllGather`)**: Sums chunks around a ring and then circulates completed chunks (`2(N−1)` steps). Excels at **peak bandwidth utilization** for **large message sizes**.
- In public NVIDIA NCCL benchmarks using the `Simple` protocol, `Tree Simple` typically leads or matches `Ring Simple` up to medium sizes (roughly ~32 MiB crossover in published examples), after which `Ring Simple` pulls ahead.

### Inference vs. Training Communication
Inference runs **forward-only** (no backward gradients or optimizer updates). However, **Prefill/Decode (PD) disaggregation** introduces cross-node **KV-cache transfers**, increasing inter-node bandwidth demand compared to standalone single-node serving.

## 4. Reading `nvidia-smi topo -m` and GPUDirect RDMA

| Label | Physical Path | Guidance |
| :--- | :--- | :--- |
| **`NV#`** | Bonded set of `#` NVLink connections (count, **not** bandwidth) | Fastest inter-GPU path (use for TP) |
| **`PIX`** | At most one PCIe bridge/switch | Ideal GPU↔NIC affinity for GPUDirect RDMA |
| **`PXB`** | Multiple PCIe bridges (no Host Bridge) | Good secondary PCIe path |
| **`PHB`** | Traverses PCIe Host Bridge (CPU side) | Longer path; validate GDR stability before enabling |
| **`NODE`** | Same NUMA node, across Host Bridges | Slower; avoid when `PIX` is available |
| **`SYS`** | Traverses inter-CPU/NUMA interconnect (QPI/UPI/Infinity Fabric) | Slowest; avoid for GPU↔NIC compute traffic |

> **Check Both Distance and Network Role**: A NIC showing `PIX` or `NODE` in `nvidia-smi topo -m` might belong to the **management** or **storage** network. Always cross-reference `NIC Legend` device names against cabling roles before binding NCCL (`NCCL_IB_HCA`).

### Host Memory Staging vs. GPUDirect RDMA (`NCCL_NET_GDR_LEVEL`)
- **Host Memory Staging**: GPU data copies to host RAM before the NIC sends it over RDMA.
- **GPUDirect RDMA (GDR)**: The RDMA NIC accesses GPU memory directly over PCIe, bypassing the host-memory bounce.
- `NCCL_NET_GDR_LEVEL` sets the maximum topology distance allowed for GDR (`LOC` disables GDR and safely stages through host memory while still using RDMA; `PIX`, `PXB`, `PHB`, `SYS` progressively allow longer paths). In virtualized PCIe-passthrough environments reporting `PHB`, test GDR stability carefully — disabling GDR via `LOC` is a safe fallback when hypervisor PCIe paths are unstable.

## 5. Verification Commands

**[Verified — NVIDIA GPU Host Inspection]**
```bash
nvidia-smi topo -m     # Matrix of NVLink, PIX/PXB/PHB/NODE/SYS paths and NUMA affinity
nvidia-smi topo -p2p r # Verify peer-to-peer read capability
```

**[Illustrative — NCCL Topology & Path Diagnostics]**
```bash
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,NET,GRAPH
export NCCL_NET_GDR_LEVEL=PIX    # Use LOC as safe host-staging fallback if unstable
export NCCL_TOPO_DUMP_FILE=/tmp/nccl-topo.xml
```
*(Key tuning levers exposed by NCCL include `NCCL_ALGO`, `NCCL_PROTO`, `NCCL_MIN_NCHANNELS`/`NCCL_MAX_NCHANNELS`, `NCCL_BUFFSIZE`, `NCCL_NTHREADS`, and `NCCL_IB_QPS_PER_CONNECTION`.)*

## 6. Common Failure Scenarios

1. **Broken GPU↔NIC Affinity (`SYS` instead of `PIX`)**: Traffic crosses CPU NUMA interconnects, cutting GPUDirect RDMA throughput dramatically.
2. **TP Leaking Across Scale-Out Network**: Running Tensor Parallelism across Ethernet/IB nodes instead of NVLink kills training step time.
3. **MoE `AlltoAll` Incast**: Unbalanced token routing overloads a few destination ports, spiking ECN/PFC.
4. **Unvalidated GDR Over `PHB` in Virtualized Hosts**: Enabling `NCCL_NET_GDR_LEVEL=PHB` on passthrough VMs can trigger hangs or host freezes; validate with `nccl-tests` or fall back to `LOC`.
5. **Picking a Management NIC by Distance**: Selecting a closer `NODE`/`PIX` NIC that is wired to management instead of the compute fabric breaks training connectivity.

## 7. Interview Questions and Answers

1. **Why must Tensor Parallelism stay inside an NVLink domain whenever possible?**  
   TP synchronizes activations and gradients multiple times *per transformer layer* (2× forward + 2× backward in Megatron-style TP), blocking subsequent compute and requiring far higher bandwidth and lower latency than Ethernet/IB links provide.
2. **What does `PIX` vs. `SYS` mean in `nvidia-smi topo -m`?**  
   `PIX` = traversing at most a single PCIe switch (ideal for GPU↔NIC affinity); `SYS` = traversing CPU NUMA interconnects (worst latency/bandwidth).
3. **What is the difference between `Tree` and `Ring` `AllReduce`?**  
   `Tree` uses `Reduce` + `Broadcast` with logarithmic depth (strong for medium messages). `Ring` uses `ReduceScatter` + `AllGather` (best peak bandwidth utilization for large messages).
4. **Does setting `NCCL_NET_GDR_LEVEL=LOC` disable InfiniBand or RoCE RDMA?**  
   No. It disables *GPUDirect* (NIC-to-GPU-memory DMA), staging tensors through host memory first, while still using IB or RoCE RDMA transport between nodes.

## 8. References

- **NVIDIA NCCL & NVLink Architecture Documentation**
- **NVIDIA `nvidia-smi` Manual**
- **PyTorch DDP Bucketing & Communication Documentation**
