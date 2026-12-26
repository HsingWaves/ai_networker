# Lab 3 Failure Scenarios (12 Scenarios)

---

### Scenario 1: Missing `vrf BLUE` BGP ASN on `leaf01`/`leaf02` *(Observed in Source Lab!)*
- **Trigger**: `lab_7_leaf_spine_evpn_vxlan.md` repeats `nv set vrf RED router bgp autonomous-system leaf` twice and omits `vrf BLUE` on `leaf01` and `leaf02`.
- **Symptom**: `vrf BLUE` fails to initialize its BGP EVPN instance properly on fresh builds, breaking `10.1.30.0/24` EVPN route advertisement/import.
- **Detection**: `nv show vrf BLUE router bgp` or `sudo vtysh -c "show ip route vrf BLUE"`.
- **Root Cause**: Copy-paste error in source lab guide.
- **Remediation**: Add `nv set vrf BLUE router bgp autonomous-system leaf` on `leaf01` and `leaf02`, then `nv config apply -y`.

### Scenario 2: Duplicate SVI IPs Across Pods (`10.1.10.2/24` on `leaf01` & `leaf03`) *(Observed in Source Lab!)*
- **Trigger**: `lab_3_leaf_vlan_and_vrr.md` assigns identical real SVI IPs (`.2` on `leaf01` & `leaf03`; `.3` on `leaf02` & `leaf04`) for VLANs `10/20/30` stretched by the same L2VNIs (`10/20/30`).
- **Symptom**: Potential ARP/IP conflict, unpredictable ping/control behavior, or intermittent `server01 ↔ server04` loss.
- **Detection**: Compare `nv show interface vlan10` across `leaf01`–`leaf04`.
- **Root Cause**: Non-unique SVI addressing inside a shared L2 domain.
- **Remediation**: Assign unique real SVI IPs per leaf (e.g., `.2`, `.3`, `.4`, `.5`) while keeping the VRR virtual IP (`.1`) identical.

### Scenario 3: `border01` Single Point of Failure (`border02` Unconfigured) *(Observed in Source Lab!)*
- **Trigger**: `border01` crashes or loses power.
- **Symptom**: **100% of inter-VRF (`RED ↔ BLUE`) traffic fails** even though all 4 spines and 4 leafs are healthy.
- **Detection**: `sudo vtysh -c "show ip route vrf RED"` loses `10.1.30.0/24 via 10.255.255.21`; NetQ shows only `border01`.
- **Root Cause**: `border02` is initialized in `ansible-hosts/hosts` (`10.1.1.241`) but never configured in Labs 8–9.
- **Remediation**: Configure `border02` symmetrically with HA firewall design (avoiding asymmetric stateful drops!).

### Scenario 4: ASA Missing `same-security-traffic permit inter-interface`
- **Trigger**: Both `RED` (`Gi0/0`) and `BLUE` (`Gi0/1`) are `security-level 100`, and `same-security-traffic permit inter-interface` is omitted.
- **Symptom**: Intra-VRF works, `RED` reaches `border01` and `10.1.101.254`, but `RED ↔ BLUE` drops silently at `FW1`.
- **Detection**: `FW1# show running-config same-security-traffic`; packet-tracer drop reason `same-security-traffic`.
- **Root Cause**: Cisco ASA blocks traffic between interfaces of equal security level by default.
- **Remediation**: Add `same-security-traffic permit inter-interface` (or adjust security levels + explicit ACLs).

### Scenario 5: Missing `redistribute static` on `border01`
- **Trigger**: Static routes exist on `border01` (`10.1.30.0/24 via 10.1.101.254`), but `redistribute static` is absent from `vrf RED/BLUE router bgp`.
- **Symptom**: `border01` can ping cross-VRF, but `leaf01–04` never learn `10.1.30.0/24` in `RED` or `10.1.10/20.0/24` in `BLUE`.
- **Detection**: `sudo vtysh -c "show bgp l2vpn evpn route type prefix"` lacks Type-5 entries from `10.255.255.21`.
- **Root Cause**: Static routes are not exported into EVPN Type-5 automatically.
- **Remediation**: Add `nv set vrf <VRF> router bgp address-family ipv4-unicast redistribute static`.

