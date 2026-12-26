# Priority-based Flow Control (PFC) Deep Dive and Deadlock Prevention

> **Evidence Labels**: Protocol rules follow **IEEE 802.1Qbb** (PFC) and **IEEE 802.1Qaz** (DCBX/ETS). Commands marked **[Verified — Cumulus Linux 5.15 / Spectrum & DOCA-OFED (`mlx5`)]** reflect validated CLI syntax and observed register/readback behavior; all other vendor-specific knobs are **[Illustrative — Verify Against Target Switch/OFED Version]**.

## 1. Overview

**Priority-based Flow Control (PFC, IEEE 802.1Qbb)** provides hop-by-hop, per-priority link-level pause signaling so Ethernet switches do not drop lossless traffic classes (such as RoCEv2) when ingress buffers approach capacity. In production AI fabrics, PFC works as the *last-resort* safety net beneath end-to-end **ECN/DCQCN** congestion control.

## 2. Problem Statement

Legacy Ethernet pause (`IEEE 802.3x`) stops **every** packet on a link — stalling SSH, BGP keepalives, control-plane probes, and storage traffic alongside congested flows. In AI training clusters using RDMA, a single dropped packet can trigger Go-Back-N retransmission collapse; PFC protects the RDMA priority queue *without* pausing unrelated traffic classes such as best-effort TCP or CNP congestion feedback.

## 3. Technical Background

Ethernet frames carry an 8-value priority (`PCP` 0–7 in an 802.1Q VLAN tag) or map from IP **DSCP** (6 bits in the IP header). On untagged access ports facing GPU hosts, switches and NICs must trust **DSCP** rather than PCP.

A common RoCEv2 three-queue design isolates traffic classes as follows:

| Traffic Type | IP Marking | Switch Priority | Egress TC | PFC | Scheduling |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RoCEv2 data** | `DSCP 26` (`ToS 106` = `01101010`₂, `ECT(0)`) | `P3` | `TC3` | **Enabled** | `ETS` / `DWRR` (e.g., 50% weight) |
| **CNP feedback** | `DSCP 48` | `P6` | `TC6` | **Disabled** | `strict-priority` |
| **Best-effort / UDP** | `DSCP 0` (`Not-ECT`) | `P0` | `TC0` | **Disabled** | `ETS` / `DWRR` (e.g., 50% weight) |

**Important distinction — DCBX vs. PFC pause frames:**
- **LLDP/DCBX (`IEEE 802.1Qaz`)** exchanges *configuration intent* (`PFC`, `ETS-CFG`, `ETS-REC`, and `APP` TLVs such as `UDP 4791 → P3`). It never pauses packets on the wire.
- **PFC MAC control frames (`IEEE 802.1Qbb`)** perform the actual hop-by-hop pause/resume using an 8-bit priority enable vector and per-priority pause durations (quanta of 512 bit-times).

Note that an ETS/DWRR weight (such as `50%`) is a *work-conserving scheduling share*, not a hard rate cap: when `TC0` is idle, `TC3` can consume the unused link bandwidth.

## 4. Architecture

```mermaid
sequenceDiagram
    participant UP as Upstream Switch / RNIC
    participant DN as Downstream Switch (Ingress Buffer)

    UP->>DN: RoCEv2 burst (TC 3)
    Note over DN: Ingress TC 3 pool reaches XOFF threshold
    DN-->>UP: PFC PAUSE frame (EtherType 0x8808, Opcode 0x0101, TC 3 quanta > 0)
    Note over DN: Headroom buffer absorbs in-flight frames!
    Note over UP: Pauses TC 3 only; TC 0 (TCP/mgmt) keeps flowing
    Note over DN: Buffer drains below XON threshold
    DN-->>UP: PFC RESUME (quanta = 0)
    UP->>DN: Resumes TC 3 transmission
```

## 5. How It Works

1. **Ingress Accounting & Buffer Pools**: PFC monitors **ingress** buffer occupancy on the receiving port. Switch templates typically isolate lossless RoCE traffic (`P3`) into a dedicated `roce-reserved-ingress` pool so best-effort bursts (`lossy-default-ingress`) cannot exhaust lossless buffer space.
2. **XOFF / Headroom / XON**:
   - `XOFF`: triggers sending a PFC PAUSE frame upstream for that priority.
   - **Headroom** (`port-buffer - xoff-threshold`): absorbs frames already *in flight* (round-trip propagation + cable length + serialization + switch processing delay) plus the upstream sender's pause reaction time.
   - `XON`: releases the pause once occupancy drains safely. A lower `XON` than `XOFF` adds recovery hysteresis and prolongs pause duration; on some ASIC defaults (e.g., Spectrum), `XOFF` and `XON` read back equal.
3. **Cable-Length Sizing Caveat**:
   - Automatic buffer sizing scales headroom with configured `cable-length`. On a 25G Spectrum port (Cumulus Linux 5.15), reducing `cable-length` from the default `100` m to `3` m shrinks the per-port reserved `port-buffer` from `45408` bytes to `39360` bytes while keeping `xoff-threshold` and `xon-threshold` at `19392` bytes — reducing headroom (`port-buffer - xoff`) from `26016` bytes to `19968` bytes (`-6048` bytes).
   - If multiple links share a global PFC profile (`default-global`), always set `cable-length` to the **longest** physical link in that profile.
