# Lab 2 Failure Scenarios (12 Scenarios)

Each scenario covers **Trigger**, **Symptom**, **Detection Command**, **Root Cause**, and **Remediation**.

---

### Scenario 1: LACP Negotiation Failure Masked by `lacp-bypass` *(Observed in Source Lab!)*
- **Trigger**: `bond1` on `leaf01`/`leaf02` uses `lacp-bypass on` while LACP PDUs fail to negotiate properly with `server01`.
- **Symptom**: `ping` succeeds over one link, giving a false sense of health, while throughput and redundancy are degraded.
- **Detection**: `nv show interface bond1` shows `mlag.status: single`; `cat /proc/net/bonding/uplink` on `server01` shows `Number of ports: 1`, `Partner Mac Address: 00:00:00:00:00:00`, `eth1` in Aggregator 2 vs `eth2` in Aggregator 1, `Partner Churn State: churned`.
- **Root Cause**: LACP PDUs dropped, mismatched `bond` config, or VM virtual switch bridge filtering slow-protocol LACP frames (`01:80:c2:00:00:02`).
- **Remediation**: Verify both peers' `bond1` (`lacp-rate fast`, `mlag id 1`), confirm virtual hypervisor passes LACP PDUs, then temporarily disable `lacp-bypass` to verify genuine `dual` state.

### Scenario 2: MLAG Peerlink Down (Split-Brain Protection)
- **Trigger**: Both `swp9` and `swp10` between `leaf01` and `leaf02` fail.
- **Symptom**: `leaf01` stays `primary`, `leaf02` (`secondary`) brings down MLAG member ports (`bond1`) to prevent dual-active forwarding loops (assuming `backup` over `mgmt` VRF is still alive).
- **Detection**: `nv show mlag` shows `peer-alive: False`, `backup-active: True`.
- **Root Cause**: Dual fiber cut, misconfigured peerlink bond, or MTU mismatch.
- **Remediation**: Restore `swp9-10`, verify `peerlink.4094` comes up, confirm `peer-alive: True` and `consistency-checker` shows zero conflicts.

### Scenario 3: MLAG Peerlink AND Backup IP Both Down (True Split-Brain)
- **Trigger**: `swp9-10` down **and** `mgmt` VRF (`10.1.1.221`/`222`) unreachable simultaneously.
- **Symptom**: Both `leaf01` and `leaf02` assume `primary`, causing duplicate BUM flooding, unstable MAC tables, and blackholed return traffic on `10.10.10.12`.
- **Detection**: `nv show mlag` reports both nodes acting as `primary` with `peer-alive: False` and `backup-active: False`.
- **Root Cause**: Loss of out-of-band management network concurrently with peerlink outage.
- **Remediation**: Restore `mgmt` connectivity immediately to re-establish backup heartbeat, then repair peerlink.

### Scenario 4: MLAG Secondary Reload Without `init-delay`
- **Trigger**: `leaf02` reboots while `init-delay` is removed (`0`).
- **Symptom**: Transient packet drop on `server01` traffic hashed to `leaf02` before BGP/EVPN learns remote MACs (`server02`).
- **Detection**: Brief ping loss during reload; `nv show mlag` shows `init-delay: 0`.
- **Root Cause**: MLAG bond ports come up faster than FRR BGP Unnumbered and EVPN Type-2 convergence.
- **Remediation**: Keep `nv set mlag init-delay 10` (or tune higher, e.g., `60–180s` in large production fabrics).

### Scenario 5: Mismatched MLAG `shared-address` (Anycast VTEP)
- **Trigger**: `leaf01` advertises `10.10.10.12` while `leaf02` omits or misconfigures `nv set nve vxlan mlag shared-address`.
- **Symptom**: `leaf03` sees inconsistent next-hops or asymmetric VXLAN drops for `server01`.
- **Detection**: `nv show mlag consistency-checker` flags `anycast-ip` conflict; `show bgp l2vpn evpn` shows `10.10.10.2` instead of `10.10.10.12`.
- **Root Cause**: Manual config drift between MLAG peers.
- **Remediation**: Synchronize `nve vxlan mlag shared-address 10.10.10.12` via Ansible template across both peers.

### Scenario 6: Single-Spine (`spine01`) Failure — Total Fabric Isolation
- **Trigger**: `spine01` crashes, reloads, or loses power.
- **Symptom**: `leaf01`/`leaf02` retain local `server01` connectivity, but **100% of traffic to `leaf03`/`server02` fails**.
- **Detection**: `nv show vrf default router bgp neighbor` shows `swp11` `Active`/`Idle`; `10.10.10.3/32` disappears from RIB.
- **Root Cause**: Lab 2 has only 1 spine (no redundancy / no ECMP).
- **Remediation**: Restore `spine01`; architecturally upgrade to ≥2 (or 4, as in Lab 3) spines.

