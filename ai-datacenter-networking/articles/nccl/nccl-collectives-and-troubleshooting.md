# NCCL Collectives, Tuning, and Troubleshooting

> **Evidence Labels**: Engineering methodology grounded in public NVIDIA NCCL documentation and `nccl-tests`. Command snippets are labeled as **Verified Command Patterns** (standard upstream flags and syntax) or **Illustrative Examples** (placeholder hostnames, interfaces, or paths that must be adapted to your cluster). No private lab benchmark measurements are asserted as universal baselines.

## 1. Overview

**NCCL (NVIDIA Collective Communications Library)** implements multi-GPU and multi-node collective primitives (`AllReduce`, `AllGather`, `ReduceScatter`, `AlltoAll`, `Broadcast`, plus point-to-point `Send`/`Recv`). Training frameworks (such as PyTorch DDP/FSDP and Megatron-LM) and benchmarks (`nccl-tests`) sit directly on top of NCCL, which orchestrates algorithms, protocols, channels, and transports across intra-node and inter-node interconnects.

For AI datacenter network engineers, the primary goal is to **separate fabric faults from GPU, PCIe/NUMA topology, driver, or job-launch issues** before changing switch or congestion-control settings.

### Collective Bandwidth Metrics: `algbw` vs `busbw`

`nccl-tests` reports three key metrics per message size: latency `time` (`us`), **algorithm bandwidth (`algbw`, GB/s)**, and **bus bandwidth (`busbw`, GB/s)**.

- **`algbw = size / time`** measures how fast the collective completes from the application's perspective (where `size` is the benchmark's reported buffer size in bytes, using `10^9` B/s for GB/s).
- **`busbw = algbw × factor(n)`** normalizes `algbw` by the minimum data volume each rank must actually move across the interconnect (for `n` total ranks). **Use `busbw` when comparing against physical link speed** (PCIe, NVLink, IB, or RoCEv2).

| Collective | `nccl-tests` Binary | `busbw` Conversion Formula (`n` = total ranks) | Large-`n` Limit | Primary AI Workload Usage |
| :--- | :--- | :--- | :--- | :--- |
| **AllReduce** | `all_reduce_perf` | `algbw × 2(n − 1) / n` | `2.0 × algbw` | DDP gradient synchronization, Tensor Parallelism (TP) |
| **AllGather** | `all_gather_perf` | `algbw × (n − 1) / n` | `1.0 × algbw` | FSDP / ZeRO-3 parameter gathering, Sequence Parallelism |
| **ReduceScatter** | `reduce_scatter_perf` | `algbw × (n − 1) / n` | `1.0 × algbw` | FSDP / ZeRO-2/3 gradient sharding |
| **Broadcast** | `broadcast_perf` | `algbw × 1` | `1.0 × algbw` | Weight/checkpoint distribution from root rank |
| **AllToAll** | `alltoall_perf` | `algbw × (n − 1) / n` | `1.0 × algbw` | Mixture-of-Experts (MoE) token dispatch/combine |

> **Sanity Check (`n = 1`)**: For every collective using `(n − 1) / n`, a single-rank communicator yields a conversion factor of **`0`**, so `busbw` prints `0.00` even when `algbw` looks huge. If a multi-node run reports `busbw = 0`, immediately verify `nranks` in `NCCL_DEBUG=INFO` logs and confirm `nccl-tests` was compiled with `MPI=1`.

> **Mapping to Real Training**: In PyTorch DDP, gradient tensors are grouped into buckets (target size controlled by `bucket_cap_mb`). Match the benchmark `-b` / `-e` message size to your actual per-GPU bucket size (and matching data type, e.g. `float` or `bf16`), then focus on `time` for that specific row rather than only the peak `Avg bus bandwidth` summary.

## 2. Architecture & Transport Selection

