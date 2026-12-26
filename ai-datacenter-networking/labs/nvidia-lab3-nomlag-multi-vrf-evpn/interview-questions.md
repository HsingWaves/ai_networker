# Lab 3 Interview Questions & Answers (32 Progressive Q&As)

> Ordered from **Foundational (Q01–Q10)** → **Operational & Protocol Depth (Q11–Q22)** → **Senior / Architect & Troubleshooting (Q23–Q32)**.

---

### Foundational (Q01–Q10)

**Q01. Summarize NVIDIA Lab 3 in one minute.**  
It is a virtual Cumulus Linux 5.12.1 4-Spine × 4-Leaf + Border Leaf EVPN-VXLAN fabric built **without MLAG**. Servers use `active-backup` bonds across leaf pairs with VRR anycast gateways, the underlay runs BGP Unnumbered with 4-way ECMP, the overlay implements multi-tenant Symmetric IRB (`RED` L3VNI `4001`, `BLUE` L3VNI `4002`), `border01` hairpins inter-VRF traffic through a Cisco ASA firewall, and NVIDIA NetQ v4.15.0 provides monitoring and validations.  
*Follow-ups*: What is missing from the inventory (`border02`)? Does this lab configure RoCEv2?

**Q02. Why does Lab 3 eliminate MLAG?**  
To remove `peerlink` hardware/software coupling, split-brain failure modes, and strict cross-switch consistency requirements, shifting redundancy to independent leafs plus host-side `active-backup` bonding and anycast gateways.  
*Follow-ups*: What bandwidth trade-off does `active-backup` introduce? What alternative gives active-active without MLAG?

**Q03. How many equal-cost paths exist between `leaf01` and `leaf03` in Lab 3?**  
Four equal-cost paths via `spine01–04` (`swp11–14`).  
*Follow-ups*: What happens to bisection bandwidth if `spine02` fails? (Drops 25%, 4→3.)

**Q04. What is the difference between `RED` and `BLUE` in Lab 3?**  
They are isolated Layer-3 tenant VRFs: `RED` (Linux table `1002`, L3VNI `4001`) contains VLAN `10` (`10.1.10.0/24`) and VLAN `20` (`10.1.20.0/24`); `BLUE` (table `1003`, L3VNI `4002`) contains VLAN `30` (`10.1.30.0/24`).  
*Follow-ups*: Why could `server01` not ping `server03` before `border01` and ASA were configured?

**Q05. What role does `border01` play?**  
It bridges the EVPN-VXLAN fabric to external/inter-VRF services — here, a Cisco ASA firewall (`FW1`) via VLAN `101` (`RED`) and VLAN `102` (`BLUE`) — redistributing static cross-VRF routes into EVPN Type-5.  
*Follow-ups*: Why is `border01` a single point of failure?

**Q06. What is `arp-nd-suppress on`?**  
It allows VTEPs to answer ARP/ND requests locally from control-plane EVPN Type-2 MAC/IP entries instead of flooding broadcast ARP across the entire VXLAN fabric.  
*Follow-ups*: What risk arises if a host moves and the cache is stale?

**Q07. What is the difference between EVPN Type-2 and Type-5 routes in Lab 3?**  
Type-2 advertises host MAC/IP bindings (`/32` host routes learned dynamically from attached servers), while Type-5 advertises IP prefixes (`/24` subnets redistributed from `border01` static routes for inter-VRF reachability).  
*Follow-ups*: Which route type carries `server04` (`10.1.10.14/32`)? Which carries `10.1.30.0/24` into `RED`?

**Q08. What is `NVIDIA NetQ` doing in Lab 3?**  
NetQ v4.15.0 collects telemetry via `netq-agent`/`netq-apps` across 9 imported switches, rendering topology diagrams, BGP/EVPN states, and automated fabric Validations.  
*Follow-ups*: How many devices/links appeared in NetQ? (4 spines, 5 leaf/border, 20 vertical + 2 leaf-leaf links.)

**Q09. Why are `leaf01:swp9-10` connected to `leaf02:swp9-10` if there is no MLAG?**  
They are leftover physical links from the shared virtual topology (visible in LLDP and NetQ), but no `peerlink` bond or `mlag` configuration is applied.  
*Follow-ups*: Could you repurpose those links for leaf-to-leaf traffic? (Not recommended in a pure Clos design.)

**Q10. Are RoCEv2, PFC, or ECN configured in Lab 3?**  
No. Lab 3 is a virtual EVPN-VXLAN multi-tenant data center fabric lab with zero lossless Ethernet or QoS configuration.  
*Follow-ups*: What changes would be required to turn it into an AI training backend fabric?

---

### Operational & Protocol Depth (Q11–Q22)

**Q11. Why does `leaf01` route `10.1.10.14`, `10.1.20.15`, and `10.1.30.16` all via `10.255.255.3` (`leaf03`)?**  
Because `server04`, `server05`, and `server06` all use `active-backup` bonding with `eth1` (connected to `leaf03`) set as the primary active interface.  
*Follow-ups*: What happens to those next-hops if `server04:eth1` fails? (Changes to `10.255.255.4`, `leaf04`.)

