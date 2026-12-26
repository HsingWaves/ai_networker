# RoCEv2 Host Preparation and NIC Tuning

> **Evidence Labels**: Protocol behaviors follow public standards (IBTA Annex A17, RFC 3168, IEEE 802.1Qbb, IEEE 802.1Qaz). CLI commands and flags verified against NVIDIA DOCA-OFED 3.2.x (`OFED-internal-25.10`), `rdma-core`, and Cumulus Linux 5.15 are marked **`[Verified]`**. Sample terminal outputs and RFC 1918 topologies are marked **`[Illustrative]`** and sanitized for public reference. No fabricated benchmark results are reported.

---

## 1. Overview & Problem Statement

Deploying **RoCEv2** over Ethernet switches is only half of building a lossless AI or storage fabric. In practice, a large fraction of production RoCEv2 bring-up failures, silent performance regressions, and congestion-control storms originate on the **host**, not on the switch.

When a host NIC is misconfigured, the symptoms are often deceptive:
- Standard `ping` and TCP tests succeed at line rate, while RDMA Verbs traffic silently falls back to lossy best-effort queues (`TC0`) and drops under incast.
- An application passes the wrong GID index, causing queue-pair (QP) creation failures or routing RoCEv1 frames across a Layer-3 boundary.
- A background `lldpad` daemon wakes up after reboot or link flap and silently overwrites carefully tuned manual `mlnx_qos` settings.
- A PCIe link trains at a downgraded width or speed, or PCIe Access Control Services (ACS) forces peer-to-peer DMA traffic up to the CPU root complex, throttling GPU-to-NIC throughput long before the wire is saturated.

This guide provides a structured, production-oriented workflow for preparing a Linux host and tuning an NVIDIA ConnectX RNIC for RoCEv2: from hardware, PCIe, NUMA, IOMMU, and ACS checks, through driver and four-layer device identification, to DSCP/ToS marking, QoS/PFC/ETS configuration, firmware CNP verification, DCBX vs. OS-controlled operations, and systematic troubleshooting.

---

## 2. Host-Side RoCEv2 Architecture

A RoCEv2-capable host bridges user-space applications (such as NCCL, `perftest`, or NVMe-oF initiators/targets) directly to the physical Ethernet fabric through four logical layers of device identity and a kernel-bypass control/data plane.

```mermaid
flowchart TB
    subgraph CPU["Host CPU Socket & Memory"]
        APP["Application<br/>(NCCL / perftest / NVMe-oF)"]
        VERBS["User-Space Verbs & RDMA CM<br/>(libibverbs / librdmacm / rdma-core)"]
        DRV["Kernel Stack & Driver<br/>(DOCA-OFED: mlx5_core, mlx5_ib, ib_uverbs)"]
        MEM["Host DRAM / GPU HBM<br/>(NUMA-Local Memory)"]
    end

    subgraph PCIE["PCIe Subsystem (Same NUMA Node)"]
        RC["PCIe Root Complex / Switch<br/>(IOMMU & ACS Configured)"]
    end

    subgraph NIC["RNIC (e.g., ConnectX Family)"]
        HW["Hardware Offload Engine<br/>(QP Context, BTH/UDP/IP Encap,<br/>DCQCN RP/NP, PFC, ICRC)"]
        GID["Four-Layer Identity<br/>PCIe BDF -> Netdev -> RDMA Port -> GID[idx]"]
        PORT["Physical Ethernet Port<br/>(SFP28 / QSFP28 / QSFP-DD / OSFP)"]
    end

    subgraph FAB["Leaf Switch Fabric"]
        SW["Lossless Ethernet Switch<br/>(DSCP Trust, PFC P3, ECN TC3,<br/>Strict-Priority CNP TC6)"]
    end

    APP -->|"Control & MR Reg"| VERBS
    VERBS -->|"Doorbell / Kernel Bypass Data Path"| HW
    VERBS -.->|"Slow Path: QP Setup / CM"| DRV
    DRV -->|"Configures Queues, QoS, GIDs"| HW
    MEM <-->|"Zero-Copy DMA (GPUDirect / Host RDMA)"| RC
    RC <-->|"PCIe Gen3/4/5/6"| HW
    HW --- GID
    HW --> PORT
    PORT <-->|"RoCEv2 UDP/4791 + PFC/ECN/CNP"| SW
```

### The Four-Layer NIC Mapping

Engineers frequently lose time debugging because the **same physical NIC** carries four different identifiers depending on which tool is queried:

| Layer | Identifier Example `[Illustrative]` | Primary Query Tool | What It Represents |
| :--- | :--- | :--- | :--- |
| **1. Physical / PCIe** | `0000:03:00.0` (`15b3:1015`) | `lspci -nn`, `lspci -vv` | PCIe Bus/Device/Function (BDF), vendor/device ID, link width/speed, NUMA node |
| **2. Linux Netdev** | `ens64np0` (`192.0.2.10/24`, MTU `9000`) | `ip -br link/addr`, `ethtool` | OS Ethernet interface, MAC address, IPv4/IPv6 addressing, netdev MTU, QoS target |
| **3. RDMA Device / Port** | `rocep3s0/1` (`ACTIVE`, `LINK_UP`) | `ibv_devinfo`, `rdma link show`, `ibdev2netdev` | Verbs HCA name, port index, RDMA state, `max_mtu`/`active_mtu` (`4096`) |
| **4. GID (Addressing)** | `GID[3]` (`::ffff:192.0.2.10`, `RoCE v2`) | `show_gids`, `/sys/class/infiniband/...` | 128-bit global identifier combining RoCE version (v1 vs. v2) and IP/link-local address |

> **Why Persistent RDMA Naming Matters**: Default enumeration names such as `mlx5_0` and `mlx5_1` depend on PCIe scan order and can shift after driver updates, kernel upgrades, or hardware swaps. Modern `rdma-core` deployments use `udev` rules invoking `rdma_rename %k NAME_PCI` so a RoCE device at `0000:03:00.0` consistently appears as `rocep3s0` (with an `f0`/`f1` suffix for multi-function devices).

---

## 3. Hardware, PCIe, NUMA, IOMMU & ACS Checklist

Before installing drivers or touching QoS knobs, validate the physical and platform foundation. A perfectly tuned RoCEv2 stack cannot compensate for a mis-seated riser card, a cross-socket DMA path, or hypervisor misconfiguration.

| Check Item | Target State | Why It Matters | Verification / Action |
| :--- | :--- | :--- | :--- |
| **PCIe Slot & Link Training** | `LnkSta` matches `LnkCap` (e.g., `Speed 16GT/s, Width x16` or card spec) | A downgraded width (e.g., `x8` instead of `x16`) or generation cuts peak DMA bandwidth in half and stalls line-rate NICs | `lspci -vv -s <BDF> \| grep -E 'LnkCap:\|LnkSta:'` |
| **PCIe MaxReadReq / MaxPayload** | Check BIOS/driver defaults (`MaxPayload` matches switch/root complex capability) | Oversized mismatches or tiny `MaxReadReq` settings increase PCIe transaction overhead during large RDMA reads/writes | `lspci -vv -s <BDF> \| grep -E 'DevCap:\|DevCtl:'` |
| **NUMA Affinity** | RNIC and paired GPU/application share the same NUMA socket | Crossing UPI/Infinity Fabric interconnects adds latency and contends with inter-socket memory traffic | `cat /sys/bus/pci/devices/<BDF>/numa_node` and `nvidia-smi topo -m` |
| **IOMMU (VT-d / AMD-Vi)** | **Enabled** for VM passthrough / SR-IOV; tuned (`pt` / passthrough mode) where bare-metal DMA overhead is sensitive | Required for isolated VM device assignment; on bare metal, strict translation tables can add IOTLB overhead | BIOS/UEFI VT-d/AMD-Vi; kernel cmdline `intel_iommu=on iommu=pt` (or AMD equivalent) |
| **PCIe ACS (Access Control Services)** | **Disabled** on PCIe switches for bare-metal GPUDirect RDMA P2P; **enabled** where strict VM isolation is required | Active ACS redirects GPU↔RNIC peer-to-peer DMA up to the CPU root complex instead of taking the direct PCIe switch shortcut | `lspci -vvv \| grep -i acsctl` (check `SrcValid-`, `ReqRedir-`, `CmpltRedir-` for P2P) |
| **Above 4G Decoding & MMIO** | Enabled in BIOS/UEFI (especially for GPUs/DPUs and PCIe passthrough) | Gives large BARs (GPUs, BlueField DPUs) sufficient 64-bit MMIO address space | BIOS/UEFI; for hypervisors, enable 64-bit MMIO and reserve guest memory |
| **Optical Transceivers & FEC** | Zero post-FEC (`Effective`) errors; `Link Down Counter: 0`; balanced per-lane pre-FEC errors | Dirty or loose optics often show clean post-FEC BER while throwing intermittent link drops and high skew on a single lane | `mlxlink -d <BDF> -m -e -c` |

> **Virtualization / Passthrough Note**: When passing physical NIC ports or GPUs through to VMs (e.g., lab clusters or virtualized compute), power off the guest before modifying PCIe passthrough, lock/reserve 100% of guest memory (`Reserve all guest memory`), enable `Above 4G Decoding`, and configure `EFI` firmware with 64-bit MMIO (`pciPassthru.use64bitMMIO = TRUE` on ESXi) when attaching GPUs.

