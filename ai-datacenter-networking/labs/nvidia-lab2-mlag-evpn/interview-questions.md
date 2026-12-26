# Lab 2 Interview Questions & Answers (32 Progressive Q&As)

> Progressively ordered from **Foundational (Q01–Q10)** → **Operational & Protocol Depth (Q11–Q22)** → **Senior / Architect & Automation (Q23–Q32)**. Each question includes concise English answers and deeper follow-ups.

---

### Foundational (Q01–Q10)

**Q01. Summarize the architecture of NVIDIA Lab 2 in one minute.**  
It is a virtual Cumulus Linux 5.12.1 Leaf-Spine fabric with 1 spine, 3 leafs (`leaf01`/`02` in an MLAG pair, `leaf03` standalone), and 2 Ubuntu servers. It uses BGP Unnumbered with Auto-ASN as the underlay, EVPN-VXLAN L2VNI (VLAN `100` → VNI `1000100`) as the overlay, VRR for active-active first-hop routing, and Ansible modular NVUE Jinja2 templates for automation. It does not configure RoCEv2, PFC, or ECN.  
*Follow-ups*: Why is there no ECMP here? What is the single biggest point of failure in Lab 2?

**Q02. Why does Lab 2 assign `/32` loopback IPs to every switch?**  
Loopbacks stay up regardless of individual physical link failures, making them stable identifiers for BGP Router IDs and VXLAN Tunnel Endpoint (VTEP) source addresses.  
*Follow-ups*: What happens if a leaf's loopback `/32` isn't advertised into the underlay? Can `eth0` management IP be used as a VTEP?

**Q03. What is the difference between `br_default` (VLAN-aware bridge) and traditional Linux bridges?**  
A VLAN-aware bridge handles multiple 802.1Q VLANs inside a single bridge instance rather than requiring one Linux bridge per VLAN, simplifying large-scale switching and EVPN VLAN-to-VNI mapping.  
*Follow-ups*: Which VLAN is untagged by default on `br_default` in Lab 2? What STP mode is active?

**Q04. What is the role of the `mgmt` VRF on Cumulus Linux?**  
It isolates out-of-band management traffic (`eth0`, `10.1.1.0/24`, SSH, NVUE API, NTP, and MLAG backup heartbeat) in Linux routing table `1001`, preventing it from leaking into or being affected by data-plane routing in VRF `default`.  
*Follow-ups*: Why must you specify `vrf mgmt` when running `nv set mlag backup`? How do you check which routing table a VRF uses?

**Q05. What problem does MLAG solve for `server01`?**  
It allows `server01` to run a standard IEEE 802.3ad LACP bond across two separate physical switches (`leaf01` and `leaf02`) without needing STP to block one link, providing active-active redundancy and failover.  
*Follow-ups*: Why must `leaf01` and `leaf02` share the same MLAG system MAC (`44:38:39:BE:EF:BB`)? What happens if `server01` is single-homed instead?

**Q06. Why is `VRR` configured on `vlan100` in addition to unique SVI IPs (`.1` and `.2`)?**  
Unique SVI IPs identify each switch for management/control-plane functions, while VRR provides a shared active-active virtual gateway (`192.168.100.254/24`, vMAC `00:00:00:00:01:00`) so either leaf can route frames arriving from `server01`.  
*Follow-ups*: How does Cumulus VRR differ from standard VRRP? What breaks if one leaf has the wrong vMAC?

**Q07. What is BGP Unnumbered (RFC 5549), and why is it used in Lab 2?**  
It establishes eBGP peering over IPv6 link-local addresses discovered automatically via IPv6 Router Advertisements (RAs) on point-to-point links, advertising IPv4 unicast prefixes with IPv6 next-hops and eliminating `/30` or `/31` IPv4 subnet allocation.  
*Follow-ups*: What command enables BGP Unnumbered in NVUE? What happens if IPv6 RAs are disabled on `swp11`?

