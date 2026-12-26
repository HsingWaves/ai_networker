# RDMA Benchmarking with `perftest` (`ib_write_bw`, `ib_read_lat`)

> **Evidence Labels**: Standard `linux-rdma/perftest` usage grounded in official documentation and RoCEv2 lab validation methodology (`TCP 18515` control vs `UDP 4791` data). Code blocks clearly distinguish **illustrative examples** (placeholder device names, IPs, or sample flags) from **verified command patterns**.

## 1. Overview

**`perftest`** is the industry-standard suite of micro-benchmarks used to validate raw RDMA bandwidth and latency **independent of AI frameworks like PyTorch or NCCL**. It covers both communication models:

- **One-sided operations (`ib_write_bw`, `ib_write_lat`, `ib_read_bw`, `ib_read_lat`)**: The initiator reads from or writes directly into pre-registered remote memory using a virtual address and `RKey`. The remote host CPU does not post a Receive Work Request per message.
- **Two-sided operations (`ib_send_bw`, `ib_send_lat`)**: The receiver must pre-post a Receive buffer before each incoming message, and both sides receive completions.

During fabric acceptance, operators typically establish a **TCP baseline** with `qperf` (`tcp_lat` / `tcp_bw`) first, then run `perftest` to quantify RDMA's latency drop and verify wire-speed throughput. When comparing **host CPU overhead** at matched bandwidth, use a single tool such as `qperf` (`tcp_bw` vs `rc_bw` with completion-queue waiting) rather than comparing busy-polling `perftest` CPU usage against blocking sockets.

## 2. How It Works (Dual-Port Traffic Model)

1. **Control Plane (`TCP 18515` default)**: Server and client run a TCP handshake, negotiate `perftest` version/parameters, and exchange **QPN, PSN, RKey, VAddr, and GID**.
2. **Data Plane (`UDP 4791` for RoCEv2)**: Actual RDMA Write/Read/Send frames and RC ACKs flow directly between RNICs, bypassing the OS kernel.
3. **Optional RDMA CM Setup (`-R`)**: When `-R` is passed, `perftest` establishes Queue Pairs (QPs) through RDMA CM (`rdma_cm QPs: ON`) by resolving the peer IP rather than relying solely on raw IB-verbs TCP exchange. On RoCEv2 fabrics configured for DSCP-based QoS, this lets the connection inherit the host's configured RDMA CM **ToS/DSCP** default (mapping traffic into the intended lossless Priority/Traffic Class queue).

## 3. Essential Benchmark Commands

**[Illustrative — Replace `<DEVICE>`, `<GID_IDX>`, and `<SERVER_IP>`; Run Server First, Then Client]**
```bash
# Multi-QP unidirectional RDMA Write bandwidth (exposes ECMP & link rate)
# Server:
ib_write_bw -d <DEVICE> -i 1 -x <GID_IDX> -q 16 -s 65536 -R -F --report_gbits -D 10
# Client:
ib_write_bw -d <DEVICE> -i 1 -x <GID_IDX> -q 16 -s 65536 -R -F --report_gbits -D 10 <SERVER_IP>

# RDMA Read latency (small message, focus on average/median & tail stability)
# Server:
ib_read_lat -d <DEVICE> -i 1 -x <GID_IDX> -R -F -D 10
# Client:
ib_read_lat -d <DEVICE> -i 1 -x <GID_IDX> -R -F -D 10 <SERVER_IP>
```
*(Note: `-x <GID_IDX>` must match the IPv4 RoCEv2 GID index reported by `show_gids` or `ibv_devinfo`. Always confirm the server prints `Waiting for client` before starting the client.)*

### Key Flag Reference

