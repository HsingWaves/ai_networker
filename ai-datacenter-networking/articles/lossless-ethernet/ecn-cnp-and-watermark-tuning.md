# ECN, CNP, and Buffer Watermark Tuning

> **Evidence Labels**: Protocol rules follow **RFC 3168** and **IBTA Annex A17**. Commands marked **[Verified — Cumulus Linux 5.15 / Spectrum & DOCA-OFED (`mlx5`)]** reflect validated CLI syntax and observed readback behavior; generic vendor tuning guidance is **[Illustrative — Verify Against Target Switch/OFED Version]**.

## 1. Overview

**Explicit Congestion Notification (ECN, RFC 3168)** allows Ethernet switches to signal congestion *without dropping packets*, enabling RoCEv2 endpoints to throttle smoothly via **Congestion Notification Packets (CNP, BTH Opcode `0x81`)** before PFC ever activates.

## 2. Problem Statement

Relying purely on PFC causes HOL blocking, deadlocks, and pause storms during sustained many-to-one **incast** bursts in AI training. ECN keeps queue occupancy low and predictable by pushing congestion control back to the endpoints.

## 3. Technical Background

In IPv4/IPv6 headers, the 8-bit ToS / Traffic Class byte combines **DSCP (upper 6 bits)** and **ECN (lower 2 bits)**:

| ECN Value (Binary / Hex) | Name | Meaning |
| :--- | :--- | :--- |
| `00` / `0x0` | **Not-ECT** | Packet does not support ECN (cannot be marked `CE`) |
| `10` / `0x2` | **ECT(0)** | ECN-Capable Transport — standard in production RoCEv2 |
| `01` / `0x1` | **ECT(1)** | Alternate ECN-capable codepoint (less common in standard RoCEv2) |
| `11` / `0x3` | **CE** | **Congestion Experienced** — stamped by the switch on egress congestion |

**ToS `106` bit breakdown (standard RoCEv2 default):**
- Before congestion: `106` = `011010 10`₂ → **`DSCP 26`** (`011010`) + **`ECT(0)`** (`10`).
- After switch marks `CE`: `107` = `011010 11`₂ → **`DSCP 26`** (unchanged) + **`CE`** (`11`).

Two conditions are **both** required for a switch to stamp `CE`:
1. ECN is enabled on the packet's egress traffic class (e.g., `enabled-tc 0,3` in the Cumulus lossless template).
2. The packet itself carries `ECT(0)` or `ECT(1)`. Ordinary UDP carrying `Not-ECT (00)` is **not** marked `CE` even when traversing an ECN-enabled queue like `TC0`.

## 4. Architecture

```mermaid
flowchart LR
    Q["Egress Queue Depth"] --> K1["< Kmin<br/>0% CE Mark"]
    Q --> K2["Kmin .. Kmax<br/>Probabilistic CE (0% -> Pmax)"]
    Q --> K3["> Kmax<br/>100% CE Mark"]
    K3 -.->|"Must sit BELOW"| PFC["PFC XOFF Threshold<br/>(Last-Resort Pause)"]
```

## 5. How It Works

1. **Sender (Reaction Point, RP)** transmits RoCEv2 data marked `ToS 106` (`DSCP 26`, `ECT(0)`), classified into `P3 → TC3`.
2. **Switch Egress Marking (WRED/RED)**: When egress queue depth crosses `Kmin` (`min-threshold`), the switch probabilistically rewrites the ECN bits from `10` to `11` (`CE`). Probability ramps with occupancy up to `probability` (typically `100%`) at `Kmax` (`max-threshold`). In lossless RoCE queues, **ECN marking is enabled** while **RED packet dropping is disabled** (`"ecn": "enable", "red": "disable"`).
3. **Receiver (Notification Point, NP)** sees `CE` and emits a **CNP** (`UDP 4791`, **BTH Opcode `0x81`**, `DSCP 48` / `PCP 6` when VLAN-tagged) targeting the sender's congested QP. Because CNPs are rate-limited by the NIC, multiple CE marks do **not** trigger a 1:1 CNP response.
4. **Control-Plane Separation**: CNPs enter `P6 → TC6` with **strict-priority scheduling** and **PFC disabled**, ensuring congestion feedback returns even while data queues are saturated.
5. **Sender Rate Reduction**: The sender **RP** receives the CNP and reduces its injection rate per DCQCN, then gradually recovers as queue buildup drains.

