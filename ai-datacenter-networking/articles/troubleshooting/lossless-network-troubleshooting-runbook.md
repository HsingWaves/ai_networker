# Lossless Network Troubleshooting Runbook

> **Evidence Labels**: Operational triage playbook grounded in public standards (IEEE 802.1Qbb, RFC 3168, DCQCN) and public NVIDIA `DOCA-OFED`, Cumulus Linux 5.x, and NCCL documentation. Commands marked **`[Verified]`** reflect standard public tool syntax; interface names, PCIe addresses, and target IPs are **`[Illustrative]`** placeholders. No proprietary or fabricated lab benchmarks are reported.

## 1. Overview

A structured, repeatable runbook for diagnosing **packet loss, periodic training slowdowns, incast microbursts, PFC pause storms, and `NCCL timeout`** in RoCEv2 AI data center fabrics.

## 2. Core Triage Flow

```mermaid
flowchart LR
    S["1. Scope & Timeline<br/>(Single node vs Pod vs Fabric)"] --> L1["2. L1 / Optics<br/>(CRC, BER, DOM Power)"]
    L1 --> Q["3. Lossless Counters<br/>(PFC, ECN, CNP, Drops)"]
    Q --> T["4. Micro-benchmark<br/>(perftest -q 1 / -q 16)"]
    T --> N["5. Collective & App<br/>(NCCL_DEBUG=INFO, GPU topo)"]
```

## 3. Symptom-to-Action Matrix

| Symptom | Most Likely Cause | Immediate Diagnostic | Remediation |
| :--- | :--- | :--- | :--- |
| **Throughput collapses to 0 + continuous `PFC tx`** | **PFC Deadlock / Pause Storm** | Walk `PFC tx/rx` counters upstream to origin port | Isolate suspect RNIC/port, verify PFC watchdog, fix root link/NIC |
| **Periodic slowdowns every N steps (0 drops)** | **Checkpoint I/O or ECN over-throttling** | Align training step timestamps with storage/ECN/PFC graphs | Isolate checkpoint storage traffic onto separate queue/fabric; tune `Kmin` |
| **Zero drops, slow multi-flow BW** | **ECMP hash collision / polarization** | Compare per-uplink Tx utilization on leafs | Multi-QP (`-q 16`), UDP Src-port entropy, or Spectrum-X AR |
| **Small packets OK, large RDMA fails** | **MTU mismatch (`1500` vs `9000`)** | `ping -M do -s 8972 <dst>` | Align MTU end-to-end across RNICs & switches |
| **High `rx_crc_errors` / link flaps** | **Dirty fiber / bad transceiver** | `mlxlink -d mlx5_0 -m` / `ethtool -m` | Clean fiber end-face → replace patch cord → replace optic |
| **Slow NCCL, healthy `perftest`** | **Wrong HCA/GID, TCP fallback, or `SYS`/`NODE` GPU affinity** | `NCCL_DEBUG=INFO` & `nvidia-smi topo -m` | Fix `NCCL_IB_HCA`, `NCCL_IB_GID_INDEX`, `nvidia_peermem` / topology XML |
| **NCCL hangs at startup (`bootstrap.cc` / `ncclSystemError`)** | **Asymmetric bootstrap interface (e.g., `ib*` link-local IPv6 vs. Ethernet IPv4)** | Check `NCCL INFO Bootstrap : Using ...` on every rank | Pin `NCCL_SOCKET_IFNAME=<reachable_iface>` while keeping `NCCL_IB_HCA` intact |
| **`nccl-tests` completes with `busbw = 0` (`nranks 1`)** | **`nccl-tests` compiled without MPI (`MPI=0`)** | Check `nranks` in `NCCL INFO comm ...` log | Rebuild with `make clean && make MPI=1` and re-verify expected `nranks` |
| **Large-message `busbw` plateaus below line rate** | **Container `/sys/devices` topology misdetection (`NODE`/`SYS` instead of `PXB`)** | Compare `Channel ... [send] via NET/IB/n` against `nvidia-smi topo -m` & `NCCL_TOPO_DUMP_FILE` | Provide accurate `NCCL_TOPO_FILE` or fix container PCI sysfs visibility |
| **RoCE traffic drops under load despite PFC enabled** | **DSCP mismatch / `ToS 0` (`Not-ECT`) landing in lossy `TC 0`, or `RED` enabled** | `mlnx_qos -i <iface>`, `cma_roce_tos -d <hca> -p 1`, `nv -o json show interface <swp> qos congestion-control` | Align `DSCP 26 → P3 → TC 3`, set `ToS 106` (`-R`), disable `RED` on lossless queues |
| **Job stalled mid-training; unclear which rank lags** | **Straggler GPU/host or stalled prerequisite work** | Query live communicator with `ncclras -v -t 2` (NCCL RAS) | Single `MISMATCH` may be submit skew; consecutive stuck mismatches (e.g., `7/7/6`) point to the lagging rank/node |