| Flag | Verified Behavior | Operational Guidance |
| :--- | :--- | :--- |
| `-d <dev> -i <port>` | Selects the RDMA HCA device (e.g., `mlx5_0`, `rocep3s0`) and physical port number. | Confirm the interface maps to the intended RoCE fabric port and NUMA node. |
| `-x <gid_index>` | Specifies the GID table entry used for source/destination addressing. | Must select the **RoCEv2 IPv4** (or intended IPv6) entry, not RoCEv1 or link-local entries. |
| `-q <num_qps>` | Opens multiple Queue Pairs in parallel (default is `1`). | Use `-q 1` for single-flow baseline checks; add `-q 16` (or higher) to expose ECMP hash distribution and multi-flow scaling. |
| `-s <bytes>` | Sets message size per RDMA operation (default varies by test, e.g., `65536` for BW). | Use small sizes (2–64 B) for latency tests and 64 KiB+ for sustained throughput tests. |
| `-D <seconds>` | Runs in **duration mode** for a fixed time window instead of a fixed iteration count. | In duration mode, `BW peak` intentionally prints `0.00`—read `BW average` instead. |
| `--report_gbits` | Displays bandwidth in `Gb/sec` instead of `MB/sec` (`MiB/sec`). | Simplifies direct comparison against Ethernet link speed (25G / 100G / 400G). |
| `-F` | Suppresses the CPU frequency scaling warning only. | **Does not modify** CPU governor or clock frequency; tune power profiles separately. |
| `-R` | Uses RDMA CM (`rdma_cm`) to establish QPs and resolve paths via IP. | Recommended on RoCEv2 so connections inherit the host's configured ToS/DSCP lossless mapping. |

### Interpreting Key Header Fields

Before trusting any throughput or latency number, check the `perftest` banner printed prior to the results table:

- **`Mtu`**: Reflects the active RDMA path MTU (typically `4096[B]` on data center RoCEv2 fabrics running jumbo Ethernet MTU). A value like `1024[B]` signals a mismatch on the NIC, netdev MTU, or switch path.
- **`GID index` & `GID`**: Confirms the IPv4-mapped RoCEv2 GID (`::ffff:<ip>`) rather than a RoCEv1 or wrong-subnet address.
- **`rdma_cm QPs` / `Data ex. method`**: Confirms `ON` / `rdma_cm` when `-R` is used.
- **`PCIe relax order`**: Shows `ON` or `OFF` for PCIe Relaxed Ordering; when `OFF` on high-speed links, PCIe write throughput may be capped below line rate.
- **`Max inline data` & `TX depth`**: Small latency tests typically inline payloads (zero DMA read for the descriptor) with `TX depth: 1`, while large bandwidth tests use deeper queues (e.g., `128`) and `0[B]` inline.
- **`t_avg[usec]` vs RTT**: In latency tests (`ib_read_lat`, `ib_write_lat`, `ib_send_lat`), `t_avg` represents **half-round-trip latency (`RTT/2`)**; multiply by 2 to estimate full RTT.

## 4. Verification Checklist

### Pre-Run & Counter Validation
- Confirm **`-q 16`** (or multi-QP) in addition to `-q 1` to expose ECMP hash polarization across spines.
- Check switch `PFC`, `ECN`, `CNP`, and `drop` counters **before and after** each run (delta should show zero drops on the lossless queue; note that `ECN`/`CNP` only fire when congestion is induced).
- Capture `tcp.port == 18515` separately from `udp.port == 4791` when debugging setup vs data-plane failures.
- Verify no stale `ib_*` server process is already bound to port `18515` before launching a new run.

### Hardware & Path Bottlenecks (PCIe, NUMA, MTU)
- **MTU Alignment**: Ensure host Ethernet MTU (e.g., `9000` or `9100`), switch interface MTU (e.g., `9100` or `9216` for VXLAN/overlay headroom), and negotiated RDMA MTU (`4096[B]`) align end-to-end.
- **PCIe Generation & Lane Width**: A 100 GbE–400 GbE RNIC downgraded in link width or generation (check `lspci -vv` `LnkSta` vs `LnkCap`) will silently cap `perftest` below line rate.
- **NUMA Locality**: Pin benchmark processes (`numactl` or `taskset`) to the CPU cores local to the RNIC's NUMA node; cross-socket QPI/UPI hops inflate latency and can throttle small-message rates.
- **CPU Frequency & Power Management**: `-F` only hides the warning. Lock the CPU governor to `performance` (and check BIOS C-states) when chasing deterministic tail latency.

