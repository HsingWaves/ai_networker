# Lab 2 Practical Exercises Checklist

Complete every exercise **personally** before claiming hands-on mastery of Lab 2 in an interview.

- [ ] **Exercise 1 — Day-0 Reset & Baseline**: Run `start_lab.yml` (after fixing `ansible_bcome_pass` and moving secrets to Ansible Vault). Verify `nv show system` (`5.12.1`) and `nv show interface brief` on all 4 switches.
- [ ] **Exercise 2 — Manual Build (Staged)**: Configure `lab_1` through `lab_6` manually step by step, checking `nv config diff` before every `nv config apply -y`.
- [ ] **Exercise 3 — Fix LACP (`single` → `dual`)**: Diagnose why `server01` shows `Partner Mac Address: 00:00:00:00:00:00`. Temporarily turn off `lacp-bypass`, fix the root cause, and confirm `nv show interface bond1` shows `mlag.status: dual` and `cat /proc/net/bonding/uplink` shows `Number of ports: 2`.
- [ ] **Exercise 4 — MLAG Peerlink Failover**: Shut down `swp9` and `swp10` on `leaf02` while running continuous ping from `server01` to `server02`. Record exact failover time and `nv show mlag` state.
- [ ] **Exercise 5 — Split-Brain Test**: Verify `backup-active: True` via `mgmt` VRF during peerlink failure; note which switch keeps `bond1` up.
- [ ] **Exercise 6 — Underlay Break/Fix**: Shut down `spine01:swp3`, observe BGP state transition and EVPN route withdrawal on `leaf01`, then restore.
- [ ] **Exercise 7 — VNI Mismatch Break/Fix**: Change VLAN `100` VNI on `leaf03` to `1000200`, inspect rejected Route Target in `show bgp l2vpn evpn`, then restore.
- [ ] **Exercise 8 — MTU Alignment**: Raise `server01`/`server02` MTU to `9000` and verify `ping -M do -s 8972 192.168.100.12`.
- [ ] **Exercise 9 — Modular Ansible Deployment**: Run `deploy.yml --syntax-check`, canary `--limit leaf01`, full fabric run, and confirm zero changes on second run (idempotency).
- [ ] **Exercise 10 — Template Cleanup**: Refactor `spine_main.j2` so `spine01` does not configure `nve vxlan source address` or `route-export to-evpn`. Re-verify `server01 ↔ server02`.
