# Lab 2 Topology & Addressing

## 1. Logical & Physical Topology Diagram

```mermaid
flowchart TB
    SP1["spine01<br/>lo: 10.10.10.250/32<br/>ASN: 4200000000<br/>mgmt: 10.1.1.224"]

    L1["leaf01 (MLAG Primary)<br/>lo: 10.10.10.1/32<br/>anycast VTEP: 10.10.10.12<br/>ASN: 4259841657<br/>mgmt: 10.1.1.221"]
    L2["leaf02 (MLAG Secondary)<br/>lo: 10.10.10.2/32<br/>anycast VTEP: 10.10.10.12<br/>ASN: 4259907193<br/>mgmt: 10.1.1.222"]
    L3["leaf03 (Single Leaf)<br/>lo: 10.10.10.3/32<br/>ASN: 4259972729<br/>mgmt: 10.1.1.223"]

    S1["server01<br/>uplink bond (802.3ad)<br/>192.168.100.11/24<br/>mgmt: 10.1.1.225"]
    S2["server02<br/>eth1 (single-homed)<br/>192.168.100.12/24<br/>mgmt: 10.1.1.226"]

    SP1 ---|"swp1 ↔ swp11<br/>eBGP Unnum"| L1
    SP1 ---|"swp2 ↔ swp11<br/>eBGP Unnum"| L2
    SP1 ---|"swp3 ↔ swp11<br/>eBGP Unnum"| L3

    L1 ===|"swp9-10 ↔ swp9-10<br/>MLAG peerlink"| L2

    L1 ---|"swp1 (bond1, mlag 1) ↔ eth1"| S1
    L2 ---|"swp1 (bond1, mlag 1) ↔ eth2"| S1
    L3 ---|"swp1 (access 100) ↔ eth1"| S2
```

*(Note: In `lab_2_spine_basic.md`, `spine01:swp2` LLDP neighbor column was blank at capture time, though `swp2` is administratively/operationally `up` and establishes BGP with `leaf02` in `lab_5_bgp.md`. Similarly, `server01` bonding links `eth1`/`eth2` to `leaf01`/`leaf02` `swp1` are inferred from `lab_3_mlag.md` and `lab_4_server_if_config.md` — label as [Verified from Configs + CLI Outputs].)*

## 2. Device Inventory

| Hostname | Role | OS / Platform | Mgmt IP (`eth0`) | Loopback (`lo`) | BGP Auto-ASN |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `spine01` | Spine | Cumulus Linux 5.12.1 (virtual) | `10.1.1.224/24` | `10.10.10.250/32` | `4200000000` |
| `leaf01` | Leaf (MLAG Primary, prio `1000`) | Cumulus Linux 5.12.1 (virtual) | `10.1.1.221/24` | `10.10.10.1/32` | `4259841657` |
| `leaf02` | Leaf (MLAG Secondary, prio `32768`) | Cumulus Linux 5.12.1 (virtual) | `10.1.1.222/24` | `10.10.10.2/32` | `4259907193` |
| `leaf03` | Leaf (Standalone) | Cumulus Linux 5.12.1 (virtual) | `10.1.1.223/24` | `10.10.10.3/32` | `4259972729` |
| `server01` | Host (Dual-homed 802.3ad) | Ubuntu (`netplan` / `networkd`) | `10.1.1.225/24` | N/A | N/A |
| `server02` | Host (Single-homed) | Ubuntu (`netplan` / `networkd`) | `10.1.1.226/24` | N/A | N/A |

## 3. Interface Mapping

| Source Device | Source Port | Peer Device | Peer Port | Logical Role | MTU |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `spine01` | `swp1` | `leaf01` | `swp11` | eBGP Unnumbered + EVPN | 9216 |
| `spine01` | `swp2` | `leaf02` | `swp11` | eBGP Unnumbered + EVPN | 9216 |
| `spine01` | `swp3` | `leaf03` | `swp11` | eBGP Unnumbered + EVPN | 9216 |
| `leaf01` | `swp9`, `swp10` | `leaf02` | `swp9`, `swp10` | MLAG `peerlink` bond | 9216 |
| `leaf01` | `swp1` (`bond1`) | `server01` | `eth1` (or `eth2`) | MLAG ID `1`, access VLAN `100` | 9216 (sw) / 1500 (host) |
| `leaf02` | `swp1` (`bond1`) | `server01` | `eth2` (or `eth1`) | MLAG ID `1`, access VLAN `100` | 9216 (sw) / 1500 (host) |
| `leaf03` | `swp1` | `server02` | `eth1` | Access VLAN `100` | 9216 (sw) / 1500 (host) |

*(Host-to-switch cabling mismatch note: exact mapping of `server01:eth1` vs `eth2` to `leaf01` vs `leaf02` is not printed in LLDP output, and both are members of `bond1` mlag id `1`.)*

## 4. Layer 2 / Layer 3 / Overlay Addressing

| Parameter | Value | Scope |
| :--- | :--- | :--- |
| Management Subnet | `10.1.1.0/24` (GW `10.1.1.254` on hosts) | Out-of-band `mgmt` VRF |
| Data VLAN | `100` | `br_default` on `leaf01`, `leaf02`, `leaf03` |
| Data L2VNI | `1000100` | Mapped from VLAN `100` |
| Data Subnet | `192.168.100.0/24` | `vlan100` SVI across all 3 leafs |
| SVI IPs | `leaf01`: `.1/24`, `leaf02`: `.2/24`, `leaf03`: `.3/24` | Unique per leaf |
| VRR Virtual Gateway | `192.168.100.254/24` | `leaf01` & `leaf02` only |
| VRR Virtual MAC | `00:00:00:00:01:00` | `leaf01` & `leaf02` only |
| MLAG System MAC | `44:38:39:BE:EF:BB` | `leaf01` & `leaf02` |
| MLAG Shared Anycast VTEP | `10.10.10.12/32` | `leaf01` & `leaf02` |
| `server01` Data IP | `192.168.100.11/24` (`uplink` bond) | Dynamic MAC `2a:af:ad:b3:a9:db` in source capture |
| `server02` Data IP | `192.168.100.12/24` (`eth1`) | MAC `50:01:00:06:00:01` in EVPN capture; `eth2` has `dhcp4: true` |
| DNS (Hosts) | `223.5.5.5` | Configured in Netplan |
