# Lab 2 Configuration Explained

Every major component in Lab 2 is documented with **What it does**, **Why it is required**, **What happens if removed**, **How to verify**, **How to troubleshoot**, and **Alternatives**.

---

## 1. Basic Switch, Loopback & VLAN-Aware Bridge (`lab_1`, `lab_2`)

```shell
nv set system hostname leaf01
nv set interface swp1,9-11 link state up
nv set bridge domain br_default
nv set bridge domain br_default vlan 100
nv set interface lo ip address 10.10.10.1/32
nv set interface vlan100 ip address 192.168.100.1/24
nv set interface vlan100 vlan 100
nv config apply -y
```

- **What it does**: Sets hostname, brings switch ports up, creates a VLAN-aware bridge (`br_default`, 802.1Q, RSTP), assigns a `/32` loopback IP (used as BGP router-id and VTEP source), and defines SVI `vlan100`.
- **Why it is required**: Loopbacks provide stable, interface-independent VTEP and BGP identities; `br_default` is required to attach access ports, `peerlink`, and VLAN-to-VNI mappings.
- **What happens if removed**: No loopback means BGP router-id and VXLAN VTEP initialization fail; no `br_default` prevents L2 switching and EVPN L2VNI binding.
- **How to verify**: `nv show system`, `nv show interface brief`, `nv show bridge domain br_default`.
- **How to troubleshoot**: Check `applied` vs `pending` columns if `nv config apply -y` was skipped; verify link carrier state and MTU (`9216`).
- **Alternatives**: Traditional Linux `/etc/network/interfaces` (ifupdown2) instead of NVUE.

---

## 2. MLAG Pair, Peerlink, Backup & `bond1` (`lab_3`)

```shell
nv set interface peerlink bond member swp9-10
nv set interface peerlink bridge domain br_default
nv set mlag peer-ip linklocal
nv set mlag init-delay 10
nv set mlag mac-address 44:38:39:BE:EF:BB
nv set mlag backup 10.1.1.222 vrf mgmt
nv set mlag priority 1000
nv set interface bond1 bond member swp1
nv set interface bond1 bridge domain br_default access 100
nv set interface bond1 bond mlag id 1
nv set interface bond1 bond lacp-bypass on
nv set interface bond1 link mtu 9216
```

- **What it does**: Bonds `swp9-10` into the MLAG `peerlink` (creating `peerlink.4094`), elects `leaf01` as Primary (`priority 1000` < default `32768`), synchronizes control-plane state (`clagd`) using link-local IPv6, configures an out-of-band split-brain detection path (`backup` over `mgmt` VRF), and attaches `swp1` to dual-homed `bond1` (`mlag id 1`).
- **Why it is required**: Allows `server01` to perceive `leaf01` and `leaf02` as a single logical LACP partner (`44:38:39:BE:EF:BB`), providing active-active L2 redundancy.
- **What happens if removed**: Dual-homed LACP cannot form across two independent switches; removing `backup` creates severe **split-brain** risk when `peerlink` goes down. Removing `init-delay 10` risks blackholing traffic while BGP/EVPN converges after reload.
- **How to verify**: `nv show mlag`, `nv show mlag consistency-checker`, `nv show interface bond1`.
- **How to troubleshoot**: Confirm `peer-alive: True`, `backup-active: True`, zero conflicts in `consistency-checker`, and **`mlag status: dual`** (not `single` as observed in the source capture!).
- **Alternatives**: EVPN Multihoming (ESI-LAG, eliminates peerlink), or host `active-backup` bonding (used in Lab 3).

> **Source Bug Alert**: `bond1` sets `lacp-bypass on`. In `lab_4_server_if_config.md`, LACP actually failed (`Partner Mac Address: 00:00:00:00:00:00`, `churned`), and `lacp-bypass` masked the failure by keeping the port forwarding anyway.

---

## 3. VRR Anycast First-Hop Gateway (`lab_3`)

```shell
nv set interface vlan100 ip vrr address 192.168.100.254/24
nv set interface vlan100 ip vrr mac-address 00:00:00:00:01:00
nv set interface vlan100 ip vrr state up
```