**Q08. What does `nv set router bgp autonomous-system leaf` do?**  
It uses Cumulus Auto-ASN to automatically derive a unique 4-byte private ASN for each leaf switch (e.g., `4259841657`) and `4200000000` for `spine` so eBGP peering works with zero manual ASN assignment.  
*Follow-ups*: What is the downside of Auto-ASN during troubleshooting? When would you assign explicit ASNs instead?

**Q09. What is the difference between an L2VNI and an L3VNI? Which one does Lab 2 use?**  
An L2VNI stretches a Layer-2 broadcast domain (VLAN ↔ VNI) across a routed underlay; an L3VNI routes Layer-3 traffic between subnets inside a tenant VRF (Symmetric IRB). Lab 2 uses **L2VNI only** (`1000100` for VLAN `100` in VRF `default`).  
*Follow-ups*: Why doesn't Lab 2 need an L3VNI? What extra BGP route type becomes essential when you add tenant VRFs?

**Q10. Does Lab 2 test RoCEv2, PFC, ECN, or DCQCN?**  
No. It is strictly a virtual Cumulus Linux EVPN-VXLAN fabric lab. None of those lossless Ethernet features are configured or validated in Lab 2.  
*Follow-ups*: Why can't virtual Cumulus switches validate hardware PFC/ECN behavior? What hardware would you need?

---

### Operational & Protocol Depth (Q11–Q22)

**Q11. Explain the purpose of `peerlink.4094`, `peer-ip linklocal`, and `backup` in Cumulus MLAG.**  
`peerlink.4094` carries `clagd` control-plane keepalives and state sync over the bonded `swp9-10` link; `peer-ip linklocal` removes the need for a dedicated IPv4 subnet; `backup` uses the out-of-band `mgmt` VRF to detect true peer failure vs. peerlink-only failure (split-brain protection).  
*Follow-ups*: What happens if `peerlink` drops while `backup` stays up? What if both drop?

**Q12. What is `mlag priority 1000` on `leaf01`, and what role does it control?**  
Lower priority wins the Primary role (`1000` vs default `32768` on `leaf02`). The Primary stays forwarding on MLAG dual-homed bonds during a peerlink outage while the Secondary brings down its MLAG bond ports.  
*Follow-ups*: Does Primary always forward all data traffic during normal operation? No — both forward active-active.

**Q13. Why is `mlag init-delay 10` configured?**  
It delays bringing up MLAG dual-homed bond ports after a switch reload or `clagd` restart so the switch has time to establish BGP/EVPN sessions and populate forwarding tables before attracting host traffic.  
*Follow-ups*: Is `10` seconds enough in a large production fabric? What symptom occurs if `init-delay` is `0`?

**Q14. What real anomaly was observed in Lab 2's `bond1` and `server01` bonding outputs?**  
`leaf01` showed `mlag.status: single` instead of `dual`, and `server01` showed `Number of ports: 1`, `Partner Mac Address: 00:00:00:00:00:00`, `eth1` in Aggregator 2 vs `eth2` in Aggregator 1, and `Partner Churn State: churned`. Connectivity still worked only because `lacp-bypass on` kept the port forwarding without LACP agreement.  
*Follow-ups*: When is `lacp-bypass` legitimately used? (PXE booting before OS loads.) How would you fix the root cause?

**Q15. Why do both `leaf01` and `leaf02` configure `nve vxlan mlag shared-address 10.10.10.12`?**  
It presents the MLAG pair as a single logical VTEP (`10.10.10.12`) to remote leafs like `leaf03`. Both advertise `10.10.10.12/32` into the underlay, allowing remote switches to send VXLAN traffic to either peer without unnecessary `peerlink` hairpins.  
*Follow-ups*: What happens if one peer fails? What if `leaf01` and `leaf02` advertise mismatched shared addresses?

**Q16. Trace the EVPN Type-2 route for `server01` as seen on `leaf01`.**  
RD is `10.10.10.1:2`, NLRI is `[2]:[0]:[48]:[2a:af:ad:b3:a9:db]:[32]:[192.168.100.11]`, Next-Hop is `10.10.10.12` (shared anycast VTEP), and extended communities are `ET:8` (VXLAN encap) and `RT:1657:1000100`.  
*Follow-ups*: Where does `1657` in `RT:1657:1000100` come from? (Last 16 bits / lower suffix of `leaf01` ASN `4259841657`.) What is `ET:8`?

