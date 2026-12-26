# Lab 2 Lessons Learned & Source Audit Findings

## 1. Key Engineering Lessons

1. **Connectivity ≠ Healthy Redundancy**: `server01` successfully pinged `192.168.100.254` and `192.168.100.12` even though LACP had completely failed (`Partner Mac Address: 00:00:00:00:00:00`, `mlag.status: single`). `lacp-bypass` masked the problem — always inspect control-plane state, not just ping.
2. **YAML 1.1 Traps Break Network Automation**: Bare `on`/`off` values parse as booleans `True`/`False`. Defensive normalization inside Jinja2 templates (`mlag.j2`, `evpn.j2`) and strict schema validation prevent runtime outages.
3. **Collection Version Semantics Matter**: In `nvidia.nvue` v1.2.9, `nvidia.nvue.command` with `atomic: true` is required for multi-line `set` templates (`nvidia.nvue.config` lacks `state: merged`).
4. **Never Trust Titles Over Configs**: Lab 2 is a solid Cumulus EVPN-VXLAN + MLAG + Ansible lab, **not** a RoCEv2/lossless AI networking lab. Accurate scoping builds credibility in senior interviews.

## 2. Summary of Source-Lab Defects Found

| Location | Issue Found | Impact | Recommended Fix |
| :--- | :--- | :--- | :--- |
| `ansible-hosts/hosts` | Typo `ansible_bcome_pass` | Broken privilege escalation on `[host]` | Fix to `ansible_become_pass` |
| `ansible-hosts/hosts`, `lab_init_config/*/config.yaml` | Plaintext passwords & SHA-512 hash committed | Security leak if pushed to public Git | Move to Ansible Vault; redact in docs |
| `lab_3_mlag.md`, `lab_4_server_if_config.md` | `bond1` `single`, `server01` LACP `churned` | Single-active / masked failure | Fix LACP; verify `dual` without relying on `lacp-bypass` |
| `lab_6_evpn.md`, `spine_main.j2` | Spine enables `nve vxlan` & `route-export to-evpn` | Unnecessary overlay config on pure spine | Remove NVE config from spine template |
| `lab_init_config/server*/config.yaml` | Host MTU `1500` vs switch MTU `9216` | Jumbo frame drops | Align host MTU to `9000`/`9216` |
