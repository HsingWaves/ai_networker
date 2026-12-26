# Hypothesis-Driven Lab Technical Validation (Lab 2 & Lab 3)

> **Sanitized Public Edition**: All lab credentials, password hashes, personal handles, and local paths are redacted. Every suspected defect is treated as a **hypothesis requiring live verification**, not an assumed root cause. Original source labs are untouched.

## Summary Matrix

| ID | Lab | Focus Area | Status | Key Hypothesis |
| :--- | :---: | :--- | :--- | :--- |
| **H01** | Lab 2 | LACP Negotiation | Observed Anomaly | `server01` `uplink` shows `Partner MAC 00:00:00:00:00:00`, split Aggregators, `churned` |
| **H02** | Lab 2 | MLAG Single State | Observed Anomaly | `leaf01:bond1` shows `mlag.status: single` despite `peer-alive: True` |
| **H03** | Lab 2 | LACP Bypass | Observed Config Risk | `lacp-bypass on` masks underlying LACP failure during ping tests |
| **H04** | Lab 3 | Anycast GW & Duplicate SVI | Observed Config Risk | `.2`/`.3` real SVI IPs duplicated across `leaf01/03` & `leaf02/04` inside stretched L2VNIs |
| **H05** | Lab 3 | VRF-Specific BGP | Observed Doc Bug | `leaf01/02` omit `vrf BLUE router bgp autonomous-system leaf` in lab guide |
| **H06** | Lab 3 | BGP Multipath | Latent Config Gap | `border01` omits `path-selection multipath aspath-ignore on` (hidden by shared spine ASN) |
| **H07** | Lab 3 | Border Redundancy | Observed SPOF | `border02` unconfigured; adding it without ASA HA causes asymmetric state drops |
| **H08** | Lab 2 | EVPN & Spine NVE | Minor Design Flaw | Spine enables `nve vxlan` & `route-export to-evpn`; `redistribute connected` lacks filtering |
| **H09** | Lab 3 | EVPN L2VNI Ping Anomaly | Observed Incomplete Output | `server01 -> server04` (`10.1.10.14`) capture shows 0 ICMP replies |
| **H10** | Lab 2/3 | Automation Hygiene | Observed Typo / Mismatch | `ansible_bcome_pass` typo (masked by `root` login); host MTU `1500` vs switch `9216` |

## Detailed Hypotheses (10 Required Fields Each)

### H01 — Lab 2: LACP Negotiation Failure (`server01` `uplink`)
- **Original source file**: Lab 2 `lab_config/lab_4_server_if_config.md` (lines 447–523)
- **Relevant configuration**: Netplan `mode: 802.3ad`, `lacp-rate: fast`, `min-links: 1`; switch `bond1` `mlag id 1`, `lacp-bypass on`.
- **Technical explanation**: 802.3ad requires both switch peers to exchange LACPDUs carrying MLAG system MAC `44:38:39:BE:EF:BB` so both host NICs join one Aggregator.
- **Expected behavior**: `Number of ports: 2`, valid Partner MAC, single Aggregator ID, zero churn.
- **Observed behavior**: `Number of ports: 1`, `Partner Mac Address: 00:00:00:00:00:00`, `eth1` Aggregator `2` vs `eth2` Aggregator `1`, `Partner Churn State: churned`.
- **Possible alternative explanations**: (1) Virtual bridge dropping slow-protocol frames (`01:80:c2:00:00:02`); (2) capture taken mid-convergence; (3) crossed cabling to wrong switch port.
- **Verification commands**: `cat /proc/net/bonding/uplink`; `sudo tcpdump -i eth1 ether proto 0x8809 -c 10`; `nv show interface bond1 bond lacp`; `nv show interface swp1 lldp`.
- **Proposed correction**: Verify cabling via LLDP, permit LACP multicast on virtual bridge, confirm matching `lacp-rate fast`.
- **Rollback procedure**: Re-apply original Netplan config via `netplan apply`.
- **Interview discussion points**: Never rely solely on `ping` to verify link aggregation health; always inspect bonding/LACP state.

### H02 — Lab 2: MLAG `bond1` in `single` State
- **Original source file**: Lab 2 `lab_config/lab_3_mlag.md` (lines 297–328)
- **Relevant configuration**: `nv set interface bond1 bond mlag id 1` on `leaf01`/`leaf02`.
- **Technical explanation**: `clagd` reports `dual` only when both peers have matching `mlag id` operational and synced over `peerlink.4094`.
- **Expected behavior**: `mlag.status: dual`.
- **Observed behavior**: `mlag.status: single` (`peer-alive: True`, zero consistency conflicts).
- **Possible alternative explanations**: (1) Output captured before `leaf02` `bond1` was applied; (2) `leaf02:swp1` down / host booting (`in-pkts: 0`); (3) mismatched `mlag id`.
- **Verification commands**: `nv show mlag`; `nv show interface bond1` (both leafs); `sudo clagctl`.
- **Proposed correction**: Ensure both peers apply identical `bond1` (`mlag id 1`) and host NICs are up.
- **Rollback procedure**: `nv config apply <previous_revision_id>`.
- **Interview discussion points**: Distinguish healthy `peerlink` (`peer-alive: True`) from healthy dual-homed host bond (`dual`).