**Q17. What happens at `spine01` when `server01` sends a packet to `server02`?**  
`spine01` performs a plain IPv4 underlay route lookup on the outer VXLAN destination IP (`10.10.10.3`) and forwards out `swp3`. It does not encapsulate or decapsulate VXLAN.  
*Follow-ups*: Why then is `nve vxlan enable on` in Lab 2's spine config a design quirk? Does it affect transit forwarding?

**Q18. How does VXLAN affect MTU requirements in Lab 2?**  
VXLAN adds 50 bytes of outer headers (14 Eth + 20 IPv4 + 8 UDP + 8 VXLAN, +4 with dot1q). Switch links use MTU `9216`, but source host Netplan configs default to `1500`; jumbo frames from hosts would be dropped unless host MTU is aligned.  
*Follow-ups*: How do you test end-to-end MTU across the tunnel? What UDP destination port does VXLAN use?

**Q19. What command checks MLAG parameter drift between `leaf01` and `leaf02`?**  
`nv show mlag consistency-checker`. It compares `anycast-ip`, `system-mac`, `bridge-stp-mode`, `peerlink-mtu`, `peerlink-vlans`, and `clag-protocol-version`, flagging any conflict.  
*Follow-ups*: Name three mismatches that break MLAG forwarding even if `peer-alive` is `True`.

**Q20. How do you verify that `leaf01` learned `server02`'s MAC dynamically over EVPN rather than via flooding?**  
Check `sudo vtysh -c "show bgp l2vpn evpn"` for `server02`'s Type-2 route (`[2]:[0]:[48]:[50:01:00:06:00:01]:[32]:[192.168.100.12]`) with Next-Hop `10.10.10.3` learned via `spine01`.  
*Follow-ups*: What is an EVPN Type-3 route used for? (IMET — BUM traffic replication.)

**Q21. What is the difference between `redistribute connected` on `leaf` vs. `spine` in Lab 2?**  
On leafs, `redistribute connected` advertises `/32` loopbacks (`10.10.10.1/32`, `.12/32`) and `192.168.100.0/24` into BGP. Notice `spine01` does not even configure `redistribute connected` in `lab_5_bgp.md`, though its auto-generated config/role template includes it in `modules/bgp.j2`.  
*Follow-ups*: Why could redistributing `192.168.100.0/24` into the underlay cause issues in larger EVPN fabrics? (Should use route-maps to advertise loopbacks only.)

**Q22. What does `nv show interface brief` show about Cumulus WJH in Lab 2?**  
WJH (`What Just Happened`) is enabled in bootstrap `config.yaml` for `l2`, `l3`, and `tunnel` triggers, but because this is a virtual image (`platform: N/A`) without a physical Spectrum ASIC, hardware packet-drop telemetry is unavailable.  
*Follow-ups*: What real-world drop reasons does WJH expose on Spectrum hardware?

---

### Senior / Architect & Automation (Q23–Q32)

**Q23. Why did Lab 2's Ansible playbook use `nvidia.nvue.command` instead of `nvidia.nvue.config`?**  
In `nvidia.nvue` collection v1.2.9, `nvidia.nvue.config` only supported `state: new/apply/gathered` (not `merged`), whereas `nvidia.nvue.command` accepts multi-line Jinja2-rendered `set ...` commands with `atomic: true`, `assume_yes: true`, and `save: true`.  
*Follow-ups*: What does `atomic: true` guarantee on the switch? How does it protect against partial failures?

**Q24. Explain the Jinja2 newline bug and the YAML boolean bug documented in Lab 2's automation notes.**  
First, `{% include %}` can trim trailing newlines, concatenating two `nv set` commands on one line; appending `{{ '\n' }}` after each include fixes it. Second, YAML 1.1 parses bare `on`/`off` as `True`/`False`, which NVUE rejects; normalizing `true/yes/1 → on` and `false/no/0 → off` inside Jinja2 prevents runtime failures.  
*Follow-ups*: How would you add automated CI linting to catch these before touching any switch?