---

## 4. Driver & Tooling Verification

NVIDIA has replaced standalone `MLNX_OFED` releases with **DOCA-Host**, which offers modular installation profiles such as `doca-all`, `doca-networking`, `doca-ofed`, `doca-roce`, and `doca-host-basic`. For hosts that need RDMA drivers, `mlx5` kernel modules, user-space Verbs libraries, and diagnostic/QoS tools without full DPU development SDKs, **`doca-ofed`** is the standard drop-in equivalent to legacy `MLNX_OFED`.

### 4.1 Verify DOCA-OFED Version & Tooling Presence

**`[Verified]`** Run the package and OFED checks along with verifying diagnostic binaries exist:

```bash
# Check installed DOCA-OFED package version (Debian/Ubuntu) and internal OFED release
dpkg-query -W -f='${Package}=${Version}\n' doca-ofed
ofed_info -s

# Verify core RDMA, QoS, DCBX, firmware, and link-diagnostic utilities
for tool in rdma ibv_devinfo ibdev2netdev show_gids mlxlink mlnx_qos lldptool \
            cma_roce_tos mlxconfig ib_write_bw ib_write_lat ib_send_bw ib_send_lat; do
  command -v "$tool" || echo "MISSING: $tool"
done
```

**`[Illustrative]`** Expected output on a prepared Ubuntu host running DOCA 3.2.x:

```text
doca-ofed=3.2.3-019000
OFED-internal-25.10-3.1.8:
/usr/bin/rdma
/usr/bin/ibv_devinfo
/usr/sbin/ibdev2netdev
/usr/bin/show_gids
/usr/bin/mlxlink
/usr/bin/mlnx_qos
/usr/sbin/lldptool
/usr/bin/cma_roce_tos
/usr/bin/mlxconfig
/usr/bin/ib_write_bw
/usr/bin/ib_write_lat
/usr/bin/ib_send_bw
/usr/bin/ib_send_lat
```

### 4.2 Inspect PCIe Identity & Link Negotiation (`lspci -vv`)

**`[Verified]`** Identify NVIDIA/Mellanox adapters with numeric vendor:device IDs, then verify negotiated link speed/width:

```bash
# List PCIe addresses and numeric vendor:device IDs (15b3 = Mellanox/NVIDIA Networking)
lspci -nn | grep -iE 'nvidia|mellanox'

# Inspect PCIe link capability vs. negotiated status for a specific RoCE NIC
lspci -vv -s 0000:03:00.0 | grep -E 'LnkCap:|LnkSta:|NUMA'
```

**`[Illustrative]`** Sample output:

```text
03:00.0 Ethernet controller [0200]: Mellanox Technologies MT27710 Family [ConnectX-4 Lx] [15b3:1015]
03:01.0 Infiniband controller [0207]: Mellanox Technologies MT27800 Family [ConnectX-5] [15b3:1017]
        LnkCap: Port #0, Speed 8GT/s, Width x8, ASPM not supported
        LnkSta: Speed 8GT/s (ok), Width x8 (ok)
```

*(For modern 200G/400G/800G ConnectX-6 Dx / ConnectX-7 / ConnectX-8 SuperNICs, confirm `LnkSta` matches the higher `16GT/s` PCIe Gen4, `32GT/s` Gen5, or `64GT/s` Gen6 capability and full lane width `x16`.)*

### 4.3 Verify Netdev-to-RDMA Mapping, Link State & MTU

**`[Verified]`** Confirm how the Linux netdev binds to the RDMA device and verify that both Ethernet and RDMA MTUs are active:

```bash
# Map RDMA devices to Linux network interfaces
ibdev2netdev

# Check RDMA port state, physical link state, and bound netdev
rdma link show rocep3s0/1

# Check RDMA link layer and active/max MTU
ibv_devinfo -d rocep3s0 | grep -E 'hca_id|max_mtu|active_mtu|link_layer|state'

# Confirm host Ethernet MTU (persist via Netplan / NetworkManager across reboots)
cat /sys/class/net/ens64np0/mtu
```

**`[Illustrative]`** Sample output:

```text
rocep3s0 port 1 ==> ens64np0 (Up)
link rocep3s0/1 state ACTIVE physical_state LINK_UP netdev ens64np0
hca_id:	rocep3s0
			state:			PORT_ACTIVE (4)
			max_mtu:		4096 (5)
			active_mtu:		4096 (5)
			link_layer:		Ethernet
9000
```

### Understanding the Three MTU Tiers

A common point of confusion during host preparation is why three different MTU numbers appear in the same deployment:

| Location | Typical Value | Who Sets It | Explanation |
| :--- | :---: | :--- | :--- |
| **Host Ethernet netdev** | `9000` | OS (Netplan / `nmcli` / `ip link`) | IP payload + IP header capacity; excludes L2 Ethernet header/FCS |
| **Switch data port** | `9216` | Switch NOS (e.g., Cumulus Linux default) | Forwarding headroom above host `9000`; recalculate if adding VXLAN/tunnel headers |
| **RDMA port (`active_mtu`)** | `4096` | Derived automatically by `mlx5` driver | Maximum single RDMA packet payload (Verbs enum `5`); valid tiers are `256`/`512`/`1024`/`2048`/`4096` |

Verify end-to-end jumbo-frame traversal with Don't Fragment (`-M do`):

**`[Verified]`**
```bash
# 8972 payload + 20 IPv4 + 8 ICMP = 9000-byte unfragmented IP packet
ping -c 2 -W 1 -M do -s 8972 192.0.2.11
```

### 4.4 Inspect the GID Table (`show_gids` / `sysfs`)

**`[Verified]`** Query the port's Global Identifier table to locate the exact **RoCEv2** entry bound to the data-plane IPv4 address:

```bash
# Standard DOCA-OFED / rdma-core helper
show_gids

# Equivalent script-safe sysfs inspection (no external parser needed)
for i in 0 1 2 3 4 5; do
  gid=$(cat /sys/class/infiniband/rocep3s0/ports/1/gids/$i 2>/dev/null)
  type=$(cat /sys/class/infiniband/rocep3s0/ports/1/gid_attrs/types/$i 2>/dev/null)
  ndev=$(cat /sys/class/infiniband/rocep3s0/ports/1/gid_attrs/ndevs/$i 2>/dev/null)
  if [ -n "$gid" ] && [ "$gid" != "0000:0000:0000:0000:0000:0000:0000:0000" ]; then
    echo "GID[$i]: $gid | $type | $ndev"
  fi
done
```

**`[Illustrative]`** Sample output for host IP `192.0.2.10` (hex `c000:020a`):

```text
GID[0]: fe80:0000:0000:0000:0202:c9ff:fe00:0004 | IB/RoCE v1 | ens64np0
GID[1]: fe80:0000:0000:0000:0202:c9ff:fe00:0004 | RoCE v2    | ens64np0
GID[2]: 0000:0000:0000:0000:0000:ffff:c000:020a | IB/RoCE v1 | ens64np0
GID[3]: 0000:0000:0000:0000:0000:ffff:c000:020a | RoCE v2    | ens64np0
```

- `GID[0]` / `GID[1]`: MAC-derived IPv6 link-local entries for RoCEv1 and RoCEv2.
- `GID[2]` / `GID[3]`: IPv4-mapped entries (`::ffff:<IPv4>`) for RoCEv1 and RoCEv2.
- **Selection rule**: For IPv4 RoCEv2, pass index **`3`** (e.g., `ib_write_bw -x 3` or `NCCL_IB_GID_INDEX=3`). Never assume index `3` blindly across every server—always confirm after adding secondary IPs, VLAN subinterfaces, or replacing NICs.

---

## 5. RoCEv2 ToS/DSCP, QoS & Buffer Configuration

A lossless RoCEv2 fabric requires **exact agreement** between host packet marking, NIC transmit/receive queues, and switch QoS policy. A widely adopted three-queue design isolates traffic classes cleanly:

| Traffic Type | IP Marking | Priority | Egress TC | Scheduling | PFC | ECN |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: |
| **RoCEv2 Data** | `DSCP 26` + `ECT(0)` (**`ToS 106`**) | `P3` | `TC3` | `ETS 50%` | **Enabled** | **Enabled** (marks `CE` on congestion) |
| **CNP Feedback** | `DSCP 48` | `P6` | `TC6` | **`strict-priority`** | Disabled | N/A |
| **Best-Effort TCP/UDP** | `DSCP 0` + `Not-ECT` (`ToS 0`) | `P0` | `TC0` | `ETS 50%` | Disabled | Enabled on queue, ignored by `Not-ECT` packets |

### 5.1 ToS 106 Bit Layout (RFC 2474 / RFC 3168)

The IPv4 Type of Service (ToS) byte combines the 6-bit **DSCP** field and the 2-bit **ECN** field:

```text
ToS 106 (binary: 011010 10)
                 └────┘ └┘
                  DSCP  ECN
                  = 26  = 10 (ECT(0): ECN-Capable Transport)

When switch queue crosses WRED threshold -> marks CE:
ToS 107 (binary: 011010 11)
                 └────┘ └┘
                  DSCP  ECN
                  = 26  = 11 (CE: Congestion Experienced)
```