- **What it does**: Configures Virtual Router Redundancy (Cumulus active-active anycast gateway) with identical virtual IP and virtual MAC on both `leaf01` and `leaf02`.
- **Why it is required**: Eliminates active/standby gateway bottlenecks and lets either MLAG leaf route frames arriving from `server01` immediately.
- **What happens if removed**: Hosts would have to point to a single leaf SVI (`.1` or `.2`), breaking first-hop redundancy.
- **How to verify**: `nv show interface vlan100 ip vrr`.
- **How to troubleshoot**: Ensure both peers share the exact same virtual IP and vMAC, and `state` is `up`.
- **Alternatives**: VRRP (active-standby; higher failover delay, wastes one switch's routing capacity).

---

## 4. BGP Unnumbered Underlay (`lab_5`)

```shell
nv set router bgp autonomous-system leaf
nv set router bgp router-id 10.10.10.1
nv set vrf default router bgp neighbor swp11 remote-as external
nv set vrf default router bgp address-family ipv4-unicast redistribute connected enable on
```

- **What it does**: Uses FRR BGP Unnumbered (RFC 5549 / IPv6 link-local RAs) to automatically establish eBGP peering over `swp11` without assigning `/30` or `/31` IPv4 link addresses. Auto-ASN assigns `4200000000` to `spine01` and unique private ASNs to each leaf.
- **Why it is required**: Distributes `/32` loopback reachability (required for VXLAN tunnel endpoints) with minimal manual IP planning.
- **What happens if removed**: Leafs cannot reach remote VTEP loopbacks (`10.10.10.3`, `10.10.10.12`), breaking all VXLAN tunnels.
- **How to verify**: `sudo vtysh -c "show ip bgp summary"`, `sudo vtysh -c "show ip bgp"`.
- **How to troubleshoot**: Verify link is `up`, IPv6 link-local (`fe80::...`) is present, and `remote-as external` matches the peer's distinct ASN.
- **Alternatives**: Numbered `/31` eBGP, OSPF, or IS-IS underlay.

---

## 5. EVPN-VXLAN L2VNI Overlay (`lab_6`)

```shell
# On leafs:
nv set bridge domain br_default vlan 100 vni 1000100
nv set nve vxlan source address 10.10.10.1
nv set nve vxlan mlag shared-address 10.10.10.12   # leaf01 & leaf02 only
nv set evpn enable on
nv set vrf default router bgp address-family ipv4-unicast route-export to-evpn
nv set vrf default router bgp address-family l2vpn-evpn enable on
nv set vrf default router bgp neighbor swp11 address-family l2vpn-evpn enable on
```

- **What it does**: Maps VLAN `100` to VNI `1000100`, activates MP-BGP `l2vpn-evpn` to advertise MAC/IP routes (Type-2) and BUM replication lists (Type-3), and sets the shared anycast VTEP IP (`10.10.10.12`) on MLAG peers.
- **Why it is required**: Stretches Layer 2 across the routed L3 Clos fabric without STP/flood-and-learn scaling limits.
- **What happens if removed**: `server01` (`leaf01`/`02`) cannot reach `server02` (`leaf03`) at Layer 2 over `192.168.100.0/24`.
- **How to verify**: `sudo vtysh -c "show bgp l2vpn evpn"`, `nv show evpn`.
- **How to troubleshoot**: Verify matching VNIs (`1000100`), matching Route Targets (auto-derived as `1657:1000100` in source output), and underlay reachability to VTEP next-hops (`10.10.10.3`, `10.10.10.12`).
- **Alternatives**: Static VXLAN with multicast or head-end replication (no EVPN control plane).

> **Source Config Quirk**: `spine01` enables `nve vxlan enable on` (and `modules/evpn.j2` also renders `source address` and `route-export to-evpn`). A pure EVPN spine only forwards IP underlay packets and reflects/advertises `l2vpn-evpn` routes — it does **not** terminate VXLAN tunnels.

---

## 6. Host Netplan Bonding (`server01` / `server02`)

- **What it does**: `server01` configures `uplink` as an `802.3ad` LACP bond (`eth1`, `eth2`, `lacp-rate: fast`, `min-links: 1`, `transmit-hash-policy: layer3+4`) with `192.168.100.11/24`. `server02` configures `eth1` directly as `192.168.100.12/24`.
- **Why it is required**: Provides dual-homed throughput and failover for `server01`.
- **What happens if removed**: Loss of data-plane IP connectivity or redundancy.
- **How to verify**: `cat /proc/net/bonding/uplink`, `ifconfig` / `ip addr`, `route -n`.
- **How to troubleshoot**: Look for `Partner Mac Address: 00:00:00:00:00:00`, mismatched `Aggregator ID`, or `Partner Churn State: churned`.
- **Alternatives**: `active-backup` bonding (Lab 3) or routed host (BGP on the host / FRR).

---

## 7. Ansible Modular NVUE Templates (`playbook/nvue_templates/`)

- **What it does**: `deploy.yml` loads `host_vars/{{ inventory_hostname }}.yml` inside `pre_tasks`, picks `leaf_main.j2` or `spine_main.j2`, and invokes `nvidia.nvue.command` with `atomic: true`, `assume_yes: true`, `save: true`.
- **Why it is required**: Replaces error-prone manual CLI copy-paste with repeatable, version-controlled, atomic switch provisioning.
- **What happens if removed**: High risk of configuration drift (e.g., mismatched MLAG MAC/VNI/MTU) as fabric grows.
- **How to verify**: `ansible-playbook playbook/nvue_templates/deploy.yml -i ansible-hosts/hosts --syntax-check`.
- **How to troubleshoot**: Watch out for three documented pitfalls in `操作说明.md`:
  1. `nvidia.nvue.config` does not support `state: merged` in `nvidia.nvue 1.2.9` → use `nvidia.nvue.command`.
  2. Jinja2 `{% include %}` can trim trailing newlines → append `{{ '\n' }}` explicitly.
  3. YAML parses bare `on`/`off` as booleans `True`/`False` → normalize in Jinja2 (`mlag.j2`, `evpn.j2`).
- **Alternatives**: Terraform/OpenTofu, Nornir, or NVIDIA Air / ZTP declarative startup JSON.
