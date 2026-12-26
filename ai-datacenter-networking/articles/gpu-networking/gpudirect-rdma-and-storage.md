# GPUDirect RDMA (GDR) and GPUDirect Storage (GDS)

> **Evidence Labels**: Conceptual engineering reference grounded in NVIDIA GPUDirect documentation.

## 1. Overview

**GPUDirect RDMA (GDR)** allows an RDMA NIC (RNIC) to DMA data **directly to and from GPU High Bandwidth Memory (HBM)** over PCIe, bypassing host CPU and system RAM bounce buffers. **GPUDirect Storage (GDS)** applies the same zero-copy direct DMA principle between NVMe/network storage and GPU memory.

## 2. Problem Statement

Without GDR, sending gradients between GPUs across two nodes requires **GPU → System RAM → RNIC → Network → RNIC → System RAM → GPU** — adding latency, burning CPU memory bandwidth, and doubling PCIe traffic.

## 3. Architecture

```mermaid
flowchart LR
    subgraph NodeA["Node A"]
        GA["GPU HBM"] <-->|"PCIe DMA (GDR)"| NA["ConnectX RNIC"]
    end
    subgraph NodeB["Node B"]
        NB["ConnectX RNIC"] <-->|"PCIe DMA (GDR)"| GB["GPU HBM"]
    end
    NA <-->|"RoCEv2 / InfiniBand"| NB
```

## 4. Prerequisites

- Compatible NVIDIA GPU + ConnectX-5/6/7 RNIC (or BlueField DPU).
- **Same PCIe root complex / switch (`PIX`/`PXB`)** and NUMA node for peak throughput.
- PCIe ACS (Access Control Services) considerations in virtualized/IOMMU setups.
- `nvidia-peermem` kernel module loaded (on modern CUDA/OFED stacks).

## 5. Verification Commands

**[Illustrative — Linux GPU Host]**
```bash
lsmod | grep nvidia_peermem
nvidia-smi topo -m
# With perftest compiled with CUDA support:
ib_write_bw -d mlx5_0 --use_cuda=0 --report_gbits
```

## 6. Common Failure Scenarios

1. **`nvidia_peermem` Not Loaded**: NCCL silently falls back to slow host-memory staging.
2. **Mismatched NUMA/PCIe Topology**: GPU 0 paired with NIC on NUMA 1 crosses the CPU socket link (`SYS`).
3. **IOMMU / ACS Bottlenecks**: PCIe P2P transactions routed unnecessarily through the CPU root complex.

## 7. Design Trade-Offs

GDR provides major latency and CPU-memory-bandwidth savings for large AI collectives, while GDS dramatically cuts checkpoint load/save stalls — both require disciplined server PCIe slot layout and driver version alignment.

## 8. Interview Questions and Answers

1. **How does GPUDirect RDMA differ from standard host RDMA?**  
   Standard RDMA bypasses the kernel to access **host RAM**; GDR bypasses **both** the kernel and host RAM to DMA directly into **GPU HBM**.
2. **How do you confirm GDR is actually enabled?**  
   Check `nvidia_peermem` loaded, verify `PIX`/`PXB` affinity via `nvidia-smi topo -m`, check `NCCL_DEBUG=INFO` for `GDRDMA`, and compare `ib_write_bw --use_cuda`.

## 9. References

- **NVIDIA GPUDirect RDMA & GPUDirect Storage Documentation**
