# Lab 3 Configuration Explained

Every major component is explained with **What it does**, **Why it is required**, **What happens if removed**, **How to verify**, **How to troubleshoot**, and **Alternatives**.

---

## 1. VLANs & VRR Anycast Gateways (`lab_3`)

```shell
nv set bridge domain br_default vlan 10,20,30
nv set interface swp1 bridge domain br_default access 10
nv set interface vlan10 vlan 10
nv set interface vlan10 ip address 10.1.10.2/24
nv set interface vlan10 ip vrr address 10.1.10.1/24
nv set interface vlan10 ip vrr mac-address 00:00:00:00:01:00
nv set interface vlan10 ip vrr state up
```

- **What it does**: Creates access VLANs `10`, `20`, `30` on `br_default` and identical active-active VRR virtual gateways (`10.1.10.1`, `10.1.20.1`, `10.1.30.1`) across all four leafs.
- **Why it is required**: Allows servers using `active-backup` bonds across any leaf pair to retain the exact same default gateway IP and MAC after failover without re-ARPing or changing routes.
- **What happens if removed**: Hosts lose L3 routing off-subnet and fail over inconsistently.
- **How to verify**: `nv show bridge domain br_default port vlan`, `nv show interface vlan10 ip vrr`.
- **How to troubleshoot**: Confirm identical virtual IP/vMAC across all 4 leafs and fix duplicate real SVI IPs (`.2`/`.3` repeated on `leaf03`/`04`).
- **Alternatives**: Static anycast gateway (`ip address virtual` syntax in FRR/EOS/NX-OS) or L3-to-the-host (BGP on host).

---

## 2. Host `active-backup` Bonding (`lab_4` + `start_lab.yml`)

- **What it does**: Ubuntu Netplan bonds `eth1` (`primary`) and `eth2` (backup) in `active-backup` mode (`mii-monitor-interval: 100`, static MAC `00:0X:00:0X:00:0X` enforced by `start_lab.yml`), with route `10.0.0.0/8 via <VRR_GW>`.
- **Why it is required**: Replaces MLAG switch complexity with pure host-side failover.
- **What happens if removed**: Single-link failure isolates the server.
- **How to verify**: `cat /proc/net/bonding/uplink`, `route -n`, `ping 10.1.10.1`.
- **How to troubleshoot**: Check `Currently Active Slave` and `Link Failure Count`. Note `primary_reselect always` automatically fails back to `eth1` when it recovers, triggering EVPN MAC mobility.
- **Alternatives**: MLAG + LACP (Lab 2), EVPN Multihoming (ESI-LAG), or BGP on the host.

---

## 3. 4-Way ECMP BGP Unnumbered Underlay (`lab_5`)

```shell
nv set router bgp autonomous-system leaf
nv set router bgp router-id 10.255.255.1
nv set vrf default router bgp neighbor swp11 remote-as external
... (swp11–14)
nv set vrf default router bgp path-selection multipath aspath-ignore on
nv set vrf default router bgp address-family ipv4-unicast network 10.255.255.1/32
nv set vrf default router bgp address-family ipv4-unicast redistribute connected
```

