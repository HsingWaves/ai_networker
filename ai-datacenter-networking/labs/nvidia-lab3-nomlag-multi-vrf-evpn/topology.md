# Lab 3 Topology & Addressing

## 1. Fabric Topology Diagram

```mermaid
flowchart TB
    subgraph Spines["Spine Layer (ASN 4200000000)"]
        SP1["spine01<br/>10.255.255.101"]
        SP2["spine02<br/>10.255.255.102"]
        SP3["spine03<br/>10.255.255.103"]
        SP4["spine04<br/>10.255.255.104"]
    end

    subgraph Leafs["Leaf Layer (No-MLAG, VRR Anycast GW)"]
        L1["leaf01<br/>10.255.255.1"]
        L2["leaf02<br/>10.255.255.2"]
        L3["leaf03<br/>10.255.255.3"]
        L4["leaf04<br/>10.255.255.4"]
    end

    subgraph Border["Border Layer"]
        B1["border01 (Configured)<br/>10.255.255.21"]
        B2["border02 (Unconfigured SPOF gap)<br/>mgmt 10.1.1.241"]
        FW["Cisco ASA (FW1)<br/>RED .101.254 | BLUE .102.254"]
    end

    subgraph Servers["Servers (active-backup bond, eth1 primary)"]
        S13["server01 (V10/RED .11)<br/>server02 (V20/RED .12)<br/>server03 (V30/BLUE .13)"]
        S46["server04 (V10/RED .14)<br/>server05 (V20/RED .15)<br/>server06 (V30/BLUE .16)"]
    end

    SP1 & SP2 & SP3 & SP4 --- L1 & L2 & L3 & L4 & B1
    L1 -.-|"swp9-10 physical only<br/>(NO MLAG)"| L2
    B1 ---|"swp1 V101 / swp2 V102"| FW
    L1 ---|"swp1-3 (active)"| S13
    L2 ---|"swp1-3 (backup)"| S13
    L3 ---|"swp1-3 (active)"| S46
    L4 ---|"swp1-3 (backup)"| S46
```

*(Note: Verified against NetQ v4.15.0 topology screenshots showing 4 spines, 5 leaf/border devices, 20 vertical fabric links [5 × 4 = 20], and 2 horizontal links between `leaf01` and `leaf02`.)*

## 2. Device Inventory

| Hostname | Role | OS / Platform | Mgmt IP (`eth0`) | Loopback (`lo`) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `spine01–04` | Spine | Cumulus Linux 5.12.1 | `10.1.1.230–233/24` | `10.255.255.101–104/32` | Configured |
| `leaf01–04` | Leaf (No-MLAG) | Cumulus Linux 5.12.1 | `10.1.1.234–237/24` | `10.255.255.1–4/32` | Configured (`leaf01/02` missing `vrf BLUE` ASN bug) |
| `border01` | Border Leaf | Cumulus Linux 5.12.1 | `10.1.1.240/24` | `10.255.255.21/32` | Configured |
| `border02` | Border Leaf | Cumulus Linux 5.12.1 | `10.1.1.241/24` | Not configured | **Init-only (absent from Labs 8–9 & NetQ)** |
| `server01–06` | Host | Ubuntu (`netplan`) | `10.1.1.242–247/24` | N/A | Configured (`active-backup`) |
| `FW1` | Firewall | Cisco ASA | N/A | N/A | Configured (`Gi0/0` RED, `Gi0/1` BLUE) |
| NetQ | Telemetry | NVIDIA NetQ v4.15.0 | `10.1.1.102` | N/A | Imported 9 switches |

## 3. Fabric Interface Mapping

| Leaf / Border | `swp11` | `swp12` | `swp13` | `swp14` | Server / FW Ports |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `leaf01` | `spine01:swp1` | `spine02:swp1` | `spine03:swp1` | `spine04:swp1` | `swp1–3` → `server01–03` (`eth1` primary); `swp9–10` → `leaf02` (unused) |
| `leaf02` | `spine01:swp2` | `spine02:swp2` | `spine03:swp2` | `spine04:swp2` | `swp1–3` → `server01–03` (`eth2` backup); `swp9–10` → `leaf01` (unused) |
| `leaf03` | `spine01:swp3` | `spine02:swp3` | `spine03:swp3` | `spine04:swp3` | `swp1–3` → `server04–06` (`eth1` primary) |
| `leaf04` | `spine01:swp4` | `spine02:swp4` | `spine03:swp4` | `spine04:swp4` | `swp1–3` → `server04–06` (`eth2` backup) |
| `border01` | `spine01:swp5` | `spine02:swp5` | `spine03:swp5` | `spine04:swp5` | `swp1` → ASA `Gi0/0` (V101 RED); `swp2` → ASA `Gi0/1` (V102 BLUE) |

## 4. VRF, VLAN, VNI & IP Addressing Table

| VRF | L3VNI | Internal L3 VLAN | VLAN | L2VNI | Subnet | VRR GW & vMAC | Hosts (IP / Static MAC) |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- | :--- |
| `RED` | `4001` | `3159` (`vlan3159_l3`) | `10` | `10` | `10.1.10.0/24` | `10.1.10.1` (`00:00:00:00:01:00`) | `server01` `.11` (`00:01:00:01:00:01`), `server04` `.14` (`00:04:00:04:00:04`) |
| `RED` | `4001` | `3159` (`vlan3159_l3`) | `20` | `20` | `10.1.20.0/24` | `10.1.20.1` (`00:00:00:00:02:00`) | `server02` `.12` (`00:02:00:02:00:02`), `server05` `.15` (`00:05:00:05:00:05`) |
| `BLUE` | `4002` | `3607` (`vlan3607_l3`) | `30` | `30` | `10.1.30.0/24` | `10.1.30.1` (`00:00:00:00:03:00`) | `server03` `.13` (`00:03:00:03:00:03`), `server06` `.16` (`00:06:00:06:00:06`) |
| `RED` (FW) | `4001` | `3159` | `101` | N/A | `10.1.101.0/24` | `border01`: `.1` / ASA `Gi0/0`: `.254` | Inter-VRF transit (`RED`) |
| `BLUE` (FW) | `4002` | `3607` | `102` | N/A | `10.1.102.0/24` | `border01`: `.1` / ASA `Gi0/1`: `.254` | Inter-VRF transit (`BLUE`) |

> **Duplicate SVI IP Alert**: In `lab_3_leaf_vlan_and_vrr.md`, `leaf01` & `leaf03` share `.2/24` and `leaf02` & `leaf04` share `.3/24` on VLANs `10`, `20`, and `30` inside the same L2VNI. Use unique per-leaf SVI IPs in production (e.g., `.2`, `.3`, `.4`, `.5`).