**Q12. What does `primary_reselect always` do in Ubuntu Netplan bonding?**  
When the primary interface (`eth1`) recovers after a failure, the bond immediately fails back from `eth2` to `eth1`.  
*Follow-ups*: Why can that cause EVPN MAC mobility churn if `eth1` is flapping?

**Q13. Explain Symmetric IRB routing when `server01` (`VLAN 10`) pings `server05` (`VLAN 20`) inside VRF `RED`.**  
`leaf01` routes in VRF `RED`, rewrites the inner destination MAC to `leaf03`'s Router MAC (`Rmac`), encapsulates using **L3VNI `4001`** (not L2VNI `20`), and forwards via 1 of 4 spines. `leaf03` decapsulates L3VNI `4001` into VRF `RED` and routes to `vlan20`/`swp2`.  
*Follow-ups*: What internal interface name did Cumulus create for L3VNI `4001`? (`vlan3159_l3`.)

**Q14. What does `path-selection multipath aspath-ignore on` accomplish?**  
It instructs FRR BGP to install equal-cost multipath routes across neighbors even if their AS-Paths differ (as long as AS-Path **length** matches).  
*Follow-ups*: Why didn't `border01` break without it in Lab 3? (All 4 spines share Auto-ASN `4200000000`.)

**Q15. Explain the purpose of `same-security-traffic permit inter-interface` on the Cisco ASA (`FW1`).**  
Both `RED` (`Gi0/0`) and `BLUE` (`Gi0/1`) are configured with `security-level 100`. Without that command, the ASA drops all traffic between interfaces of the same security level.  
*Follow-ups*: What happened in `lab_10_asa.md` when `clear conn address 10.1.10.11` ran? (`Broken pipe` on SSH.)

**Q16. Why did `server01 → server03` ping show `ttl=60` instead of `ttl=63`?**  
Because the packet crossed 4 Layer-3 hops: `leaf01` (`RED`) → `border01` (`RED`) → `FW1` → `border01` (`BLUE`) → `leaf01` (`BLUE`) → `server03`.  
*Follow-ups*: Why was VM RTT `~22.9 ms` compared to `~5.7 ms` intra-VRF? (Extra virtualization/ASA processing hops.)

**Q17. What copy-paste bug did you find in `lab_7_leaf_spine_evpn_vxlan.md`?**  
`leaf01` and `leaf02` repeat `nv set vrf RED router bgp autonomous-system leaf` twice and completely omit `nv set vrf BLUE router bgp autonomous-system leaf`.  
*Follow-ups*: How would modular Ansible templates (like Lab 2) have prevented that bug?

**Q18. What addressing flaw exists in `lab_3_leaf_vlan_and_vrr.md`?**  
Duplicate real SVI IPs across pods: `leaf01` & `leaf03` share `.2/24`, and `leaf02` & `leaf04` share `.3/24` on VLANs `10/20/30` within the same L2VNIs. Real SVI IPs should be unique per leaf (`.2/.3/.4/.5`).  
*Follow-ups*: Should the VRR virtual IP (`.1/24`) stay identical across all 4 leafs? (Yes.)

**Q19. What anomaly appeared in `lab_7` and `lab_10` when testing `server01 → server04`?**  
`ping 10.1.10.14` showed zero ICMP replies in both captures despite `10.1.10.14/32` existing in `leaf01`'s `RED` routing table. Never assume a test passed without reply lines!  
*Follow-ups*: How would you systematically troubleshoot `10.1.10.11 → 10.1.10.14` live?

**Q20. What NetQ version mismatch exists inside the source course materials?**  
Lab 3 screenshots and `.deb` packages use **NetQ v4.15.0**, whereas the companion PDF in `NCP-AIN2027` documents **NetQ 5.3**.  
*Follow-ups*: Why do agent/server versions matter when onboarding Cumulus switches?

**Q21. What does `start_lab.yml` do with uplink MAC addresses on `server01–06`?**  
It dynamically extracts the host number (`01–06`) and assigns deterministic MAC addresses `00:0X:00:0X:00:0X` to `uplink`, making EVPN Type-2 table inspection far easier.  
*Follow-ups*: Why did `start_lab.yml` call `meta: flush_handlers` before setting the MAC? (So `netplan apply` creates `uplink` first.)

**Q22. What is the purpose of `Rmac` (`50:00:00:09:00:19`) in the EVPN Type-2 output?**  
It is `leaf03`'s Router MAC used in Symmetric IRB encapsulation so `leaf03` knows the inner frame must be L3-routed inside the VRF mapped to L3VNI `4001` upon decapsulation.  
*Follow-ups*: Does L2VNI-only bridging (Lab 2) need an `Rmac`? (No.)

---

### Senior / Architect & Troubleshooting (Q23–Q32)