4. **Hop-by-Hop Backpressure**: If the upstream switch also fills its ingress buffer after pausing transmission toward the downstream bottleneck, it sends PFC PAUSE to *its* upstream neighbor — propagating backpressure toward source hosts.
5. **Resume Semantics**: Transmission resumes upon receiving a PFC frame with pause duration `0` (`quanta = 0`) for that priority, or when the previous pause timer expires.

## 6. Configuration Examples

**[Verified — Cumulus Linux 5.15 / Spectrum ASIC]**
```shell
# Enable the RoCE lossless template and bind PFC to priority 3
nv set qos roce state enabled
nv set qos roce mode lossless
nv set qos pfc default-global switch-priority 3

# Set cable length (meters) to match the longest link sharing this profile.
# Leave port-buffer, xoff-threshold, and xon-threshold to automatic calculation
# unless vendor tuning guidance requires an override.
nv set qos pfc default-global cable-length 3
nv config apply
```

> **Caveat**: Manually setting `port-buffer`, `xoff-threshold`, or `xon-threshold` overrides Cumulus automatic headroom calculation. Prefer adjusting `cable-length` first.

**[Verified — Linux / ConnectX Host (`mlnx_qos`, `cma_roce_tos`) — Manual OS-Controlled Mode]**
```bash
# 1) Stop lldpad first so DCBX does not overwrite manual settings
systemctl stop lldpad.service lldpad.socket
mlnx_qos -i <iface> --dcbx=os

# 2) Trust DSCP (untagged access ports) and map RoCE data (26->P3) and CNP (48->P6)
mlnx_qos -i <iface> --dscp2prio=flush
mlnx_qos -i <iface> --dscp2prio=set,26,3
mlnx_qos -i <iface> --dscp2prio=set,48,6
mlnx_qos -i <iface> --trust=dscp

# 3) Map priorities to TCs, set TC6 strict for CNP, ETS 50/50 for TC0/TC3, PFC on P3 only
mlnx_qos -i <iface> --prio_tc=0,0,0,3,0,0,6,0 \
  --tsa=ets,ets,ets,ets,ets,ets,strict,ets \
  --tcbw=50,0,0,50,0,0,0,0
mlnx_qos -i <iface> --pfc=0,0,0,1,0,0,0,0

# 4) Set default RDMA-CM ToS to 106 (DSCP 26 + ECT(0)) for new connections
cma_roce_tos -d <rdma_dev> -p 1 -t 106
```

> **Caveat**: `cma_roce_tos` applies only to *newly created* RDMA-CM connections that do not specify an explicit ToS. Applications passing an explicit ToS flag (e.g., `perftest -T 106`) override the default.

**[Verified — Linux Host IEEE DCBX Auto-Learning (`lldpd` / `lldptool`)]**
```bash
# Start lldpad and accept peer-advertised PFC and ETS recommendations
# (Switch advertises fixed config with Willing: no; host sets willing=yes)
systemctl start lldpad
lldptool -L -i <iface> adminStatus=rxtx
lldptool -T -i <iface> -V PFC enableTx=yes willing=yes enabled=none
lldptool -T -i <iface> -V ETS-CFG enableTx=yes willing=yes
lldptool -T -i <iface> -V APP enableTx=yes

# After waiting at least one LLDP tx-interval (default 30s), inspect neighbor TLVs:
lldptool -t -n -i <iface> -V PFC
lldptool -t -n -i <iface> -V ETS-CFG
lldptool -t -n -i <iface> -V ETS-REC
lldptool -t -n -i <iface> -V APP
```

> **Caveat**: While `lldpad` is running, `mlnx_qos` prints `WARNING: lldpad service is running and may overwrite your settings`. Keep `DSCP` trust, `dscp2prio`, and `cma_roce_tos` configured locally — IEEE DCBX `APP` TLV (`UDP 4791 → P3`) does not automatically rewrite DSCP on Linux hosts.

**[Illustrative — PFC Watchdog Concept (Exact CLI Varies by NOS/Release)]**
```shell
# Enable PFC watchdog to detect sustained pause storms, temporarily drop stuck
# packets to drain the deadlock, and auto-recover after the recovery window.
# Verify exact NVUE/SONiC syntax for your switch NOS version.
```

## 7. Verification Commands