### Scenario 7: BGP Unnumbered Neighbor Stuck in `Active`/`Idle`
- **Trigger**: IPv6 link-local disabled, `swp11` down, or wrong `remote-as` value (e.g., `internal` instead of `external`).
- **Symptom**: `leaf01` cannot learn `10.10.10.3/32`, breaking EVPN peering and VXLAN.
- **Detection**: `sudo vtysh -c "show ip bgp summary"` shows `Active`/`Idle` or `Connect`; `nv show interface swp11` lacks `fe80::`.
- **Root Cause**: RFC 5549 relies on IPv6 Router Advertisements (RAs) to discover peers dynamically.
- **Remediation**: Verify link `up`, ensure IPv6 RA is active, and confirm `remote-as external` with unique ASNs.

### Scenario 8: VNI Mismatch on VLAN `100`
- **Trigger**: `leaf03` maps VLAN `100` to `vni 1000200` instead of `1000100`.
- **Symptom**: BGP underlay is healthy and `server01` pings its gateway, but `server01 ↔ server02` fails completely.
- **Detection**: `sudo vtysh -c "show bgp l2vpn evpn"` shows `RT:1657:1000200` from `leaf03` vs `RT:1657:1000100` on `leaf01`.
- **Root Cause**: Auto-derived EVPN Route Target (`ASN:VNI`) does not match, so routes are rejected.
- **Remediation**: Align `nv set bridge domain br_default vlan 100 vni 1000100` on all participating leafs.

### Scenario 9: VXLAN Underlay MTU Too Low (Fragmentation / Blackhole)
- **Trigger**: Switch port MTU left at `1500` while host sends `1500`-byte IP frames over VXLAN (+50 bytes outer overhead = `1550` bytes).
- **Symptom**: Small pings (`56 B`) succeed, but SSH/SCP/large transfers hang or drop silently.
- **Detection**: `ping -M do -s 1472 192.168.100.12` fails; `nv show interface brief` shows MTU `1500`.
- **Root Cause**: VXLAN adds outer Ethernet + IPv4 + UDP + VXLAN headers (`50` bytes without VLAN tag).
- **Remediation**: Set underlay and `bond1` MTU to `9216` (all switches already use `9216` in Lab 2) and test with DF bit set.

### Scenario 10: VRR Virtual IP or MAC Mismatch Between MLAG Peers
- **Trigger**: `leaf02` configures a different `vrr mac-address` or omits `ip vrr state up`.
- **Symptom**: Intermittent routing failures or ARP flap when traffic from `server01` hashes onto `leaf02`.
- **Detection**: `nv show interface vlan100 ip vrr` differs between `leaf01` and `leaf02`.
- **Root Cause**: Manual configuration inconsistency.
- **Remediation**: Enforce identical `vrr address 192.168.100.254/24` and `vrr mac-address 00:00:00:00:01:00` via Jinja2 template.

### Scenario 11: Ansible `ansible_bcome_pass` Typo Causes Host Playbook Failure *(Observed in Source Lab!)*
- **Trigger**: Running `start_lab.yml` or privilege-escalated tasks against `[host]` group.
- **Symptom**: `sudo` authentication fails on `server01`/`server02`.
- **Detection**: Inspect `ansible-hosts/hosts` line 26: `ansible_bcome_pass` (missing `e`).
- **Root Cause**: Variable name typo silently ignored by Ansible.
- **Remediation**: Rename to `ansible_become_pass` and store secret in Ansible Vault.

### Scenario 12: NVUE YAML Boolean Normalization Error (`True` vs `'on'`) *(Documented in Source Lab!)*
- **Trigger**: Putting bare `lacp_bypass: on` or `enable: on` in `host_vars/*.yml` without string normalization in Jinja2.
- **Symptom**: `nvidia.nvue.command` fails with `lacp-bypass True is not one of ['on', 'off']`.
- **Detection**: Ansible failure output during template rendering.
- **Root Cause**: YAML 1.1 parses unquoted `on`/`off`/`yes`/`no` as Python booleans `True`/`False`.
- **Remediation**: Quote strings (`'on'`) in YAML and retain the normalization filter already implemented in `modules/mlag.j2` and `modules/evpn.j2`.