*(Note: `DSCP 26` shifted left by 2 bits is `26 × 4 = 104`. Adding `ECT(0)` (`2`) gives `106`. By contrast, ordinary best-effort traffic with `ECN = 00` (`Not-ECT`) will **never** be CE-marked by a switch, even if ECN is enabled on its egress queue.)*

### 5.2 Mode A: OS-Controlled Manual QoS (`mlnx_qos`)

Use OS-controlled mode when host QoS is pushed via Ansible/configuration management or when debugging without DCBX auto-negotiation. **Always stop `lldpad` first** so it cannot overwrite manual settings.

**`[Verified]`**
```bash
# 1. Stop LLDP/DCBX daemon and select OS-controlled DCBX mode on the RNIC
systemctl stop lldpad.service lldpad.socket
mlnx_qos -i ens64np0 --dcbx=os

# 2. Flush old DSCP mappings, classify DSCP 26->P3 (RoCE) and DSCP 48->P6 (CNP), trust DSCP
mlnx_qos -i ens64np0 --dscp2prio=flush
mlnx_qos -i ens64np0 --dscp2prio=set,26,3
mlnx_qos -i ens64np0 --dscp2prio=set,48,6
mlnx_qos -i ens64np0 --trust=dscp

# 3. Map P3->TC3, P6->TC6, others->TC0; set TC6 strict-priority and 50/50 ETS for TC0/TC3
mlnx_qos -i ens64np0 \
  --prio_tc=0,0,0,3,0,0,6,0 \
  --tsa=ets,ets,ets,ets,ets,ets,strict,ets \
  --tcbw=50,0,0,50,0,0,0,0

# 4. Enable PFC pause frames ONLY on Priority 3
mlnx_qos -i ens64np0 --pfc=0,0,0,1,0,0,0,0

# 5. Set default RDMA-CM ToS for newly created connections (DSCP 26 + ECT(0))
cma_roce_tos -d rocep3s0 -p 1 -t 106
```

**`[Verified]`** Read back and confirm the active NIC configuration:

```bash
mlnx_qos -i ens64np0
cma_roce_tos -d rocep3s0 -p 1
```

**`[Illustrative]`** Expected readback:

```text
DCBX mode: OS controlled
Priority trust state: dscp
dscp2prio mapping:
        prio:3 dscp:26,
        prio:6 dscp:48,
Receive buffer size (bytes): 130944,130944,0,0,0,0,0,0,max_buffer_size=262016
Cable len: 7
PFC configuration:
        priority   0   1   2   3   4   5   6   7
        enabled    0   0   0   1   0   0   0   0
        buffer     0   0   0   1   0   0   0   0
tc: 0 ratelimit: unlimited, tsa: ets, bw: 50%
        priority:  0 1 2 4 5 7
tc: 3 ratelimit: unlimited, tsa: ets, bw: 50%
        priority:  3
tc: 6 ratelimit: unlimited, tsa: strict
        priority:  6
106
```

Notice the **receive buffer allocation**: enabling PFC on `P3` automatically carves out a dedicated receive buffer (`buffer 1`, `130,944` bytes) isolated from the lossy priorities on `buffer 0` (`130,944` bytes). On short-reach links, ETS bandwidth weights (`50%`/`50%`) are **not** hard rate caps—either queue can consume idle link bandwidth when the other is quiet.

### 5.3 Mode B: IEEE DCBX Auto-Learning (`lldpad` / `lldptool`)

On a switch running Cumulus Linux 5.15 with the RoCE lossless template (`nv set qos roce state enabled`, `nv set qos roce mode lossless`, `nv set qos pfc default-global switch-priority 3`), the switch advertises IEEE 802.1Qaz **PFC**, **ETS-CFG**, **ETS-REC**, and **APP** (`UDP 4791 -> P3`) TLVs with `Willing: no`.

In DCBX auto-learning mode, the host runs `lldpad` with `willing=yes` to accept PFC and ETS recommendations from the switch. **Note**: Host `trust=dscp`, `dscp2prio` mappings, `cma_roce_tos`, `NP`/`RP` ECN enablement, IP addresses, and MTU remain **locally configured**—DCBX does not push those parameters.

**`[Verified]`** Start `lldpad` and configure IEEE DCBX TLVs on the data interface:

```bash
systemctl start lldpad

# Enable LLDP Tx/Rx on the data interface
lldptool -L -i ens64np0 adminStatus=rxtx

# Advertise willingness to adopt switch PFC and ETS recommendations
lldptool -T -i ens64np0 -V PFC enableTx=yes willing=yes enabled=none
lldptool -T -i ens64np0 -V ETS-CFG enableTx=yes willing=yes
lldptool -T -i ens64np0 -V ETS-REC enableTx=yes
lldptool -T -i ens64np0 -V APP enableTx=yes
```

**`[Verified]`** After one LLDP advertisement cycle (~30 seconds), inspect peer TLVs received from the switch:

```bash
lldptool -t -n -i ens64np0 -V PFC
lldptool -t -n -i ens64np0 -V ETS-CFG
lldptool -t -n -i ens64np0 -V ETS-REC
lldptool -t -n -i ens64np0 -V APP
```

**`[Illustrative]`** Expected peer advertisements from the switch:

```text
IEEE 8021QAZ PFC TLV
        Willing: no
        PFC capable traffic classes: 8
        PFC enabled: 3
IEEE 8021QAZ ETS Configuration TLV
        Willing: no
        PRIO_MAP: 0:0 1:0 2:0 3:3 4:0 5:0 6:6 7:0
        TC Bandwidth: 50% 0% 0% 50% 0% 0% 0% 0%
        TSA_MAP: 0:ets 1:ets 2:ets 3:ets 4:ets 5:ets 6:strict 7:ets
IEEE 8021QAZ APP TLV
        App#    0       Prio 3  Sel 3  P-ID   UDP or DCCP Port: 4791
```

Always confirm with `mlnx_qos -i ens64np0` that the NIC actually applied the learned PFC and ETS tables.

### 5.4 Verify ECN / DCQCN (NP, RP) & Firmware CNP Parameters (`mlxconfig`)

End-to-end congestion control requires both the **receiver Notification Point (`roce_np`)** to emit CNPs upon seeing `CE` marks and the **sender Reaction Point (`roce_rp`)** to throttle rate upon receiving CNPs.

**`[Verified]`** Check runtime `sysfs` states and persistent firmware defaults:

```bash
# Runtime ECN/DCQCN enablement for Priority 3 on the data netdev
cat /sys/class/net/ens64np0/ecn/roce_np/enable/3
cat /sys/class/net/ens64np0/ecn/roce_np/cnp_dscp
cat /sys/class/net/ens64np0/ecn/roce_np/cnp_802p_prio
cat /sys/class/net/ens64np0/ecn/roce_rp/enable/3

# Firmware-level CNP marking and link protocol parameters (adjust PCI BDF)
mlxconfig -d 0000:03:00.0 q | grep -E 'CNP_(DSCP|802P_PRIO)_P[12]'
```

**`[Illustrative]`** Expected readback:

```text
1
48
6
1
        CNP_802P_PRIO_P1                    6
        CNP_DSCP_P1                         48
        CNP_802P_PRIO_P2                    6
        CNP_DSCP_P2                         48
```

> **Note on Firmware Changes & VPI Adapters**: `mlxconfig` writes changes to **Next Boot** only; they take effect after `mlxfwreset -d <BDF> -l 3 -y reset` or a host reboot. On dual-protocol **VPI** cards (e.g., ConnectX-5/7/8 VPI SKUs), `LINK_TYPE_P1=1` sets **InfiniBand** and `LINK_TYPE_P1=2` sets **Ethernet**—resetting a dual-port card interrupts **both** ports. Single-protocol Ethernet SKUs (e.g., ConnectX-4 Lx) cannot switch to InfiniBand.

---

## 6. Verification Matrix & Common Failure Scenarios

### 6.1 Host Readiness Verification Matrix

| Layer | Command `[Verified]` | Pass Criteria |
| :--- | :--- | :--- |
| **Driver / Tools** | `ofed_info -s` | Expected DOCA-OFED version; diagnostic tools present |
| **PCIe Link** | `lspci -vv -s <BDF>` | `LnkSta` speed and width match `LnkCap` |
| **Physical Signal** | `mlxlink -d <BDF> -m -e -c` | `Effective Physical Errors: 0`, `Link Down Counter: 0` |
| **Netdev & MTU** | `ip -br addr show ens64np0` & `ping -M do -s 8972` | `UP`, correct IPv4, MTU `9000`, `0%` jumbo-frame loss |
| **RDMA Port** | `rdma link show rocep3s0/1` & `ibv_devinfo -d rocep3s0` | `ACTIVE` / `LINK_UP`, `link_layer: Ethernet`, `active_mtu: 4096` |
| **GID Table** | `show_gids` | Target index (`GID[3]`) is `RoCE v2` and matches data-port IPv4 |
| **QoS / PFC / ETS** | `mlnx_qos -i ens64np0` | `trust: dscp`, `DSCP 26->P3`, `DSCP 48->P6`, PFC `enabled` on `P3` only, `TC6 strict` |
| **RDMA-CM ToS** | `cma_roce_tos -d rocep3s0 -p 1` | Returns `106` (DSCP 26 + `ECT(0)`) |
| **DCQCN / CNP** | `sysfs` `roce_np`/`roce_rp` & `mlxconfig` | `NP=1`, `RP=1`, `CNP_DSCP=48`, `CNP_PCP=6` |