- **What it does**: Establishes eBGP Unnumbered across 4 spines using `remote-as external` and enables equal-cost multipath with `aspath-ignore on`. Spines group neighbors via a shared `peer-group` (`<SPINE_PEER_GROUP>` — renamed from the lab's original identifier).
- **Why it is required**: Delivers 4-way ECMP load sharing and N+1 spine resiliency.
- **What happens if removed**: Loss of `aspath-ignore on` breaks multipath if spines ever use distinct ASNs; losing BGP drops all remote VTEP reachability.
- **How to verify**: `sudo vtysh -c "show ip bgp summary"`, `sudo vtysh -c "show ip route bgp"` (4 nexthops for `10.255.255.2/32`).
- **How to troubleshoot**: Check IPv6 link-local (`fe80::`) and ensure `border01` also enables `aspath-ignore on` if spine ASNs diverge.
- **Alternatives**: Numbered `/31` eBGP, OSPF, or IS-IS.

---

## 4. Multi-Tenant VRFs & EVPN Symmetric IRB (`lab_6`, `lab_7`)

```shell
nv set vrf RED table auto
nv set interface vlan10,20 ip vrf RED
nv set vrf BLUE table auto
nv set interface vlan30 ip vrf BLUE
nv set bridge domain br_default vlan 10 vni 10
nv set vrf RED evpn vni 4001
nv set vrf BLUE evpn vni 4002
nv set nve vxlan source address 10.255.255.1
nv set nve vxlan arp-nd-suppress on
nv set evpn enable on
nv set vrf RED router bgp address-family ipv4-unicast route-export to-evpn
```

- **What it does**: Isolates tenants into VRFs `RED` (table `1002`, L3VNI `4001`) and `BLUE` (table `1003`, L3VNI `4002`), maps VLANs to L2VNIs (`10, 20, 30`), suppresses broadcast ARP flooding (`arp-nd-suppress on`), and exports tenant routes into EVPN.
- **Why it is required**: Enables multi-tenant isolation and scalable intra-VRF L3 routing across the Clos fabric (Symmetric IRB).
- **What happens if removed**: Without L3VNIs, cross-subnet routing inside a VRF fails. **Source Bug**: `leaf01`/`leaf02` omit `nv set vrf BLUE router bgp autonomous-system leaf`!
- **How to verify**: `nv show vrf`, `sudo vtysh -c "show ip route vrf RED"`, `sudo vtysh -c "show bgp l2vpn evpn"`.
- **How to troubleshoot**: Verify `vlan3159_l3`/`vlan3607_l3` internal L3VNI interfaces exist, confirm matching L3VNIs across all leafs/border, and check `Rmac` values in EVPN output.
- **Alternatives**: Asymmetric IRB (requires every VLAN/SVI on every leaf — poor scale).

---

## 5. Border Leaf (`border01`) & Cisco ASA (`FW1`) (`lab_8`–`lab_10`)

```shell
# On border01:
nv set vrf RED route static 10.1.30.0/24 via 10.1.101.254
nv set vrf BLUE route static 10.1.10.0/24 via 10.1.102.254
nv set vrf BLUE route static 10.1.20.0/24 via 10.1.102.254
nv set vrf RED router bgp address-family ipv4-unicast redistribute static
nv set vrf BLUE router bgp address-family ipv4-unicast redistribute static
```

- **What it does**: Hairpins cross-VRF traffic from `RED` through `FW1` (`Gi0/0` `10.1.101.254`) to `BLUE` (`Gi0/1` `10.1.102.254`) with `same-security-traffic permit inter-interface` and `permit ip any any`, injecting cross-VRF reachability as EVPN Type-5 prefix routes.
- **Why it is required**: Provides stateful security inspection between isolated tenant VRFs.
- **What happens if removed**: `RED` and `BLUE` cannot communicate (`Destination Host Unreachable`). Because `border02` is unconfigured, `border01` is a **SPOF**.
- **How to verify**: `FW1# show route`, `FW1# show conn`, `sudo vtysh -c "show ip route vrf RED"` (verify `10.1.30.0/24 via 10.255.255.21`).
- **How to troubleshoot**: Check ASA ACLs, `same-security-traffic`, static return routes, and `redistribute static` on `border01`.
- **Alternatives**: Dual active border leafs + HA firewall pair, or BGP route-leaking (stateless, no firewall inspection).

---

## 6. NVIDIA NetQ v4.15.0 Telemetry (`lab_11`)

- **What it does**: Imports 9 switches using SSH Access Profile and `netq-agent` / `netq-apps` `4.15.0` `.deb` packages to visualize topology, BGP/EVPN state, and run automated validations.
- **Why it is required**: Provides centralized fabric-wide observability and drift checks beyond per-box CLI.
- **What happens if removed**: Operators lose automated validation and visual fabric topology.
- **How to verify**: NetQ Web UI (`https://<NETQ_IP>`), `Topology`, `BGP`, `EVPN`, and `Validations` dashboards.
- **How to troubleshoot**: Verify agent connectivity on `mgmt` VRF, SSH Access Profile credentials, and package compatibility (note courseware PDF covers **NetQ 5.3**, not v4.15.0).
- **Alternatives**: Prometheus + Grafana + gNMI streaming telemetry, Batfish (offline config verification).