### Interpreting Line-Rate Efficiency
- **Payload vs. Wire Rate**: `BW average[Gb/sec]` measures **application payload throughput**, not raw Ethernet bit rate. Every RoCEv2 packet carries Ethernet + IP + UDP + InfiniBand BTH (+ RETH/ImmDt) + ICRC + FCS framing overhead, plus inter-frame gap and preamble.
- **Expected Efficiency**: With `4096[B]` RDMA MTU and large messages (`65536` B+), sustained payload throughput typically reaches **~94–98% of link rate** (for example, just under 25 Gb/s on a 25 GbE link, or slightly below 100 Gb/s / 400 Gb/s on higher-speed links) once headers and ACK overhead are accounted for.
- **Message Size Impact**: Small messages (`<= 4 KiB`) are dominated by per-packet overhead and message rate (`MsgRate[Mpps]`), so bandwidth appears far below link rate even on a healthy fabric.

## 5. Common Failure Scenarios

1. **Wrong GID Index (`-x`)**: Selects RoCEv1 or IPv6 GID, causing connection failure, non-routable traffic, or fallback outside the intended IPv4 fabric.
2. **Firewall Blocking `TCP 18515`**: Control handshake fails before any RDMA packet is sent.
3. **Testing Only Single Flow (`-q 1`)**: Masks ECMP collisions and under-reports real multi-flow throughput.
4. **Omitting `-R` on DSCP-Based Lossless Fabrics**: Connections bypass RDMA CM ToS inheritance and land in the default best-effort queue instead of the lossless PFC/ECN priority class.
5. **Misreading `BW peak: 0.00` in Duration Mode (`-D`)**: Duration mode skips peak bandwidth tracking by design; always record `BW average` (and `MsgRate[Mpps]`).
6. **Suboptimal MTU or PCIe Bottleneck**: `Mtu: 1024[B]`, disabled PCIe relaxed ordering, cross-NUMA memory access, or degraded PCIe link width caps bandwidth or adds microsecond-level jitter.
7. **Stale Server Processes**: A leftover background `ib_write_bw` or `ib_read_lat` process from a failed script causes bind errors or mismatched parameters on the next test.

## 6. Interview Questions and Answers

1. **Why do you run `perftest` *before* running NCCL during cluster acceptance?**  
   To isolate and validate physical links, RNICs, GIDs, MTU, PCIe/NUMA placement, and switch lossless configs cleanly without GPU/NCCL software complexity.
2. **What is the difference between `ib_write_bw` and `ib_read_lat`?**  
   `ib_write_bw` measures maximum sustained unidirectional throughput (`Gb/sec`) for one-sided RDMA Write; `ib_read_lat` measures single-operation half-RTT latency (`t_avg[usec]`), useful for exposing path delay and tail spikes.
3. **Why do both `-x <gid_index>` and `-R` matter on a RoCEv2 fabric?**  
   `-x` ensures the endpoint uses the right RoCEv2 IP GID entry, while `-R` uses RDMA CM so the connection inherits the host's configured ToS/DSCP marking and enters the intended lossless switch queue.
4. **Why does a healthy `ib_write_bw` run report slightly less than 100% of Ethernet link rate?**  
   `perftest` reports application payload bandwidth, whereas Ethernet wire capacity must also carry L2/IP/UDP/IB transport headers, ICRC, FCS, IFG, and RC ACK packets.

## 7. References

- **`linux-rdma/perftest` Documentation**
- **NVIDIA MLNX_OFED User Manual — Performance Testing**