### 6.2 Common Failure Scenarios

| Failure Scenario | Typical Symptom | Root Cause | Remediation |
| :--- | :--- | :--- | :--- |
| **Wrong GID Index** | `ib_write_bw` or NCCL fails to connect, picks RoCEv1, or drops across L3 router | Hardcoded `-x` / `NCCL_IB_GID_INDEX` points to a RoCEv1 entry, link-local `fe80::`, or wrong interface after IP/NIC change | Re-run `show_gids`, verify both `RoCE v2` type and IPv4-mapped address, and update `-x <idx>` / `NCCL_IB_GID_INDEX=<idx>` |
| **`trust pcp` Mismatch** | All RoCEv2 packets land in `TC0` (lossy); PFC/ECN counters stay at zero on `TC3` | NIC left in default `Priority trust state: pcp` while hosts send untagged frames marked with IP `DSCP 26` | Run `mlnx_qos -i <if> --trust=dscp` and verify `dscp2prio` maps `26->P3` and `48->P6` |
| **`lldpad` Overwriting Manual QoS** | Manual `mlnx_qos` settings revert after minutes or reboot; warning printed by `mlnx_qos` | `lldpad.service` or `lldpad.socket` is still active and applies switch-advertised or default TLVs | Choose one control model: stop/disable `lldpad.service lldpad.socket` for OS-controlled mode, or align switch DCBX TLVs and keep `lldpad` running |
| **`cma_roce_tos` New-Connection-Only Caveat** | Existing long-lived RDMA connections keep sending `ToS 0` (`TC0`) after updating `cma_roce_tos` | `cma_roce_tos -t 106` only applies to **newly created** RDMA-CM connections; it does not retroactively modify established QPs | Set `cma_roce_tos` before launching jobs/pods, or restart the affected application/connections (and explicitly pass `-T 106` in `perftest`) |
| **PCIe Link Downgrade** | Peak throughput plateaus well below NIC line rate despite clean Ethernet counters | Dirty PCIe fingers, bad riser, wrong slot bifurcation, or thermal/power throttling drops `LnkSta` below `LnkCap` | Check `lspci -vv -s <BDF>`, reseat card/riser, move to a full-width CPU-attached slot, and re-verify `LnkSta` |
| **Missing ACS Disable (Bare-Metal P2P)** | GPUDirect RDMA bandwidth is severely degraded or CPU/root-complex utilization spikes | PCIe ACS (`SrcValid+`, `ReqRedir+`, `CmpltRedir+`) forces GPU↔RNIC DMA through the CPU root complex instead of the local PCIe switch | Disable ACS on intermediate PCIe switches for bare-metal AI nodes (BIOS setting or kernel/pciutils script) while verifying security/isolation requirements |

---

## 7. Design Trade-offs

| Decision | Option A | Option B | Engineering Guidance |
| :--- | :--- | :--- | :--- |
| **QoS Control Mode** | **OS-Controlled (`mlnx_qos`, `lldpad` stopped)** | **IEEE DCBX (`lldpad`, `willing=yes`)** | OS-controlled is deterministic and avoids unexpected TLV overwrites in tightly automated clusters (Ansible/Kubernetes). DCBX reduces per-host drift when switches are the single source of truth, but remember `trust=dscp`, `dscp2prio`, ToS, and `NP/RP` remain host-local. |
| **Traffic Classification** | **DSCP Trust (`L3 IP header`)** | **PCP Trust (`L2 802.1Q VLAN tag`)** | DSCP trust works seamlessly across **untagged access ports and L3-routed Spine-Leaf fabrics**. PCP trust requires VLAN tagging end-to-end and breaks if frames are untagged or untagged traffic shares the port. |
| **PCIe ACS State** | **ACS Disabled** | **ACS Enabled** | Disable on dedicated bare-metal AI training nodes to unlock full-bandwidth GPUDirect RDMA P2P through PCIe switches. Keep enabled on multi-tenant hypervisors where strict IOMMU group isolation is mandatory. |
| **DOCA-Host Profile** | **`doca-ofed`** | **`doca-networking` / `doca-all`** | Use `doca-ofed` for lean compute hosts needing only drivers, Verbs, and QoS/benchmark tools. Choose `doca-networking` or `doca-all` when developing or running BlueField DPU/DOCA SDK services. |
| **RDMA Device Naming** | **Persistent PCIe (`rocep3s0`)** | **Legacy Enumeration (`mlx5_0`)** | Always standardize on PCIe-based persistent names in production runbooks and automation so NIC slot order changes cannot silently swap IB and RoCE devices. |

---

## 8. Progressive Interview Q&As