**Q25. Why does `deploy.yml` load `host_vars/{{ inventory_hostname }}.yml` via `pre_tasks: include_vars` instead of `vars_files`?**  
To avoid warnings during `ansible-playbook --syntax-check`, when `inventory_hostname` is not yet evaluated for `vars_files`.  
*Follow-ups*: How does Ansible's variable precedence treat `include_vars` compared to `host_vars/` auto-loading?

**Q26. How would you detect and fix the `ansible_bcome_pass` typo and hardcoded credentials in a real CI/CD pipeline?**  
Run `ansible-lint` and secret scanners (e.g., `gitleaks`) in pre-commit/CI. Rename `ansible_bcome_pass` to `ansible_become_pass` and store all passwords/SSH keys in Ansible Vault or an external secrets manager.  
*Follow-ups*: Why should password hardening never remain disabled in production?

**Q27. Compare `modules/evpn.j2` vs. best-practice EVPN spine templates.**  
`spine_main.j2` includes `modules/evpn.j2`, which emits `nve vxlan source address` and `route-export to-evpn` on `spine01`. A pure L3 spine should only run `l2vpn-evpn` peering (to pass EVPN routes between leafs) and **not** configure NVE/VXLAN source interfaces or route exports.  
*Follow-ups*: How would you refactor `spine_main.j2` using a dedicated `spine_evpn.j2` or role flag?

**Q28. If you upgraded Lab 2 to support AI training with RoCEv2, what are the top 5 architectural changes required?**  
1) Physical NVIDIA Spectrum ASIC switches (not virtual); 2) Multi-spine non-blocking Clos fabric (eliminate single-spine SPOF); 3) Dedicated lossless QoS policy (DSCP→TC, PFC + watchdog, ECN/WRED below PFC thresholds, buffer headroom); 4) Separate RoCEv2 backend fabric from TCP/management/storage; 5) ConnectX NIC tuning (`roce_v2`, MTU `9000`, `mlnx_qos`, DCQCN) and `perftest`/NCCL acceptance testing.  
*Follow-ups*: Would you keep MLAG on an AI GPU backend fabric? (Usually no — rail-optimized L3/no-MLAG designs are preferred.)

**Q29. How does Cumulus `clagd` prevent loops when forwarding traffic over `peerlink`?**  
Traffic arriving on `peerlink` from the MLAG peer is prevented from being sent back out of a dual-homed MLAG bond (split-horizon rule), while single-homed (orphan) ports can still receive it.  
*Follow-ups*: What happens if an orphan server sends broadcast traffic while `peerlink` is down?

**Q30. What would happen if `server01`'s `bond1` was upgraded to 25G/100G while keeping `lacp-bypass on`?**  
If LACP silently failed on one link again, `server01` would either lose half its bandwidth or blackhole traffic asymmetrically depending on hash behavior — with zero immediate outage alert.  
*Follow-ups*: What monitoring metric would catch this immediately? (`mlag.status != dual` or LACP churn counters.)

**Q31. Why is `MLAG` being replaced by `EVPN Multihoming (ESI-LAG)` in many newer greenfield fabrics?**  
ESI-LAG removes the proprietary `peerlink` and 2-node pairing constraint, supports active-active multihoming across 2+ leafs using standard EVPN Type-1/Type-4 routes, and unifies redundancy inside BGP.  
*Follow-ups*: What happens to BUM traffic forwarding under ESI-LAG? (DF — Designated Forwarder — election.)

**Q32. How do you ensure idempotency and safe rollback when rolling out `deploy.yml` to a 50-leaf production fabric?**  
Use `--limit` canary rollout on 1 leaf, validate via `nv config diff` and automated post-checks (`nv show mlag`, BGP/EVPN counts, NetQ validations), deploy in small batches, retain NVUE revision history (`nv config history`), and stop on first failure (`serial: 1` / `max_fail_percentage: 0`).  
*Follow-ups*: How would you handle a rollback across a pair of MLAG leafs?