NCCL automatically builds communication **channels** (logical rings or trees) across the fastest available transports:
1. **NVLink / NVSwitch** (intra-node, fastest)
2. **Shared Memory (SHM) / PCIe P2P** (intra-node fallback)
3. **NET (`IB` / `RoCEv2` + `GPUDirect RDMA`)** (inter-node scale-out; falls back to host-memory staging when GDR is disabled or distance exceeds `NCCL_NET_GDR_LEVEL`)
4. **Socket / TCP** (slow emergency fallback — red flag if used for collective data in AI training!)

### Algorithms & Protocols

Algorithms decide *which peers* data traverses; protocols decide *how data is chunked, transmitted, and flagged as ready*:

- **Algorithms (`NCCL_ALGO`)**: `Ring` (high steady-state bandwidth for large messages; each rank connects to 2 neighbors per channel) and `Tree` (lower latency scaling at larger node counts for small/medium messages).
- **Protocols (`NCCL_PROTO`)**:
  - **`LL` (Low Latency)**: Packs inline readiness flags with small payloads (4 B data + 4 B flag per 8 B unit). Minimizes latency for small messages at the cost of 50% header overhead.
  - **`LL128`**: Reduces flag overhead (120 B data + 8 B flag per 128 B unit), balancing latency and bandwidth on supported platforms.
  - **`Simple`**: Separates data chunks from readiness flags for maximum payload efficiency on large messages.

> **Tuning Principle**: Always benchmark **Auto** (leave `NCCL_ALGO` and `NCCL_PROTO` unset) first as your baseline. Only override one variable at a time when controlled testing at your actual rank count and message size shows a reproducible gain—and always re-validate end-to-end training (`step time` / `tokens/s`).

### Critical `NCCL_*` Environment Variables

Always keep **control-plane bootstrap** (`NCCL_SOCKET_IFNAME`) cleanly separated from **data-plane RDMA** (`NCCL_IB_HCA`).

| Variable | Purpose & Syntax Notes | Operational Impact / Pitfall |
| :--- | :--- | :--- |
| `NCCL_DEBUG` | Log verbosity (`WARN`, `INFO`, `TRACE`). Use with `NCCL_DEBUG_SUBSYS=INIT,NET,GRAPH,TUNING,ENV` and optional `NCCL_DEBUG_FILE=/tmp/nccl-%h-%p.log`. | Required to confirm selected transport (`NET/IB` vs `Socket`), `nranks`, GDR status, and per-channel GPU→NIC mapping. |
| `NCCL_SOCKET_IFNAME` | Linux IP interface for **bootstrap & OOB TCP** (e.g., `=eth0` or `=net1`; leading `=` enforces exact match). | If unset, NCCL may pick an unreachable link-local IPv6 (`fe80::...`) or mismatched interface across hosts, stalling initialization (`ncclSystemError`). |
| `NCCL_IB_HCA` | RDMA device(s) and optional port for **collective data** (e.g., `=mlx5_0:1,mlx5_1:1` or exclusion `^mlx5_bond_0`). | Omitting or misspelling it can cause NCCL to include management/wrong NICs or fall back to TCP sockets. |
| `NCCL_IB_TC` | InfiniBand/RoCEv2 Traffic Class (IPv4 DSCP/ToS byte mapped to priority queue; pair with `NCCL_IB_SL` where applicable). | Must align with the fabric QoS classification policy so RoCEv2 packets hit the lossless PFC/ECN queue. |
| `NCCL_IB_GID_INDEX` | Selects the RoCE GID table entry per HCA (verify via `show_gids` or `/sys/class/infiniband/.../gids`). | Wrong index selects RoCEv1 or IPv6 link-local instead of routable IPv4 RoCEv2, causing timeouts or zero throughput. |
| `NCCL_P2P_LEVEL` | Maximum topology distance allowed for intra-node GPU P2P (`LOC`, `NVL`, `PIX`, `PXB`, `PHB`, `SYS`). | Overly restrictive values force traffic through host memory/SHM instead of direct PCIe/NVLink P2P. |
| `NCCL_NET_GDR_LEVEL` | Maximum GPU-to-NIC distance allowed for **GPUDirect RDMA** (`LOC`, `PIX`, `PXB`, `PHB`, `SYS`). | If the detected GPU–NIC distance exceeds this threshold, NCCL logs `GPU Direct RDMA Disabled` / `GDR 0` and stages data through host RAM—capping throughput at PCIe/host memory bandwidth. |
| `NCCL_IB_QPS_PER_CONNECTION` | Number of RDMA Queue Pairs (QPs) created per peer connection (default `1`). | Increasing QPs can slightly improve parallelism on some fabrics, but multiplies memory/context usage: `QPs/GPU ≈ peers × channels × QPS_PER_CONNECTION`. |