| Side | Command | What to Check |
| :--- | :--- | :--- |
| Switch (global) | `nv show qos roce` | `state enabled`, `mode lossless`, `pfc-priority 3`, `cable-length`, `trust-mode pcp,dscp`, `enabled-tc 0,3`, `lldp-app-tlv` (`UDP 4791 → 3`) |
| Switch (port) | `nv show interface <swp> qos pfc` | `xoff-threshold`, `xon-threshold`, `port-buffer`, `cable-length`, `tx enable`, `rx enable`, `switch-priority 3` |
| Switch (LLDP) | `nv show system lldp` | `state enabled`, `tx-interval 30`, `tx-hold-multiplier 4` |
| Host (QoS) | `mlnx_qos -i <iface>` | `Priority trust state: dscp`, `dscp2prio` (`26→3`, `48→6`), PFC `enabled` only on `P3`, `P3` isolated to dedicated receive buffer (`buffer 1`), `tc 6` `strict` |
| Host (ToS) | `cma_roce_tos -d <rdma_dev> -p 1` | Returns `106` (`DSCP 26 + ECT(0)`) |
| Host counters | `ethtool -S <iface> \| grep -iE 'prio3_pause\|rx_pause\|tx_pause\|rx_discards\|out_of_buffer'` | Confirm pause counters increment only during congestion and discards remain `0` |

*Note:* On `ConnectX` (`mlx5`) NICs, enabling PFC on `P3` splits the shared receive buffer so `P3` receives its own dedicated buffer index (visible in the `PFC configuration: buffer` row and `Receive buffer size (bytes)` line of `mlnx_qos`).

## 8. Common Failure Scenarios

1. **Head-of-Line (HOL) Blocking**: One congested destination pauses an entire `TC 3` queue on an ingress port, stalling healthy flows destined for uncongested egress ports.
2. **PFC Deadlock**: A cycle of switches each pauses its neighbor while waiting for the neighbor to resume — throughput collapses to **0**.
3. **PFC Pause Storm**: A faulty or hung RNIC transmits continuous PAUSE frames, propagating backpressure across a leaf-spine tree.
4. **Insufficient Headroom**: Long optical cables (e.g., 100 m+) exceed the headroom sized for a `3 m` DAC/MMF profile, causing silent drops *even with PFC enabled*.
5. **Trust-Mode Mismatch (`pcp` on Untagged Ports)**: Hosts send untagged frames with `DSCP 26`, but a NIC or switch left in `trust pcp` classifies them as `P0/TC0` — bypassing PFC protection entirely and suffering lossy drops under load.
6. **DCBX Overwrite Conflict**: An engineer configures `mlnx_qos` manually while `lldpad` is running with `willing=yes`, only for the next LLDP advertisement cycle to silently revert PFC/ETS settings.
7. **CNP Mapped to Paused Priority**: If CNPs (`DSCP 48`) accidentally share `P3/TC3` instead of unpaused strict-priority `P6/TC6`, PFC pauses freeze congestion feedback itself.

## 9. Troubleshooting Methodology

1. Check **PFC Rx/Tx pause counters** and **buffer drops** on every port along the affected leaf/spine path.
2. Walk **upstream from the affected job toward the port with the highest sustained Tx PAUSE rate** (pause origin). A healthy intermediate switch receives pauses and reflects them; the origin transmits pauses without receiving them.
3. Verify whether **PFC Watchdog** tripped (intentionally drops packets on a persistently paused queue to break a deadlock and logs a recovery event).
4. Cross-check **optical cable lengths** against the `cable-length` headroom profile, verify `trust-mode dscp` and `cma_roce_tos` on hosts, and confirm **ECN marking counters** increment *before* PFC pauses accumulate.

## 10. Design Trade-Offs

- **PFC + ECN/DCQCN** (recommended): ECN slows senders softly; PFC acts only as an emergency safety net.
- **Automatic vs. Manual Buffer Tuning**: Automatic `cable-length`-based sizing is safer across firmware/ASIC upgrades; manual `port-buffer`/`xoff`/`xon` overrides risk starving headroom or holding pauses too long.
- **PFC Watchdog**: Breaks catastrophic deadlocks by dropping/recovering stuck queues, trading brief packet loss for fabric survival.
- **Lossy RoCE / UEC LLR**: Avoids hop-by-hop pause propagation entirely when hardware supports fine-grained link-layer retry.

## 11. Interview Questions and Answers

1. **Why is PFC applied on ingress while ECN is applied on egress?**  
   PFC must protect the receiving port's ingress buffer *and* signal the immediately connected upstream sender; ECN inspects egress queue build-up just before packets leave toward the bottleneck link.
2. **What happens if a PFC watchdog times out?**  
   The switch logs an event, stops honoring pause frames for that queue temporarily (often dropping stuck packets to drain the deadlock), and restores normal PFC after a recovery interval.
3. **Why is PFC pause storm tracing done hop-by-hop?**  
   Because every intermediate switch faithfully reflects backpressure; the root cause is the *uncongested origin* (often a bad RNIC or misbehaving host) issuing PAUSE frames while receiving none.
4. **Why must CNP traffic never use a PFC-enabled priority?**  
   CNPs tell congested senders to slow down. If CNPs share a paused queue, backpressure delays or stalls the very feedback needed to drain the congestion.

## 12. References

- **IEEE 802.1Qbb** — *Priority-based Flow Control*
- **IEEE 802.1Qaz** — *Enhanced Transmission Selection (ETS) & DCBX*
- **NVIDIA Cumulus Linux 5.15 Documentation** — *RoCE Lossless Configuration, PFC Watchdog & Buffer Pools*
- **NVIDIA DOCA / OFED User Manual** — *`mlnx_qos`, `cma_roce_tos`, and DCBX Configuration*