## 6. Configuration Examples

**[Verified — Cumulus Linux 5.15 / Spectrum ASIC — ECN Thresholds]**
```shell
# Manually tune global WRED/ECN thresholds (in bytes) for TC0 and TC3.
# Example values shown illustrate syntax; adjust for link speed and burst profile.
nv set qos congestion-control default-global traffic-class 0,3 min-threshold 40000
nv set qos congestion-control default-global traffic-class 0,3 max-threshold 200000
nv set qos congestion-control default-global traffic-class 0,3 probability 100
nv config apply
```

> **Hardware Granularity Caveat (Observed on SN2700 / Cumulus Linux 5.15):**
> `nv show qos roce` displays base-1024 human-readable values (e.g., `min-threshold 146.48 KB`, `max-threshold 1.43 MB`, corresponding to `150000` / `1500000` bytes). Querying the interface in JSON reveals the actual hardware-aligned byte values (`153600` / `1505280` bytes) because of **ASIC granularity rounding**, not simple unit conversion.

**[Verified — Linux / ConnectX Host (`cma_roce_tos`)]**
```bash
# Read current default RDMA-CM ToS on port 1
cma_roce_tos -d <rdma_dev> -p 1

# Set default ToS to 106 (DSCP 26 + ECT(0)) for newly created RDMA-CM connections
cma_roce_tos -d <rdma_dev> -p 1 -t 106
```

## 7. Verification Commands

**[Verified — Switch Readbacks (Cumulus Linux 5.15)]**
```shell
# Summary of RoCE QoS, ECN thresholds, and enabled TCs
nv show qos roce

# Exact hardware-rounded ECN/RED parameters in JSON (bytes)
nv -o json show interface <swp> qos congestion-control
```
Example JSON output excerpt (`swp`, `TC0` and `TC3` both show `ecn: enable`, `red: disable`):
```json
{
  "traffic-class": {
    "3": {
      "ecn": "enable",
      "max-threshold": 1505280,
      "min-threshold": 153600,
      "probability": 100,
      "red": "disable"
    }
  }
}
```

**[Verified — Host NP/RP & Firmware CNP Verification]**
```bash
# Receiver (Notification Point) enable state and CNP DSCP/PCP markings
cat /sys/class/net/<iface>/ecn/roce_np/enable/3
cat /sys/class/net/<iface>/ecn/roce_np/cnp_dscp
cat /sys/class/net/<iface>/ecn/roce_np/cnp_802p_prio

# Sender (Reaction Point) enable state
cat /sys/class/net/<iface>/ecn/roce_rp/enable/3

# Firmware CNP defaults (non-volatile)
mlxconfig -d <pci_addr> q | grep -E 'CNP_(DSCP|802P_PRIO)_P[12]'
```

Expected values in a standard `DSCP 26 / 48` deployment: `NP=1`, `RP=1`, `CNP_DSCP=48`, `CNP_PCP=6`.

**[Illustrative — Counters & Packet Capture]**
- **Switch**: Check egress `ECN marked` counters per port/queue under load (exact CLI varies by NOS release).
- **Host (`mlx5` / `ethtool`)**: `ethtool -S <iface> | grep -iE 'cnp|ecn'` (verify `np_ecn_marked_roce_packets` / `np_cnp_sent` on receiver and `rp_cnp_handled` on sender; exact counter names vary by DOCA/OFED release).
- **Wireshark**: Filter `udp.port == 4791 && ip.dsfield.ecn == 3` for `CE`-marked frames, and `infiniband.bth.opcode == 0x81` for CNPs.