## 3. Essential Diagnostics & Benchmarks

### Building & Running `nccl-tests`

For multi-node testing with `mpirun`, build `nccl-tests` with **`MPI=1`** (run `make clean` first if switching from a non-MPI build).

**[Verified Command Pattern — Multi-Node `all_reduce_perf` & `alltoall_perf`]**
```bash
# Build nccl-tests with MPI support (required for multi-node communicator formation)
make clean
make MPI=1

# Verbose diagnostics for init, network, topology graph, and env vars
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,NET,GRAPH,ENV

# Explicit separation of bootstrap interface vs RDMA data HCA (replace placeholders)
export NCCL_SOCKET_IFNAME==eth0
export NCCL_IB_HCA==mlx5_0:1
export NCCL_IB_DISABLE=0

# AllReduce sweep: 8 B to 1 GiB, doubling (-f 2), 1 GPU/process (-g 1),
# FP32 sum, 10 warmup (-w), 50 timed (-n), 1 correctness check (-c)
mpirun -np 16 --hostfile hostfile --bind-to none \
  ./build/all_reduce_perf -b 8 -e 1G -f 2 -g 1 -d float -o sum -w 10 -n 50 -c 1

# AlltoAll sweep (MoE-style traffic; ensure `ulimit -l unlimited` on all nodes)
mpirun -np 16 --hostfile hostfile --bind-to none \
  ./build/alltoall_perf -b 1M -e 256M -f 2 -g 1 -w 5 -n 20 -c 1
```

**Key Flags**:
- `-b` / `-e` / `-f`: minimum size, maximum size, and step factor (per-GPU bytes for `AllReduce`, total buffer bytes where defined by `nccl-tests`).
- `-g`: GPUs per thread (`total ranks = MPI processes × threads × -g`). Use `-g 1` with one MPI process per GPU, or `-g 8` for single-node 8-GPU runs without MPI.
- `-w` / `-n`: warmup iterations (excluded from timing) and timed iterations.
- `-c 1`: enables numerical correctness verification (`#wrong` must be `0` and `Out of bounds values : 0 OK`).

> **Note on `out-of-place` vs `in-place`**: Every row reports both modes side-by-side (`time`, `algbw`, `busbw`, `#wrong`). Always inspect **both** columns—for example, a misbuilt `nranks = 1` run often completes `in-place` in sub-microsecond time with astronomical `algbw` and `busbw = 0.00`.

### Exporting and Inspecting Topology XML (`NCCL_TOPO_DUMP_FILE`)

When NCCL picks a suboptimal NIC or disables GDR unexpectedly, dump the **exact topology graph NCCL actually constructed** and compare it against `nvidia-smi topo -m`.

**[Illustrative Example — Topology XML Dump & Log Cross-Check]**
```bash
# Dump Rank 0's detected topology XML to disk
export NCCL_TOPO_DUMP_FILE=/tmp/nccl-topo-rank0.xml
export NCCL_TOPO_DUMP_FILE_RANK=0

# After running nccl-tests (save output to nccl.log), cross-check three facts:
# 1) Which RDMA devices NCCL discovered and their numeric indices
grep -m1 "NET/IB : Using" nccl.log

# 2) Which NET/IB index each GPU actually uses to send across nodes
grep "\[send\] via NET" nccl.log

# 3) Inspect parent-child hierarchy (cpu / pci / gpu / nic / net) in dumped XML
grep -E "</?(system|cpu|pci|gpu|nic|net)" /tmp/nccl-topo-rank0.xml

# 4) Compare against driver-reported GPU-to-NIC PCIe/NUMA distance
nvidia-smi topo -m
```