### H03 — Lab 2: `lacp-bypass on` Masking Failure
- **Original source file**: Lab 2 `lab_config/lab_3_mlag.md` (lines 218, 237)
- **Relevant configuration**: `nv set interface bond1 bond lacp-bypass on`.
- **Technical explanation**: Allows an LACP port to forward traffic without receiving LACPDUs (designed for PXE boot).
- **Expected behavior**: Forward during PXE; negotiate full LACP once OS loads.
- **Observed behavior**: Ping succeeded despite `Partner Mac Address: 00:00:00:00:00:00`.
- **Possible alternative explanations**: (1) Deliberate workaround for virtualized hypervisor; (2) leftover PXE baseline config.
- **Verification commands**: `nv show interface bond1 bond`; temporarily unset `lacp-bypass` in lab to test whether ping drops.
- **Proposed correction**: Disable `lacp-bypass` outside PXE imaging windows so LACP faults fail loudly.
- **Rollback procedure**: `nv set interface bond1 bond lacp-bypass on && nv config apply -y`.
- **Interview discussion points**: Discuss availability vs silent redundancy loss when using bypass features.

### H04 — Lab 3: Anycast Gateway & Duplicate Real SVI IPs
- **Original source file**: Lab 3 `lab_config/lab_3_leaf_vlan_and_vrr.md` (lines 463–585)
- **Relevant configuration**: `leaf01`/`leaf03` both use `.2/24`, `leaf02`/`leaf04` both use `.3/24` on VLANs `10/20/30` (all share VRR `.1/24`).
- **Technical explanation**: Real SVI IPs should uniquely identify each leaf inside a stretched L2VNI, while only the VRR virtual IP is shared.
- **Expected behavior**: Unique per-leaf SVI IPs (`.2`, `.3`, `.4`, `.5`) + shared VRR `.1/24`.
- **Observed behavior**: Duplicate `.2`/`.3` across pods.
- **Possible alternative explanations**: (1) `arp-nd-suppress on` reduces direct conflict exposure when SVIs aren't pinged; (2) copy-paste from single-pod snippet.
- **Verification commands**: `nv show interface vlan10,vlan20,vlan30 ip address` on all 4 leafs; `sudo vtysh -c "show evpn arp-cache vni 10"`.
- **Proposed correction**: Assign `.4/24` to `leaf03` and `.5/24` to `leaf04`.
- **Rollback procedure**: Restore previous NVUE revision.
- **Interview discussion points**: Explain real SVI IP vs Anycast virtual IP roles in EVPN fabrics.

### H05 — Lab 3: Missing `vrf BLUE` BGP ASN on `leaf01`/`leaf02`
- **Original source file**: Lab 3 `lab_config/lab_7_leaf_spine_evpn_vxlan.md` (lines 1012–1047)
- **Relevant configuration**: `vrf RED` ASN repeated twice; `vrf BLUE` ASN omitted on `leaf01`/`leaf02`.
- **Technical explanation**: Each VRF BGP instance needs an explicit ASN to initialize cleanly.
- **Expected behavior**: Explicit `nv set vrf BLUE router bgp autonomous-system leaf` on all 4 leafs.
- **Observed behavior**: Lab guide omits it on `leaf01`/`02`, yet later captures show `BLUE` working on `border01`.
- **Possible alternative explanations**: (1) Author fixed it live before capturing later output; (2) NVUE/FRR inherited default VRF ASN in that specific build.
- **Verification commands**: `nv show vrf BLUE router bgp`; `sudo vtysh -c "show ip bgp vrf BLUE summary"`.
- **Proposed correction**: Add the explicit command on `leaf01`/`02` via Ansible template.
- **Rollback procedure**: `nv unset vrf BLUE router bgp autonomous-system && nv config apply -y`.
- **Interview discussion points**: Config-as-code eliminates runbook copy-paste drift.

### H06 — Lab 3: `border01` Omitting `multipath aspath-ignore on`
- **Original source file**: Lab 3 `lab_config/lab_9_spine_border_bgp_evpn.md` (lines 1335–1377)
- **Relevant configuration**: `border01` omits `path-selection multipath aspath-ignore on`.
- **Technical explanation**: eBGP multipath across different ASNs requires `aspath-ignore` (same AS-Path length).
- **Expected behavior**: Consistent multipath configuration across all leaf/border nodes.
- **Observed behavior**: `border01` still showed 4-way ECMP because all 4 spines share Auto-ASN `4200000000`.
- **Possible alternative explanations**: (1) Shared spine ASN keeps AS-Paths identical; (2) default NVUE behavior.
- **Verification commands**: `sudo vtysh -c "show running-config bgp"`; `sudo vtysh -c "show ip route bgp"` on `border01`.
- **Proposed correction**: Add `multipath aspath-ignore on` on `border01`.
- **Rollback procedure**: Unset `multipath aspath-ignore` and apply.
- **Interview discussion points**: Latent bugs hide until an architectural change (e.g., unique spine ASNs) exposes them.

