# Cumulus Linux 5.x NVUE and BGP Unnumbered (RFC 5549)

> **Evidence Labels**: Underlay BGP Unnumbered commands verified on **Cumulus Linux 5.12.1** (Lab 2/3 source configs); EVPN/VXLAN, Ansible/NVUE workflow, and RoCE lossless QoS profiles reference **Cumulus Linux 5.15–5.16.x** syntax. Always label and distinguish `[Verified]` commands from `[Illustrative]` templates.

## 1. Overview

**NVIDIA Cumulus Linux 5.x** combines a Linux-native networking stack (FRRouting, netlink, VLAN-aware bridges) with **NVUE (NVIDIA User Experience)** — a declarative, API-first CLI and configuration model. Paired with **BGP Unnumbered (RFC 5549)**, **EVPN/VXLAN** overlays, and built-in **RoCE lossless QoS profiles**, it turns complex AI fabric provisioning into repeatable, versioned operations.

In a two-tier Leaf-Spine Clos fabric, NVUE lets operators manage underlay routing, MLAG dual-homing, overlay VNIs, and PFC/ECN congestion parameters from a single YAML object model that supports atomic commits, diffs, rollbacks, and Ansible automation.

## 2. Problem Statement

Classic switch CLIs create three operational bottlenecks in GPU training and multi-rack data center fabrics:

1. **Imperative ordering bugs**: Line-by-line configuration makes partial commits and inconsistent states common across leaf-spine pairs.
2. **Point-to-point IPv4 sprawl**: Assigning and tracking `/31` subnets across hundreds or thousands of leaf-spine links wastes operational effort and invites typo-driven outages.
3. **Configuration drift across QoS and overlay layers**: Manually syncing BGP neighbors, VLAN-to-VNI mappings, MLAG shared VTEPs, and RoCE PFC/ECN profiles across dozens of switches leads to silent mismatches that degrade collective communication or drop packets under synchronized bursts.

## 3. Technical Background

- **NVUE** stores a revisioned YAML object tree (`pending` → `applied` → `saved`), exposes a REST API, validates candidate changes before commit, and supports atomic commits (`nv config apply -y`), persistence across reboots (`nv config save`), and rollback (`nv config apply <rev_id>`).
- **BGP Unnumbered (RFC 5549)** exchanges IPv4 NLRI with IPv6 link-local (`fe80::...`) next-hops over interfaces sending **IPv6 Router Advertisements (RFC 4861)** — eliminating per-link IPv4 point-to-point subnets entirely while preserving `/32` loopback addresses for router IDs and VTEPs.
- **EVPN/VXLAN Overlay** reuses the exact same eBGP sessions to carry the `l2vpn-evpn` address family, advertising host MAC/IP reachability (**Type-2**) and remote VTEP membership for BUM traffic (**Type-3 / IMET**).
- **RoCEv2 Lossless QoS Profile** packages DSCP/PCP classification, traffic-class scheduling (ETS/DWRR and strict priority), ECN marking thresholds, PFC pause priority, and LLDP DCBX application TLV (`UDP 4791`) into a declarative NVUE template.

## 4. Architecture

```mermaid
flowchart LR
    DEV["Operator / Ansible"] -->|"nv set ... / REST API"| NVUE["NVUE Revision Engine<br/>(pending -> applied -> saved)"]
    NVUE --> FRR["FRRouting (BGP/EVPN)"]
    NVUE --> KERN["Linux Kernel (bridge/VXLAN/VRF)"]
    FRR <-->|"IPv6 RA + eBGP (fe80::)"| PEER["Neighbor Switch"]
```

## 5. How It Works