- Look for `is not a PCI device ()` or `Attaching to first CPU` in `NCCL_DEBUG=INFO` logs. When `sysfs` paths are incomplete inside a container/VM, NCCL can flatten all `<nic>` entries directly under `<cpu numaid="0">` instead of placing each NIC under the same PCIe bridge (`PXB`/`PIX`) as its paired GPU—forcing cross-CPU (`NODE`) or cross-NUMA (`SYS`) detours.
- **Remediation**: Fix container/VM `sysfs` exposure first; if platform virtualization prevents automatic detection, load a **validated vendor/platform XML** using `NCCL_TOPO_FILE=/etc/nccl/topo.xml` on every node (never reuse a broken dump verbatim as a configuration file).

## 4. Layered Troubleshooting Decision Tree

```mermaid
flowchart TB
    S["Slow NCCL / 'NCCL timeout'"] --> P["1. Run perftest (ib_write_bw / ib_read_lat)"]
    P -->|Slow or drops| NET["Network / RNIC / Cable / ECN / PFC issue"]
    P -->|Line rate, 0 drops| APP["2. Inspect NCCL_DEBUG=INFO"]
    APP -->|"Using Socket instead of IB/RoCE"| CONF["NCCL_IB_DISABLE / wrong HCA / GID mismatch"]
    APP -->|"No GDRDMA / slow cross-NUMA"| TOPO["Check nvidia-smi topo -m & nvidia_peermem"]
    APP -->|"One rank slow"| STRAG["Check GPU clocks, throttling, thermal, bad node"]
```

### Practical Four-Layer Debugging Workflow

1. **Layer 1 — Initialization & Bootstrap**: Confirm `ncclCommInitRank* - Init COMPLETE` appears on every rank. If the job hangs or throws `ncclSystemError` in `bootstrap.cc` / `socket.cc`, verify all nodes agree on a mutually reachable interface via `NCCL_SOCKET_IFNAME`.
2. **Layer 2 — Communicator Scale & Correctness**: Verify `nranks` matches your expected total GPU count (`nodes × GPUs/node`) and confirm `#wrong = 0` on every row. Catch `MPI=0` misbuilds immediately via `nranks 1` and `busbw = 0`.
3. **Layer 3 — Data Path, GDR & Topology Affinity**: Confirm `Using network IB` (or expected RoCE plugin), check whether `GDR 1` or `GDR 0` (`GPU Direct RDMA Disabled`) is logged, and cross-check `[send] via NET/IB/<idx>` against `nvidia-smi topo -m` and `NCCL_TOPO_DUMP_FILE`. Also confirm `NCCL_IB_TC` and `NCCL_IB_GID_INDEX` match your RoCEv2 fabric design.
4. **Layer 4 — Straggler & Slow-Rank Isolation**:
   - **Post-run timeline (Nsight Systems)**: Profile each rank with `nsys profile --trace=cuda,nvtx`. In a Ring collective, **ranks that arrive early wait inside the NCCL kernel and display stretched kernel durations**, while the actual late rank shows a short kernel bar! Always inspect **start time first, then duration** (with clocks aligned across nodes).
   - **Live progress (NCCL RAS)**: For a still-running hung or lagging job, query the independent RAS status thread (`ncclras -v -t 2` when enabled on supported NCCL versions). Persistent `MISMATCH` warnings (e.g., most ranks launched up to operation `N` while one rank remains at `N − 1`) pinpoint the lagging node/PID without stopping the job.

## 5. Common Failure Scenarios