### H07 — Lab 3: `border02` Unconfigured (`border01` SPOF)
- **Original source file**: Lab 3 `ansible-hosts/hosts`, `lab_8`, `lab_9`, `lab_11`
- **Relevant configuration**: `border02` exists in inventory/init configs only; NetQ shows 9 switches (omits `border02`).
- **Technical explanation**: All inter-VRF EVPN Type-5 routes point only to `border01` (`10.255.255.21`).
- **Expected behavior**: Redundant border exit for `RED ↔ BLUE`.
- **Observed behavior**: Single border leaf (`border01` SPOF).
- **Possible alternative explanations**: (1) Intentional simplification to avoid ASA asymmetric state drops; (2) VM RAM limits.
- **Verification commands**: Check `swp6` on `spine01` and `10.1.30.0/24` next-hop in `vrf RED`.
- **Proposed correction**: Deploy `border02` paired with HA firewall clustering (Active/Standby or Active/Active).
- **Rollback procedure**: Shut down `border02` uplinks (`swp6` on spines).
- **Interview discussion points**: Adding L3 border redundancy without stateful firewall sync creates asymmetric TCP drops.

### H08 — Lab 2: Spine NVE/VXLAN Config & Underlay Redistribution
- **Original source file**: Lab 2 `lab_config/lab_6_evpn.md` & `templates/modules/evpn.j2`
- **Relevant configuration**: Spine enables `nve vxlan enable on`; `redistribute connected` lacks route-map filtering.
- **Technical explanation**: Pure spines route underlay IP and exchange EVPN routes without terminating VXLAN tunnels.
- **Expected behavior**: Clean L3 spine with `l2vpn-evpn` AF only and `/32`-only loopback advertisement.
- **Observed behavior**: Extra overlay config present on `spine01` (functions normally in small lab).
- **Possible alternative explanations**: (1) Template reuse across leaf/spine; (2) simplifying lab instructions.
- **Verification commands**: `nv show nve vxlan` & `sudo vtysh -c "show evpn vni"` on `spine01`.
- **Proposed correction**: Split `spine_evpn.j2` from `leaf_evpn.j2`; filter `redistribute connected` via prefix-list/route-map.
- **Rollback procedure**: Revert template in Git and re-run `deploy.yml --limit spine01`.
- **Interview discussion points**: Role-specific templating enforces clean underlay/overlay separation.

### H09 — Lab 3: Unreplied `server01 → server04` (`10.1.10.14`) Ping
- **Original source file**: Lab 3 `lab_config/lab_7_leaf_spine_evpn_vxlan.md` & `lab_10_asa.md`
- **Relevant configuration**: Same-VLAN (`10`, L2VNI `10`, VRF `RED`) ping across `leaf01 → leaf03`.
- **Technical explanation**: Should complete over VXLAN L2VNI without crossing `FW1`.
- **Expected behavior**: 0% loss ICMP replies (`ttl=64`).
- **Observed behavior**: Capture stops before any reply lines.
- **Possible alternative explanations**: (1) Terminal snippet truncated / Ctrl+C; (2) `server04` down despite cached route; (3) duplicate SVI conflict (H04) or stale ARP.
- **Verification commands**: `ping -c 4 10.1.10.14`; `ip neigh show 10.1.10.14`; `show evpn mac vni 10`; `tcpdump -i eth1 icmp`.
- **Proposed correction**: Re-verify live after fixing H04.
- **Rollback procedure**: Read-only diagnostic (no rollback needed).
- **Interview discussion points**: Evidence integrity — never mark a test passing without reply lines.

### H10 — Lab 2 & 3: `ansible_bcome_pass` Typo & Host MTU Mismatch
- **Original source file**: `ansible-hosts/hosts` (both labs); `server*/config.yaml`
- **Relevant configuration**: `ansible_bcome_pass` (missing `e`); host MTU `1500` vs switch MTU `9216`.
- **Technical explanation**: Typo prevents Ansible from reading `become` password variable; MTU `1500` works for small packets but leaves jumbo untested.
- **Expected behavior**: `ansible_become_pass` via Ansible Vault; explicit MTU policy.
- **Observed behavior**: Typo present in both inventories.
- **Possible alternative explanations**: (1) `ansible_user=root` makes `become` password unnecessary; (2) switch MTU `9216` intentionally only provides VXLAN headroom.
- **Verification commands**: `ansible-inventory -i ansible-hosts/hosts --list`; `ping -M do -s 1472 <dst>` & `8972`.
- **Proposed correction**: Fix typo, vault secrets, and document host MTU intentionally.
- **Rollback procedure**: Revert inventory via Git.
- **Interview discussion points**: How `root` SSH login masks privilege-escalation variable bugs in Ansible.