1. **Neighbor Discovery via IPv6 RAs**: Bringing a routed switch port (`swp*`) `up` allows FRR to advertise and receive IPv6 Router Advertisements containing each peer's link-local address (`fe80::...`).
2. **Dynamic eBGP Peering (`remote-as external`)**: Configuring `neighbor <swp> remote-as external` accepts any peer whose ASN differs from the local ASN. No peer IP or peer ASN needs to be hardcoded per link.
3. **Cumulus Auto-ASN (2-Tier Clos Only)**:
   - `autonomous-system spine` resolves to the predefined private ASN `4200000000`.
   - `autonomous-system leaf` derives a unique 4-byte private ASN from the switch MAC address. Because it is MAC-derived, never hardcode or copy a leaf's runtime ASN onto another switch.
   - *Scope warning*: Role-based Auto-ASN is designed for **2-tier Leaf-Spine** topologies. Expanding to a 3-tier Clos (with Super-Spines) requires explicit ASN planning.
4. **ECMP Across Distinct ASNs**: `multipath aspath-ignore on` ensures ECMP installs parallel next-hops across spines even when upstream switches use distinct ASNs.
5. **Control-Plane Reuse for EVPN**: Once the underlay eBGP session is `Established`, enabling `l2vpn-evpn` on the same interface-based neighbor exchanges EVPN routes without building a separate overlay peering mesh.
6. **Anycast VTEP for MLAG Pairs**: MLAG leaf peers share an `mlag shared-address` loopback VTEP IP so remote leafs treat the dual-homed pair as a single logical VXLAN endpoint and spread flows across both leaves via underlay ECMP.

## 6. Configuration Examples

### 6.1 Underlay BGP Unnumbered (Leaf & Spine)

**[Verified — Cumulus Linux 5.12.1]** — Leaf underlay using Auto-ASN and explicit loopback advertisement:

```shell
nv set system hostname leaf01
nv set interface lo ip address 10.255.255.1/32
nv set interface swp11-14 link state up
nv set router bgp autonomous-system leaf
nv set router bgp router-id 10.255.255.1
nv set vrf default router bgp neighbor swp11 remote-as external
nv set vrf default router bgp path-selection multipath aspath-ignore on
nv set vrf default router bgp address-family ipv4-unicast network 10.255.255.1/32
nv config apply -y
nv config save
```

**[Illustrative — Adapted for 2-Tier Spine]** — Corresponding spine configuration peering with multiple leaf downlinks:

```shell
nv set system hostname spine01
nv set interface lo ip address 10.255.255.250/32
nv set interface swp1-3 link state up
nv set router bgp autonomous-system spine
nv set router bgp router-id 10.255.255.250
nv set vrf default router bgp neighbor swp1 remote-as external
nv set vrf default router bgp neighbor swp2 remote-as external
nv set vrf default router bgp neighbor swp3 remote-as external
nv config apply -y
nv config save
```

> **Note on `redistribute connected`**: In lab setups, `nv set vrf default router bgp address-family ipv4-unicast redistribute connected state enabled` is often used to advertise loopbacks quickly. In production fabrics, prefer explicit `network` statements or a prefix-list route-map so host/SVI subnets do not leak into the underlay RIB.

### 6.2 EVPN/VXLAN Overlay on Existing BGP Unnumbered Peers

**[Illustrative — Cumulus Linux 5.16.x Syntax]** — Map a tenant/service VLAN to a VNI, define local and MLAG-shared VTEPs, and activate `l2vpn-evpn` on the existing uplink neighbor:

```shell
# On Leaf (MLAG pair member; omit mlag shared-address on standalone leafs)
nv set bridge domain br_default vlan 100 vni 1000100
nv set nve vxlan source address 10.255.255.1
nv set nve vxlan mlag shared-address 10.255.255.12
nv set evpn state enabled
nv set vrf default router bgp address-family l2vpn-evpn state enabled
nv set vrf default router bgp neighbor swp11 address-family l2vpn-evpn state enabled
nv config apply -y
nv config save
```

On the Spine, only the `l2vpn-evpn` address family is enabled on each leaf-facing neighbor — spines do not need VLAN-to-VNI mappings or VTEP source addresses:

```shell
nv set vrf default router bgp address-family l2vpn-evpn state enabled
nv set vrf default router bgp neighbor swp1 address-family l2vpn-evpn state enabled
nv set vrf default router bgp neighbor swp2 address-family l2vpn-evpn state enabled
nv set vrf default router bgp neighbor swp3 address-family l2vpn-evpn state enabled
nv config apply -y
nv config save
```