1. **`NCCL_IB_HCA` Missing or Wrong**: NCCL picks a management Ethernet NIC (`eth0` 1G/10G) or wrong HCA instead of the high-speed ConnectX IB/RoCEv2 interfaces.
2. **Bootstrap Interface Mismatch (`NCCL_SOCKET_IFNAME`)**: One host selects an IPv6 link-local IPoIB address (`fe80::...`) while another selects an IPv4 Ethernet bond, stalling startup with `ncclSystemError` before collective traffic ever starts.
3. **GID Index or TC Mismatch (RoCEv2)**: `NCCL_IB_GID_INDEX` points to RoCEv1 or IPv6 link-local instead of IPv4 RoCEv2, or `NCCL_IB_TC` fails to classify traffic into the lossless PFC/ECN queue.
4. **`MPI=0` Build / `nranks 1` (`busbw = 0`)**: Multi-node `nccl-tests` launches the right number of processes, but each creates its own single-GPU communicator because the binary was compiled without `MPI=1`.
5. **Broken Topology Detection & Suboptimal GPU–NIC Pairing**: Missing `sysfs` PCIe hierarchy attaches NICs under `CPU0`, causing silent `NODE`/`SYS` detours or unexpected `GDR 0` host-memory staging. Fix with `NCCL_TOPO_DUMP_FILE` diagnosis and `NCCL_TOPO_FILE`.
6. **QP Explosion & `ibv_create_qp failed` (`AlltoAll`)**: Unlike `Ring` (2 neighbors per GPU per channel), `AlltoAll` connects every GPU to all remote peers across the job. Multiplying `peers × channels × NCCL_IB_QPS_PER_CONNECTION` exhausts pinned host memory if `ulimit -l` is not set to `unlimited`.
7. **`NCCL timeout` (Watchdog Kill)**: Usually caused by a **single dead/hung rank, link flap, or PFC deadlock** stalling every GPU waiting at the collective barrier.
8. **Silent Fallback to TCP Sockets**: Training still runs — just dramatically slower!

## 6. Key Interview Questions

1. **If `ib_write_bw` hits line rate with zero drops, yet NCCL `AllReduce` is slow, what do you check?**  
   Check `NCCL_DEBUG=INFO` (confirm `NET/IB`, `GDRDMA` / `GDR 1`, selected HCA, GID index, and TC), cross-check `[send] via NET/IB/x` against `nvidia-smi topo -m` and `NCCL_TOPO_DUMP_FILE` (for `PXB` vs `NODE`/`SYS` detours or flattened NICs), verify `nranks` matches cluster scale, and profile for a single straggler GPU/rank.
2. **In an Nsight Systems trace of a slow `AllReduce`, Ranks 0 and 1 have 750 ms NCCL kernel bars while Rank 2 has a 0.5 ms bar. Which rank is the root cause?**  
   **Rank 2** (most likely). In a Ring/Tree collective, ranks that enter early spin/wait inside the GPU communication kernel until the late rank arrives, stretching the *waiters'* kernel durations. Always check **kernel start timestamps first**, then durations.
3. **Why can `AlltoAll` fail with `ibv_create_qp failed` on a cluster where `AllReduce` runs fine?**  
   In Ring `AllReduce`, each GPU only connects to 2 neighbors per channel. In `AlltoAll` (e.g., MoE expert parallelism), each GPU establishes connections to *every* remote peer across the cluster, so `peers × channels × NCCL_IB_QPS_PER_CONNECTION` explodes and exhausts pinned/locked memory (`ulimit -l`). Setting `ulimit -l unlimited` and keeping `NCCL_IB_QPS_PER_CONNECTION` conservative mitigates this.
4. **What are the first 5 actions when a training job hits `NCCL timeout`?**  
   1) Scope single job vs fabric-wide; 2) preserve NCCL logs (and query NCCL RAS if still alive) to find the stalled rank; 3) check switch `PFC`/`ECN`/drop/link-flap counters at the exact timestamp; 4) run `ibstat`/`ethtool -S` on suspect nodes; 5) cordon the faulty node so training can resume before deep root-cause analysis.

## 7. References

- **NVIDIA NCCL User Guide (Environment Variables, Troubleshooting & Topology XML)**
- **`nccl-tests` Repository (`doc/PERFORMANCE.md` — `algbw` / `busbw` formulas and CLI flags)**
- **NVIDIA Nsight Systems & NCCL RAS Documentation**
