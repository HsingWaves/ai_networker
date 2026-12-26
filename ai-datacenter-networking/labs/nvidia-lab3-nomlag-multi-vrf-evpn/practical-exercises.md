# Lab 3 Practical Exercises Checklist

Complete personally before claiming hands-on mastery in interviews.

- [ ] **Exercise 1 — Reset & Fix Inventory**: Fix `ansible_bcome_pass` typo and externalize secrets; run `start_lab.yml`.
- [ ] **Exercise 2 — Build Underlay & Verify 4-Way ECMP**: Configure Labs 1–5; confirm 4 nexthops for `10.255.255.2–4/32` on `leaf01`.
- [ ] **Exercise 3 — Fix `vrf BLUE` Bug & Duplicate SVIs**: Add `vrf BLUE` ASN on `leaf01`/`02` and assign unique SVI IPs (`.2/.3/.4/.5`).
- [ ] **Exercise 4 — Diagnose `server01 → server04` Reachability**: Run live ping and confirm 0% loss (unlike the unreplied capture in the source lab).
- [ ] **Exercise 5 — Host Failover & MAC Mobility**: Shut down `server01:eth1`, confirm failover to `eth2`/`leaf02`, and watch `show evpn mac` next-hop update from `.1` to `.2`.
- [ ] **Exercise 6 — Spine Failure Test**: Shut down `spine02`, verify 4→3 ECMP convergence and continued reachability.
- [ ] **Exercise 7 — Inter-VRF Firewall & `clear conn`**: Verify `RED ↔ BLUE` via `FW1`, inspect `show conn`, run `clear conn` to confirm stateful drop.
- [ ] **Exercise 8 — `border01` Outage Proof**: Shut `border01:swp1`, confirm total inter-VRF outage (SPOF), restore, and draft `border02` HA config.
- [ ] **Exercise 9 — NetQ Validations**: Check `netq-agent` version match, inspect topology/BGP/EVPN views, run Validation suite before and after injecting a BGP failure.
- [ ] **Exercise 10 — Modular NVUE Automation**: Create Ansible Jinja2 templates for Lab 3 (`spine`, `leaf`, `border`) with `atomic: true`, avoiding every manual bug found above.