### 6.3 NVUE RoCE Lossless QoS Profile

**[Verified Syntax — Cumulus Linux 5.15–5.16.x]** — Enable the built-in RoCE lossless template and size PFC buffer headroom for the link distance (example below uses a `3`-meter intra-rack/lab cable):

```shell
nv set qos roce state enabled
nv set qos roce mode lossless
nv set qos pfc default-global switch-priority 3
nv set qos pfc default-global cable-length 3
nv config apply -y
nv config save
```

> **Version Syntax Note**: Earlier Cumulus Linux 5.x releases used `nv set qos roce enable on`, whereas 5.15+ / 5.16.x standardize on `nv set qos roce state enabled`. Always confirm against `nv set qos roce ?` on your target image.

Under default lossless templates, Cumulus maps traffic as follows:
- **Ordinary / lossy traffic** (`DSCP 0–7`, `P0`) → `TC0` (`DWRR-50%`)
- **RoCEv2 data** (commonly `DSCP 26`, `P3`) → `TC3` (`DWRR-50%`, PFC-protected, ECN-enabled)
- **CNP control packets** (commonly `DSCP 48`, `P6`) → `TC6` (`strict-priority`)
- **LLDP App TLV** advertises RoCEv2 (`UDP 4791`) on priority `3` so compatible NICs align automatically.

### 6.4 Ansible + NVUE Automation Pattern

**[Illustrative — Template-Driven Deployment]** — For multi-rack fabrics, keep per-switch parameters in `host_vars/<hostname>.yml` and compose role-specific Jinja2 templates (`leaf_main.j2` including modular files such as `base.j2`, `interfaces.j2`, `mlag.j2`, `bgp.j2`, and `evpn.j2`).

Minimal `host_vars/leaf01.yml` excerpt:

```yaml
hostname: leaf01
loopback_ip: 10.255.255.1/32
bgp:
  asn: leaf
  router_id: 10.255.255.1
  neighbors:
    - name: swp11
      remote_as: external
vlans:
  - id: 100
    ip: 192.168.100.1/24
    vni: 1000100
evpn:
  vxlan_anycast_ip: 10.255.255.12
```

Minimal Ansible task using the official `nvidia.nvue.command` module for atomic apply-and-save:

```yaml
- name: Render and apply NVUE configuration atomically
  hosts: cumulus
  gather_facts: false
  serial: 1
  pre_tasks:
    - name: Load device variables
      ansible.builtin.include_vars:
        file: "{{ playbook_dir }}/host_vars/{{ inventory_hostname }}.yml"
    - name: Select role template
      ansible.builtin.set_fact:
        target_template: "{{ 'templates/leaf_main.j2' if 'leaf' in group_names else 'templates/spine_main.j2' }}"
  tasks:
    - name: Push, apply, and save NVUE config
      nvidia.nvue.command:
        template: "{{ lookup('template', target_template) }}"
        atomic: true
        assume_yes: true
        save: true
```

Using `atomic: true` clears stale pending revisions before applying the rendered command set, preventing partial drift when re-running playbooks.

## 7. Verification Commands

### 7.1 NVUE, Underlay BGP, and EVPN/VXLAN

| Check | Command | What to Confirm |
| :--- | :--- | :--- |
| System & Release | `nv show system` | Expected Cumulus Linux 5.x version and hostname |
| Interface & Link-Local | `nv show interface brief` | `swp*` operational state `up` and `fe80::` assigned |
| Config Diff / History | `nv config diff` / `nv config history` | Zero unintended `pending` changes; clean revision trail |
| Underlay BGP Summary | `sudo vtysh -c "show ip bgp summary"` | Numeric `State/PfxRcd` (not `Active`/`Idle`); expected runtime ASNs |
| BGP Table & Next-Hops | `sudo vtysh -c "show ip bgp"` | Remote `/32` loopbacks learned via `swp*` interfaces |
| ECMP Underlay Route | `sudo vtysh -c "show ip route <vtep_ip>/32"` | `Status: Installed`, `Known via "bgp"`, `fe80::... via swp*` |
| EVPN Peer Summary | `sudo vtysh -c "show bgp l2vpn evpn summary"` | All leaf/spine peers established with received EVPN routes |
| VLAN-to-VNI & Remote VTEP | `nv show bridge domain br_default vlan 100` | VNI active, `Mac Learning` `disabled` (EVPN control plane), `Head End Replication` lists remote VTEP |