1. **Foundational — Why can `ping` and TCP pass with 0% loss while RoCEv2 still performs poorly or drops packets?**
   *Answer:* `ping` and TCP run through the Linux kernel stack as best-effort traffic (`DSCP 0`, `TC0`). They do not exercise RDMA Verbs, the GID table, `DSCP 26 -> P3 -> TC3` classification, PFC priority isolation, ECN/CNP feedback, or PCIe/GPUDirect DMA paths. A host can have perfect IP reachability while RoCEv2 lands in a lossy queue or uses the wrong GID index.

2. **Intermediate — Why do a host Ethernet interface (`9000`), a switch port (`9216`), and an RDMA port (`4096`) show three different MTU values?**
   *Answer:* Host `9000` is the OS IP MTU (excluding L2 header). Switch `9216` is the L2/forwarding MTU providing headroom for Ethernet framing and minor overhead. RDMA `active_mtu: 4096` is the maximum **single RDMA packet payload** derived automatically by the `mlx5` driver from the underlying Ethernet MTU; larger messages are segmented by the RNIC into 4 KB RDMA packets.

3. **Intermediate — Why does setting `cma_roce_tos -t 106` not immediately move an already-running training job onto `TC3`?**
   *Answer:* `cma_roce_tos` sets the default ToS attribute applied when **new** RDMA-CM connections are established (equivalent to `DSCP 26` + `ECT(0)`). Existing QPs already have their address handle attributes programmed in RNIC hardware. The application must reconnect or restart—or explicitly pass ToS per connection (e.g., `-T 106` in `perftest`).

4. **Advanced — You configured `mlnx_qos --trust=dscp --pfc=0,0,0,1,0,0,0,0` on a server, and it worked for 30 seconds before PFC reverted to all zeros. What happened?**
   *Answer:* `lldpad` is running on the host and negotiating IEEE DCBX TLVs with the upstream switch. Because the host likely has `willing=yes` and the switch is either not advertising PFC on `P3` or has a mismatched template, `lldpad` overwrote the manual NIC settings on its next LLDP update. Fix by either disabling `lldpad` (pure OS-controlled mode) or aligning the switch's DCBX advertisement.

5. **Advanced — On a bare-metal multi-GPU host, both `LnkSta` and `mlnx_qos` look healthy, yet GPUDirect RDMA bandwidth is stuck far below NIC line rate. Where do you check next?**
   *Answer:* Check **PCIe topology and ACS** (`nvidia-smi topo -m`, `cat /sys/bus/pci/devices/<BDF>/numa_node`, and `lspci -vvv | grep -i acsctl`). If the GPU and RNIC sit on different NUMA sockets, traffic crosses the inter-socket interconnect. Even on the same socket, if ACS (`SrcValid+`, `ReqRedir+`, `CmpltRedir+`) is enabled on the PCIe switch, peer-to-peer DMA is bounced through the CPU root complex instead of taking the direct switch shortcut.

6. **Expert — How do you isolate whether ECN/DCQCN congestion control is actually broken on the host versus on the switch?**
   *Answer:* Verify all four links of the closed loop in order: (1) Packets leave the sender with `ToS 106` (`DSCP 26` + `ECT(0)`, never `Not-ECT`); (2) Switch `TC3` egress ECN threshold triggers `CE` (`ToS 107`) marks and increments ECN-marked counters; (3) Receiver RNIC has `roce_np/enable/3 = 1` and emits CNPs marked `DSCP 48` (strict-priority `TC6`), incrementing CNP-sent counters; (4) Sender RNIC has `roce_rp/enable/3 = 1`, receives CNPs on `P6`/`TC6`, and reduces injection rate. A break at step 1 or 3–4 is host/RNIC-side; a break at step 2 is switch-side.

---

## 9. Official References

- **NVIDIA DOCA Profiles & Installation Guide (DOCA-OFED)**: <https://networking-docs.nvidia.com/doca/archive/3-2-3/doca-profiles>
- **NVIDIA Cumulus Linux 5.15 — RoCE Configuration Guide**: <https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-515/Layer-2/Data-Center-Bridging/RoCE/>
- **Linux `rdma-core` Documentation (Stable Names / `ibverbs` / `librdmacm`)**: <https://github.com/linux-rdma/rdma-core>
- **RFC 3168 — The Addition of Explicit Congestion Notification (ECN) to IP**: <https://datatracker.ietf.org/doc/html/rfc3168>
- **RFC 2474 — Definition of the Differentiated Services Field (DS Field)**: <https://datatracker.ietf.org/doc/html/rfc2474>
- **IEEE 802.1Qbb (PFC) & IEEE 802.1Qaz (ETS / DCBX)**: <https://1.ieee802.org/dcb/>
- **IBTA Specification — Annex A17 (RoCEv2)**: <https://www.infinibandta.org/>
