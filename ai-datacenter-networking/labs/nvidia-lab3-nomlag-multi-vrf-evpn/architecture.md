# Lab 3 Architecture

## 1. Layered Architecture Overview

```mermaid
flowchart TB
    subgraph Mgmt["Management & Telemetry Plane (VRF: mgmt, 10.1.1.0/24)"]
        ANS["Ansible Controller (start_lab.yml)"]
        NETQ["NVIDIA NetQ v4.15.0 Appliance (10.1.1.102)<br/>netq-agent / netq-apps 4.15.0"]
    end

    subgraph Underlay["Underlay (VRF: default — 4-Way ECMP)"]
        BGP["eBGP Unnumbered (RFC 5549) + Auto-ASN<br/>path-selection multipath aspath-ignore on<br/>Spines: 4200000000 | Leafs: unique 4-byte ASNs"]
    end

    subgraph Overlay["Multi-Tenant EVPN-VXLAN Overlay (Symmetric IRB)"]
        RED["VRF RED (L3VNI 4001)<br/>VLAN 10 (VNI 10, 10.1.10.0/24)<br/>VLAN 20 (VNI 20, 10.1.20.0/24)"]
        BLUE["VRF BLUE (L3VNI 4002)<br/>VLAN 30 (VNI 30, 10.1.30.0/24)"]
    end

    subgraph Security["Inter-VRF Border & Firewall"]
        B1["border01 (SPOF — border02 unconfigured)<br/>VLAN 101 (RED) / VLAN 102 (BLUE)"]
        ASA["Cisco ASA (FW1)<br/>Gi0/0: 10.1.101.254 | Gi0/1: 10.1.102.254<br/>same-security-traffic permit inter-interface"]
    end

    Mgmt --> Underlay --> Overlay --> Security
    B1 --- ASA
```

## 2. Plane-by-Plane Summary

- **Underlay**: 4-Spine × 4-Leaf + `border01` full-mesh Clos. All 4 spines use a single eBGP peer-group (`<SPINE_PEER_GROUP>`, renamed in production templates) with `remote-as external` and `multipath aspath-ignore on`. Every leaf installs **4 equal-cost paths** to remote leaf loopbacks (`10.255.255.1–4/32`).
- **Overlay**: Symmetric IRB with `arp-nd-suppress on` and **EVPN Type-2** (MAC/IP host routes) + **EVPN Type-5** (IP prefix routes redistributed from `border01` static routes).
  - `RED`: Linux table `1002`, L3VNI `4001` (VLAN `3159_l3` internal bridge `br_l3vni`).
  - `BLUE`: Linux table `1003`, L3VNI `4002` (VLAN `3607_l3` internal bridge `br_l3vni`).
- **Host Access (No-MLAG)**: Dual-homed servers use `active-backup` bonding (`primary: eth1`, `primary_reselect always`, `mii-monitor-interval: 100`). Because `server04–06` have `eth1` on `leaf03`, remote leaf `leaf01` routes all three (`10.1.10.14`, `10.1.20.15`, `10.1.30.16`) via `10.255.255.3` (`leaf03`).
- **Inter-VRF Security**: `border01` connects `vlan101` (VRF `RED`) and `vlan102` (VRF `BLUE`) to Cisco ASA `FW1`. Static routes inject opposite-VRF subnets into BGP EVPN Type-5.
- **Monitoring**: NetQ v4.15.0 discovers **9 switches** (`spine01–04`, `leaf01–04`, `border01` — `border02` omitted), showing **20 spine-leaf/border links** and **2 leaf-leaf links** (`leaf01:swp9-10 ↔ leaf02:swp9-10`, physically present but unconfigured for MLAG).
- **WJH**: Enabled in bootstrap `config.yaml` (`l2`, `l3`, `tunnel`), though virtual switches lack Spectrum ASIC drop telemetry.

## 3. Hardware & Simulation Limitations

- Virtual Cumulus images (`platform: N/A`, `2.65 GB` RAM, `1G` virtual ports, `auto-negotiate: off`).
- ICMP RTTs range from `~1.64 ms` (host→GW) to `~22.9 ms` (inter-VRF via ASA), purely VM overhead.
- **No lossless Ethernet hardware** (no Spectrum ASIC, no PFC/ECN/DCQCN, no RoCEv2, no `perftest`/NCCL).
- **No Ansible NVUE deployment templates** (unlike Lab 2).