### 7.2 RoCE Lossless QoS, PFC, and ECN Inspection

| Check | Command | What to Confirm |
| :--- | :--- | :--- |
| Global RoCE Profile | `nv show qos roce` | `state enabled`, `mode lossless`, `pfc-priority 3`, `rx-enabled`/`tx-enabled`, `cable-length`, `congestion-mode ECN` |
| ECN Thresholds & TCs | `nv show qos roce` *(congestion-control block)* | `enabled-tc` includes RoCE TC (e.g., `0,3`), expected `min-threshold` / `max-threshold` / `probability` |
| Priority & Scheduler Maps | `nv show qos roce` *(SP→TC table)* | RoCE priority mapped to lossless TC; CNP priority mapped to `strict-priority` |
| Machine-Readable QoS / Counters | `nv -o json show interface swp1 qos` | Structured counters/settings for automation scripts (note: unit bases may differ from `nv show qos roce` human-readable output) |
| PFC Pause Frame Activity | `ethtool -S swp1 \| grep -iE 'pfc\|pause\|ecn'` | Watch for unexpected sustained pause bursts or growing drop counters |

## 8. Common Failure Scenarios

1. **Uncommitted NVUE Changes**: Running `nv set ...` without `nv config apply -y` leaves commands staged in `pending`; forgetting `nv config save` loses applied config on reboot.
2. **Missing `fe80::` / Carrier Down**: BGP Unnumbered stays in `Active` or `Idle` if the physical link is down, MTU/optic negotiation fails, or IPv6 link-local addresses are disabled on the interface.
3. **`remote-as external` with Identical ASN**: If two peers accidentally share the same ASN (e.g., misapplied `autonomous-system spine` or copied MAC-derived ASN), eBGP peering will not form.
4. **Auto-ASN Used in a 3-Tier Clos**: Extending `autonomous-system leaf` / `spine` directly to Super-Spine designs causes ASN collisions or suboptimal paths; explicit ASN allocation is required above two tiers.
5. **Unfiltered `redistribute connected`**: Advertises host/SVI subnets into the underlay BGP table instead of keeping the underlay restricted to `/32` loopback/VTEP reachability.
6. **EVPN Neighbor Missing `l2vpn-evpn` Activation**: Underlay IPv4 routes work, but MAC/IP Type-2 and IMET Type-3 routes never propagate because `address-family l2vpn-evpn state enabled` was omitted on either the leaf or spine neighbor.
7. **Asymmetric MLAG Shared VTEP**: If only one leaf in an MLAG pair advertises or configures the `mlag shared-address`, remote leafs either blackhole traffic or lose active-active ECMP across the pair.
8. **RoCE QoS Mismatch (DSCP/PFC/Cable Length)**: If switch `pfc-priority` or ECN trust mode (`dscp`/`pcp`) does not match NIC markings, or `cable-length` is undersized for long optical links, PFC headroom overflows and causes packet drops during synchronized GPU bursts.

## 9. Troubleshooting Methodology

Follow a strict bottom-up sequence so you isolate the failing layer quickly:

1. **Configuration State**: Run `nv config diff` to verify nothing is stuck in `pending`, and check `nv config history` if the fault followed a recent change.
2. **Physical & Link-Local Layer**: Run `nv show interface brief` to verify `swp*` operational state is `up` and each uplink carries an `fe80::` address.
3. **Underlay BGP & ECMP**: Inspect `sudo vtysh -c "show ip bgp summary"` for `Established` sessions and numeric `PfxRcd`, then confirm remote `/32` VTEP loopbacks are installed in `show ip route <vtep_ip>/32`.
4. **Overlay EVPN & VXLAN**: Run `sudo vtysh -c "show bgp l2vpn evpn summary"` to confirm EVPN route exchange, and `nv show bridge domain br_default vlan <id>` to confirm `VNI` mapping and `Head End Replication` remote VTEP discovery.
5. **Data-Plane Reachability & MTU**: Validate end-to-end reachability (including jumbo frames if using `MTU 9216`) between hosts across leafs before launching collective tests.
6. **Lossless RoCE QoS**: Verify `nv show qos roce` confirms `state enabled`, `mode lossless`, matching PFC priority, ECN thresholds, and CNP strict-priority scheduling; check `ethtool -S <iface>` for unexpected PFC storming or egress drops.

## 10. Design Trade-Offs

- **Auto-ASN vs Explicit ASNs**: Auto-ASN accelerates lab builds and 2-tier Clos bootstrap, whereas explicit structured ASNs simplify large-scale auditing, route-policy design, and 3-tier Super-Spine expansion.
- **NVUE vs Legacy `ifupdown2` / FRR Files**: NVUE adds atomic revisioning, REST API support, and clean Ansible integration (`nvidia.nvue.command`), at the cost of adopting a newer command hierarchy.
- **EVPN/VXLAN Overlay vs Pure Layer 3 Clos**: EVPN/VXLAN cleanly supports multi-tenant L2 stretch and dual-homed MLAG access across racks, whereas pure L3 fabrics reduce encapsulation and control-plane complexity when hosts are single-homed (e.g., rail-optimized GPU training pods).
- **RoCE Lossless (`PFC + ECN`) vs Lossy Recovery**: The NVUE lossless template protects against peak synchronized burst drops across vendors using standard ECN/CNP and PFC, while lossy profiles paired with packet trimming require coordinated switch and NIC support.

## 11. Interview Questions and Answers

1. **What RFC underpins BGP Unnumbered IPv4-over-IPv6 next-hop?**  
   **RFC 5549** (extended next-hop encoding) paired with **RFC 4861** IPv6 Router Advertisements for dynamic link-local neighbor discovery.
2. **How do you roll back a bad NVUE change safely?**  
   Run `nv config history` to identify the last known-good revision ID, apply it with `nv config apply <rev_id> -y`, and verify with `nv config diff`.
3. **Why is `remote-as external` used instead of hardcoding peer ASNs?**  
   It keeps leaf and spine configuration templates uniform and dynamically establishes eBGP peering with any neighbor using a different ASN.
4. **Why must you be cautious with `autonomous-system leaf` when moving from a 2-tier to a 3-tier Clos?**  
   Cumulus Auto-ASN is scoped to 2-tier Leaf-Spine fabrics (fixed `4200000000` on spines, MAC-derived on leafs). Three-tier designs with Super-Spines require explicit ASN planning to avoid unintended collisions or path loops.
5. **What is the role of `mlag shared-address` in an EVPN/VXLAN fabric?**  
   It configures an anycast VTEP IP shared by both MLAG peer leafs so remote leafs treat the dual-homed pair as a single logical VXLAN endpoint and load-balance flows across both switches via underlay ECMP.
6. **How do you distinguish EVPN Type-2 from Type-3 routes during verification?**  
   **Type-2** advertises host MAC/IP reachability behind a VTEP for known unicast forwarding; **Type-3 (IMET)** advertises VNI membership to build head-end replication lists for BUM traffic.
7. **In Cumulus Linux 5.x, which single command gives a consolidated view of RoCE lossless mode, PFC, ECN, and DSCP/TC mappings?**  
   `nv show qos roce`.

## 12. References

- **IETF RFC 5549** — *Advertising IPv4 NLRI with an IPv6 Next Hop*
- **IETF RFC 4861** — *Neighbor Discovery for IP version 6 (IPv6)*
- **NVIDIA Cumulus Linux 5.x User Guide** — *NVUE, BGP Unnumbered, EVPN/VXLAN, and RoCE QoS*
- **NVIDIA Ansible Collection (`nvidia.nvue`)** — *Declarative NVUE Automation*
