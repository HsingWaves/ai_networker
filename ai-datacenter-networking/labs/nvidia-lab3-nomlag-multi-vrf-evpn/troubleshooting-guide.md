# Lab 3 Troubleshooting Guide

## 1. Layered Triage Flow

1. **Physical / Underlay (`default` VRF)**: `nv show interface brief` → `sudo vtysh -c "show ip bgp summary"` → confirm **4 ECMP paths** (`show ip route bgp`).
2. **Host Access (No-MLAG)**: `cat /proc/net/bonding/uplink` → confirm `Currently Active Slave` (`eth1` on `leaf01`/`03`, `eth2` on `leaf02`/`04`) → `ping <VRR_GW>`.
3. **Intra-VRF EVPN (Symmetric IRB)**: `nv show vrf` → `sudo vtysh -c "show ip route vrf RED"` / `BLUE` → verify `vlan3159_l3` / `vlan3607_l3` & `Rmac` in `show bgp l2vpn evpn`.
4. **Inter-VRF Border & ASA**: Check `border01` Type-5 prefix routes (`10.1.30.0/24 via 10.255.255.21`), then `FW1# show route`, `FW1# show conn`.
5. **Fabric-Wide Telemetry**: Check **NetQ v4.15.0** `Topology`, `BGP`, `EVPN`, and `Validations`.

## 2. Quick Symptom-to-Root-Cause Matrix

| Symptom | First Check | Likely Cause |
| :--- | :--- | :--- |
| `leaf01` missing `10.1.30.0/24` in `BLUE` | `nv show vrf BLUE router bgp` | Source bug: omitted `autonomous-system leaf` on `leaf01`/`02` |
| `server01 → server04` no reply | `nv show interface vlan10` on `leaf01`/`03` | Duplicate SVI IP `.2/24`, stale ARP, or capture truncation |
| `RED` reaches `RED`, fails `BLUE` | `sudo vtysh -c "show ip route vrf RED"` | Missing `redistribute static` on `border01`, or ASA policy |
| `RED → BLUE` drops at ASA | `FW1# show route` / `show conn` | Missing `same-security-traffic permit inter-interface` or ACL |
| Only 3 spine routes instead of 4 | `sudo vtysh -c "show ip bgp summary"` | Spine down or link/IPv6 RA issue |
| Traffic flaps between `leaf01` & `leaf02` | `cat /proc/net/bonding/uplink` | `eth1` flapping with `primary_reselect always` |
| SSH drops suddenly across VRFs | `FW1# show conn` | Session cleared or asymmetric path bypassed ASA |
| `border02` absent in NetQ | `ansible-hosts/hosts` & Labs 8–9 | `border02` is init-only (unconfigured) |