## 4. Layer-by-Layer Diagnostic Checklist (`[Verified]` Commands)

Replace `<placeholders>` with your actual PCIe BDF, interface, HCA, and IP values (`[Illustrative]` placeholders).

### 4.1 Physical Layer & Four-Layer NIC Identity
```bash
lspci -nn | grep -iE 'nvidia|mellanox'      # Confirm PCIe BDF, NIC/GPU vendor & device IDs
ibdev2netdev                                # Map RDMA HCA <-> Linux netdev
rdma link show                              # Verify ACTIVE / LINK_UP state and netdev binding
mlxlink -d <hca_name> -m                    # Optical DOM, lane health, BER, link-down counters
ethtool -m <roce_iface>                     # Transceiver power & temperature (alternative)
```

### 4.2 Layer 2 / Layer 3, MTU & Control-vs-Data Separation
```bash
cat /sys/class/net/<roce_iface>/mtu         # Confirm data NIC MTU (e.g., 9000)
ping -c 2 -W 1 -M do -s 8972 <dst_ip>       # Verify 9000-byte unfragmented IPv4 path (0% loss)
```
Keep control-plane and data-plane checks separate in packet captures:
- **Control / OOB setup**: `tcp.port == 18515` (`perftest`), `tcp.port == 19765` (`qperf`), or pod `eth0` / `NCCL_SOCKET_IFNAME`.
- **RoCEv2 data plane**: `udp.port == 4791` (inspect `DSCP`, IP `ECN`, BTH Opcode `0x0a` / CNP `0x81`).

### 4.3 QoS, DCBX, DCQCN & Counter Deltas
```bash
# Host QoS, RDMA-CM default ToS, and DCQCN RP/NP state
mlnx_qos -i <roce_iface>
cma_roce_tos -d <hca_name> -p 1
cat /sys/class/net/<roce_iface>/ecn/roce_np/enable/3
cat /sys/class/net/<roce_iface>/ecn/roce_rp/enable/3
lldptool -t -n -i <roce_iface> -V PFC       # Confirm switch DCBX advertisements

# Host NIC counter snapshot (take BEFORE and AFTER load; read deltas!)
ethtool -S <roce_iface> | grep -iE 'pfc|ecn|cnp|drop|crc|pause|out_of_buffer'

# Switch (Cumulus Linux 5.x NVUE)
nv show qos roce
nv show interface <swp> qos pfc
nv -o json show interface <swp> qos congestion-control
```
Always compare **delta counts** (`after - before`): a healthy congested lossless run shows matching switch/receiver ECN deltas, matching CNP Tx/Rx deltas, **zero `TC` drops**, and **zero `rx_out_of_buffer`**.

### 4.4 Micro-benchmark & Collective Verification
```bash
# RDMA baseline (server first, then client; -R inherits RDMA-CM default ToS)
ib_send_lat -d <hca_name> -i 1 -x <gid_idx> -R -F -D 10 <server_ip>
ib_write_bw -d <hca_name> -i 1 -x <gid_idx> -R -F -q 16 --report_gbits -D 10 <server_ip>

# NCCL diagnostic logging & GPU-to-NIC topology check
NCCL_DEBUG=INFO NCCL_DEBUG_SUBSYS=INIT,NET,GRAPH,TUNING,ENV ...
nvidia-smi topo -m
```
*(When testing inside Kubernetes containers, also verify `IPC_LOCK` / `SYS_RESOURCE` capabilities, `ulimit -l unlimited`, RDMA device plugin share allocation, and `net1` Secondary CNI IP readiness.)*

## 5. Golden Rules of Production Triage

1. **Preserve evidence before rebooting**: Snapshot `PFC`, `ECN`, `CNP`, `CRC`, `ethtool -S`, and `NCCL` logs first.
2. **Read counter deltas, not raw cumulative totals**: Baseline counters *before* reproducing so stale historical errors never masquerade as active faults.
3. **Mitigate blast radius first**: Cordon/drain a bad node so training resumes, then do root-cause analysis.
4. **Change one variable at a time**: Never edit `Kmin`, `Kmax`, and `PFC` simultaneously.
5. **Clean up temporary test state**: Remove any temporary egress shapers, test processes, and hugepage allocations after reproduction.
6. **Always close with a post-mortem**: Update monitoring thresholds, runbooks, and acceptance tests.

## 6. References

- **NVIDIA Spectrum / Cumulus Linux 5.x Troubleshooting & RoCE Guides**
- **NVIDIA `DOCA-OFED` (`mlxlink`, `mlnx_qos`, `perftest`) Manuals**
- **NVIDIA NCCL Documentation (`NCCL_DEBUG`, `NCCL_TOPO_DUMP_FILE`, NCCL RAS)**