## 8. Common Failure Scenarios

1. **`Kmin` Too Low**: Premature `CE` marking throttles healthy elephant flows, leaving links underutilized.
2. **`Kmin`/`Kmax` Too High (≥ PFC)**: Queue hits PFC `XOFF` before ECN/CNP can react, causing pause storms.
3. **CNP Packets Dropped or Delayed**: If CNPs share the congested lossless queue without strict priority (or with PFC enabled on `TC6`), feedback stalls and senders keep blasting.
4. **Host ECN Disabled (`Not-ECT 00`)**: Switches cannot legally mark non-ECT packets with `CE`, silently disabling DCQCN.
5. **RED Dropping Enabled Accidentally**: Enabling `red` instead of pure `ecn` on a lossless RoCE queue causes silent drops and RDMA retransmission collapse.

## 9. Troubleshooting Methodology

1. Confirm sender packets carry `ECT(0)` (`ip.dsfield.ecn == 2`) or `ECT(1)` (`1`) in packet capture and check `cma_roce_tos` / explicit app ToS flags.
2. Confirm switch egress `ECN marked` counters increment during an incast load test (`perftest` N-to-1) and verify `red` is `disable` on the RoCE TC.
3. Confirm receiver `NP=1` emits CNPs (`tx`/`np_cnp_sent`) and sender `RP=1` handles them (`rx`/`rp_cnp_handled`).
4. Confirm CNPs carry `DSCP 48` and traverse unpaused `strict-priority` `TC6`.
5. Tune **one threshold at a time**, comparing small-message latency, sustained throughput, and PFC pause count.

## 10. Design Trade-Offs

| Parameter Shift | Bandwidth Utilization | Latency / Queue Depth | PFC Pause Risk |
| :--- | :--- | :--- | :--- |
| Lower `Kmin`/`Kmax` | May drop slightly | Very low, smooth | Minimal |
| Higher `Kmin`/`Kmax` | High (allows larger bursts) | Higher tail latency | Increases sharply |

## 11. Interview Questions and Answers

1. **What exact field does the switch modify for ECN, and does it break ICRC?**  
   The 2-bit ECN field inside the IP header (e.g., `ToS 106` → `107`). RoCEv2's `ICRC` masks mutable transit fields (including TTL and ECN/TOS), so marking `CE` does **not** invalidate `ICRC`.
2. **Who generates a CNP packet, and how is it scheduled?**  
   The **receiver RNIC (NP)** generates CNPs — never the switch. CNPs are typically marked `DSCP 48` and mapped to a separate **strict-priority, non-PFC** queue (`TC6`) so feedback bypasses congested data.
3. **Why might `nv show qos roce` and `nv -o json show interface <swp> qos congestion-control` report slightly different byte thresholds?**  
   `nv show qos roce` prints base-1024 converted target values, while the per-interface JSON readback shows the actual bytes programmed into ASIC memory after **hardware granularity rounding**.
4. **How do you size `Kmin` and `Kmax` for 400G AI fabrics?**  
   Start from vendor/chip baseline (e.g., Spectrum ASIC defaults), then validate under realistic many-to-one incast traffic — balancing low PFC pauses against >95% line-rate throughput.

## 12. References

- **IETF RFC 3168** — *The Addition of Explicit Congestion Notification (ECN) to IP*
- **IBTA Annex A17** — *RoCEv2 CNP Format (`0x81`)*
- **NVIDIA Cumulus Linux 5.15 Documentation** — *ECN / WRED Configuration & RoCE Templates*
- **NVIDIA DOCA / OFED User Manual** — *`cma_roce_tos`, `roce_np`/`roce_rp` sysfs Controls, and `mlxconfig`*