**Q23. How would you eliminate the `border01` SPOF safely when adding `border02`?**  
Configure `border02` (`10.255.255.22/32`) with identical VRFs, L3VNIs, and BGP policies, **AND** pair the stateful ASA firewall in Active/Standby or Active/Active HA (or use stateless/ECMP-aware next-gen designs) so return traffic does not cause asymmetric state drops.  
*Follow-ups*: What happens if `border01` forwards forward-flow traffic to `FW1-A` and `border02` forwards return-flow traffic to an independent `FW1-B`?

**Q24. Why does `spine01–04` configure a BGP `peer-group` instead of repeating neighbor settings?**  
Peer-groups reduce config repetition, ensure consistent address-family settings across all leaf/border neighbors, and optimize FRR BGP update packing at scale.  
*Follow-ups*: Why should that peer-group be renamed in production? (Remove personal/training label.)

**Q25. Compare Lab 3's host `active-backup` vs. `EVPN Multihoming (ESI-LAG)` for a 1,000-server data center.**  
`active-backup` is simpler but wastes 50% uplink capacity and lacks per-flow load balancing. ESI-LAG delivers active-active dual-homing without MLAG `peerlink` constraints, though it adds Type-1/Type-4 route complexity.  
*Follow-ups*: For an AI GPU training node with 8 NICs, would you bond them or use independent rail-aligned L3 links? (Independent rail-aligned links!)

**Q26. How would you automate Lab 3 using Lab 2's NVUE Jinja2 template approach?**  
Create `host_vars` schemas defining `role` (`spine`/`leaf`/`border`), `vrfs` (`name`, `l3vni`, `static_routes`), `vlans` (`id`, `l2vni`, `svi_ip`, `vrr_ip`), and `neighbors`. Use role-specific templates (`leaf_main.j2`, `spine_main.j2`, `border_main.j2`) and CI linting to block duplicate SVIs or missing VRF ASNs.  
*Follow-ups*: How would you validate deployed state automatically after Ansible finishes? (NetQ checks / Batfish / `pytest` over NVUE API.)

**Q27. Walk through diagnosing "VRF `BLUE` works locally on `leaf01`, fails to reach `server06` on `leaf03`."**  
Check `nv show vrf BLUE router bgp` on `leaf01` (verify ASN present — source bug!), verify `show ip route vrf BLUE` on `leaf01` for `10.1.30.16/32`, inspect `show bgp l2vpn evpn` for `RT:...:4002`, verify L3VNI `4002` matches on both ends, and verify underlay `10.255.255.3/32` ECMP routes.  
*Follow-ups*: What if `10.1.30.16/32` is in the RIB but ping still fails? (Check MTU, host route, return path, `arp-nd-suppress`.)

**Q28. If Lab 3 were upgraded to carry RoCEv2 GPU traffic, why is Symmetric IRB + firewall hairpinning unsuitable for the backend training network?**  
GPU AllReduce demands ultra-low deterministic latency and zero-loss forwarding. Adding VXLAN encapsulation overhead and stateful firewall hairpinning introduces latency, jitter, packet drops, and massive bottlenecks. Keep backend AI training traffic on a dedicated, flat/routed lossless Clos fabric.  
*Follow-ups*: Where *is* EVPN-VXLAN + firewalling useful in an AI data center? (Frontend / tenant management / multi-tenant API access.)

**Q29. How do you explain the difference between BGP Unnumbered ECMP and RoCEv2 ECMP hash polarization?**  
Lab 3's 4-way ECMP balances outer VXLAN/IP flows well for diverse traffic. In RoCEv2, UDP destination port is fixed at `4791`, so fewer header fields vary across elephant flows, causing hash collisions unless NIC entropy (UDP source port per QP) or switch Adaptive Routing (packet spraying) is used.  
*Follow-ups*: How can you verify ECMP link utilization imbalance?

**Q30. Why is `redistribute connected` acceptable in a small lab but risky in large multi-tenant fabrics?**  
Without route-maps, it advertises non-loopback subnets (e.g., SVI or point-to-point prefixes) into the underlay `default` VRF, bloating routing tables and risking unintended reachability. Production designs filter underlay advertisements strictly to `/32` VTEP loopbacks.  
*Follow-ups*: How would you write a prefix-list + route-map for loopbacks only?

**Q31. What security issues did you notice in Lab 3's source files?**  
Plaintext credentials in `ansible-hosts/hosts`, `lab_10_asa.md`, and `lab_11_netq.md`; password-hardening disabled; shared SHA-512 hash in all init YAMLs; `permit ip any any` on ASA; and a personal desktop path in the NetQ doc. All must be redacted and hardened outside isolated labs.  
*Follow-ups*: What least-privilege AAA roles exist in Cumulus NVUE? (`nvue-monitor`, `nvue-admin`, `system-admin`.)

**Q32. How do you use NetQ Validations in an ongoing CI/CD or pre-change workflow?**  
Run baseline Validations (BGP, EVPN, interfaces, MTU, VXLAN) before a change window, apply the Ansible change to a canary node, and re-run Validations to verify zero regressions before rolling out to the rest of the fabric.  
*Follow-ups*: What is one limitation of NetQ in this virtual lab? (No physical optical/DOM/Spectrum ASIC drop counters.)
