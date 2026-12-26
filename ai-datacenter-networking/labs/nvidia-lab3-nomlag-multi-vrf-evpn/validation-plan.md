# Lab 3 Validation Plan

| # | Layer | Device | Command | Key Pass Criterion | Source Status |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | System | `leaf01`, `spine01`, `border01` | `nv show system` | Cumulus Linux `5.12.1`, `health-status: OK` | **[Verified in Source Lab Output]** |
| 2 | L1/L2 | `leaf01`, `spine01`, `border01` | `nv show interface brief` | Fabric links `up/up`, MTU `9216`, LLDP peers match | **[Verified in Source Lab Output]** |
| 3 | VLAN/VRR | `leaf01` | `nv show interface vlan10 ip vrr` | `state: up`, `10.1.10.1/24`, vMAC `00:00:00:00:01:00` | **[Verified in Source Lab Output]** |
| 4 | Host Bond | `server01` | `cat /proc/net/bonding/uplink` | `active-backup`, `eth1` active, `eth2` up | **[Verified in Source Lab Output]** |
| 5 | Underlay ECMP | `leaf01` | `sudo vtysh -c "show ip route bgp"` | **4 nexthops** (`swp11–14`) to `10.255.255.2–4/32` | **[Verified in Source Lab Output]** |
| 6 | VRF Table | `leaf01` | `nv show vrf` | `RED` (`1002`), `BLUE` (`1003`), `default` (`254`), `mgmt` (`1001`) | **[Verified in Source Lab Output]** |
| 7 | Intra-VRF | `server01` | `ping 10.1.20.12` / `10.1.20.15` | 0% loss ICMP replies | **[Verified in Source Lab Output: `5.70 / 9.97 ms`]** |
| 8 | Same-VLAN L2 | `server01` | `ping 10.1.10.14` | 0% loss ICMP replies | **[Anomaly Observed in Source Output: 0 replies shown]** |
| 9 | VRF Isolation | `server01` (pre-ASA) | `ping 10.1.30.13` | `Destination Host Unreachable` | **[Verified in Source Lab Output]** |
| 10 | Border BGP | `border01` | `nv show vrf default router bgp neighbor` | 4 spines `established` for `ipv4-unicast` & `l2vpn-evpn` | **[Verified in Source Lab Output: 47/52 EVPN pfx]** |
| 11 | Inter-VRF ASA | `server01` (post-ASA) | `ping 10.1.30.13` / `ssh root@10.1.30.13` | Replies (`ttl=60`), SSH session in `FW1# show conn` | **[Verified in Source Lab Output]** |
| 12 | ASA Conn Clear | `FW1` | `clear conn address 10.1.10.11` | `server01` SSH drops (`Broken pipe`) | **[Verified in Source Lab Output]** |
| 13 | NetQ v4.15.0 | NetQ UI | Topology / BGP / EVPN / Validations | 9 switches imported (4 spines, 4 leafs, `border01`) | **[Verified in Source PNG Screenshots]** |
| 14 | `border02` HA | `border02` | `nv show vrf default router bgp neighbor` | Configured & Established | **[Not Present in Source Lab — Pending Extension]** |
| 15 | Failover Test | `server01` | Shut `eth1`, ping `10.1.20.15` | Failover to `eth2` / `leaf02` | **[Expected Result — Pending Live Lab Execution]** |