### Scenario 6: `active-backup` `primary_reselect always` Flapping → EVPN MAC Mobility Storm
- **Trigger**: `server01:eth1` flaps repeatedly between `leaf01` and `leaf02`.
- **Symptom**: Remote leafs oscillate next-hop between `10.255.255.1` and `.2`; FRR logs MAC mobility sequence increments and may temporarily freeze the MAC.
- **Detection**: `sudo vtysh -c "show evpn mac vni 10"` (high sequence / duplicate-detected flag); `cat /proc/net/bonding/uplink` (`Link Failure Count` climbing).
- **Root Cause**: Immediate preemptive failback (`primary_reselect always`) combined with a flapping physical link.
- **Remediation**: Fix the flapping link; consider `up-delay` or `primary_reselect better/failure` to dampen churn.

### Scenario 7: `border01` Missing `multipath aspath-ignore on`
- **Trigger**: Spines are migrated from shared Auto-ASN (`4200000000`) to distinct ASNs per spine.
- **Symptom**: `border01` collapses from 4-way ECMP down to a single spine path (or uneven load).
- **Detection**: `sudo vtysh -c "show ip route bgp"` on `border01` shows fewer than 4 nexthops.
- **Root Cause**: Unlike `leaf01–04`, `border01` omitted `path-selection multipath aspath-ignore on` in `lab_9`.
- **Remediation**: Add `nv set vrf default router bgp path-selection multipath aspath-ignore on` to `border01`.

### Scenario 8: Single Spine Failure (4-Way → 3-Way ECMP Degradation)
- **Trigger**: `spine02` reloads or loses power.
- **Symptom**: Fabric loses **25% bisection bandwidth**; all leaf-to-leaf connectivity survives.
- **Detection**: `sudo vtysh -c "show ip route bgp"` drops from 4 nexthops to 3; NetQ alerts BGP peer down.
- **Root Cause**: Hardware/link failure in Clos spine tier.
- **Remediation**: Restore `spine02` and verify all 4 ECMP paths re-install.

### Scenario 9: L3VNI Mismatch Between Leaf and Border
- **Trigger**: `border01` sets `vrf RED evpn vni 4010` instead of `4001`.
- **Symptom**: Underlay is healthy, `leaf01–04` route inside `RED`, but `border01` never imports/exports `RED` routes.
- **Detection**: `sudo vtysh -c "show evpn vni"` shows `4010` vs `4001`; Route Targets mismatch.
- **Root Cause**: Manual configuration drift (no Jinja2 templates in Lab 3).
- **Remediation**: Standardize L3VNI `4001` (`RED`) and `4002` (`BLUE`) via Ansible NVUE templates.

### Scenario 10: `arp-nd-suppress on` With Stale Neighbor Entry
- **Trigger**: Host IP moves or MAC changes silently while `arp-nd-suppress on` suppresses broadcast ARP requests.
- **Symptom**: Other hosts receive stale ARP replies from their local leaf until cache ages out.
- **Detection**: `nv show evpn arp-cache` shows old MAC; `ping` fails despite healthy underlay.
- **Root Cause**: Cached EVPN Type-2 MAC/IP entry not yet withdrawn or updated.
- **Remediation**: Flush host ARP (`ip -s -s neigh flush all`) and check `show evpn arp-cache vni <vni>` sequence number.

### Scenario 11: ASA Stateful Session Drop (`clear conn` / Asymmetric Return)
- **Trigger**: Stateful connection table entry cleared on `FW1` (demonstrated in `lab_10_asa.md`) or asymmetric routing bypasses `FW1`.
- **Symptom**: Existing SSH/TCP sessions immediately fail (`Broken pipe`).
- **Detection**: `FW1# show conn` missing flow; `show asp drop` shows invalid TCP state.
- **Root Cause**: Stateful firewall requires bidirectional visibility and valid session state.
- **Remediation**: Ensure symmetric paths through `FW1` (especially if adding `border02`).

### Scenario 12: NetQ Agent Disconnection / Version Mismatch
- **Trigger**: `netq-agent` fails, `mgmt` VRF blocks telemetry, or `netq-agent 4.15.0` vs `NetQ 5.3` server mismatch occurs.
- **Symptom**: Switch appears stale/disconnected in NetQ UI; Validations fail or miss events.
- **Detection**: NetQ Web UI `Agents` tab; `systemctl status netq-agent` on switch.
- **Root Cause**: Incompatible `.deb` package, wrong SSH Access Profile, or `mgmt` reachability loss.
- **Remediation**: Match `netq-agent` / `netq-apps` versions strictly to NetQ server version and verify `mgmt` reachability.
