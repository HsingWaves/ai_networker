# Lab 3 Lessons Learned & Source Audit Findings

## 1. Key Engineering Lessons

1. **Manual CLI Configs Breed Drift**: Every major defect in Lab 3 (`vrf BLUE` ASN omission, duplicate `.2`/`.3` SVIs, `border01` missing `aspath-ignore`) happened because Lab 3 lacked Lab 2's modular NVUE Jinja2 templates.
2. **Inventory ≠ Deployed Topology**: `border02` existed in `ansible-hosts/hosts` and init configs, and spines enabled `swp6`, yet `border02` was never actually configured or imported into NetQ. Always verify live operational state.
3. **Never Trust Incomplete Test Captures**: `ping 10.1.10.14` in both `lab_7` and `lab_10` showed zero replies — always inspect exact output before claiming a test passed.
4. **Version Hygiene Matters**: NetQ v4.15.0 (Lab 3) vs NetQ 5.3 (`NCP-AIN2027` PDF) underscores checking exact software versions before citing commands or UI workflows.

## 2. Summary of Source-Lab Defects Found

| Location | Issue Found | Impact | Fix |
| :--- | :--- | :--- | :--- |
| `lab_7_leaf_spine_evpn_vxlan.md` | `leaf01`/`02` omit `vrf BLUE` BGP ASN | Breaks `BLUE` EVPN/BGP on fresh build | Add `nv set vrf BLUE router bgp autonomous-system leaf` |
| `lab_3_leaf_vlan_and_vrr.md` | Duplicate SVI IPs `.2`/`.3` across pods | Potential ARP/IP conflict | Assign unique `.2/.3/.4/.5` per leaf |
| `lab_8` / `lab_9` / `lab_11` | `border02` unconfigured & omitted from NetQ | `border01` is inter-VRF SPOF | Add `border02` + HA firewall design |
| `lab_7`, `lab_10` | `ping 10.1.10.14` shows 0 replies | Unverified same-VLAN L2VNI path | Re-test live |
| `lab_9` | `border01` omits `aspath-ignore on` | ECMP risk if spine ASNs diverge | Add `multipath aspath-ignore on` |
| `ansible-hosts/hosts` | Typo `ansible_bcome_pass` | Broken Ansible `become` on hosts | Fix to `ansible_become_pass` |
| Multiple files | Hardcoded passwords, hashes, desktop path | Secret/privacy leak | Redact and use Ansible Vault |
