# Lab 3 Deployment Guide (Sanitized)

> **Read-Only Notice**: Deployment scripts were **NOT** executed during this analysis. Replace all `<LAB_PASSWORD>`, `<HOST_PASSWORD>`, `<ASA_ENABLE_PASSWORD>`, and `<NETQ_ADMIN_PASSWORD>` placeholders via Ansible Vault or interactive prompts before running.

## 1. Prerequisites

- Virtual environment hosting 4 spines, 4 leafs, 2 border leafs (`border01` required; `border02` optional HA extension), 6 Ubuntu servers, 1 Cisco ASA (`FW1`), and 1 NVIDIA NetQ v4.15.0 appliance.
- Out-of-band management subnet `10.1.1.0/24`.
- NetQ Debian packages (`netq-agent_4.15.0-...deb`, `netq-apps_4.15.0-...deb`) staged locally without committing binaries to Git.

## 2. Mandatory Pre-Deployment Bug Fixes (From Source Lab Audit)

1. **Fix `ansible_bcome_pass` typo** in `ansible-hosts/hosts` → `ansible_become_pass`.
2. **Fix `leaf01` and `leaf02` missing `vrf BLUE` BGP ASN** in `lab_7_leaf_spine_evpn_vxlan.md`:
   ```shell
   nv set vrf BLUE router bgp autonomous-system leaf
   ```
3. **Deduplicate SVI IPs across pods** (recommended): assign `.2`/`.3`/`.4`/`.5` on `leaf01–04` instead of repeating `.2`/`.3` on `leaf03`/`04`.
4. **Add `aspath-ignore on` to `border01`** (consistency with leafs/spines).
5. **Externalize all hardcoded passwords** and remove the instructor's local desktop path (`<NETQ_PKG_DIR>`) from docs.
6. **Optional HA**: Configure `border02` (`10.255.255.22/32`) and rename the spine peer-group to a clean identifier like `evpn-leaves`.

## 3. Staged Deployment Order

1. **Reset / Day-0**: Run `ansible-playbook playbook/start_lab.yml -i ansible-hosts/hosts` (initializes NVUE configs, Netplan `active-backup` bonds, and dynamic static MACs `00:0X:00:0X:00:0X`).
2. **Basic Leaf & Spine** (`lab_1`, `lab_2`): Hostnames, `lo` (`10.255.255.x/32`), `swp` link-up.
3. **VLANs & VRR** (`lab_3`): VLANs `10,20,30`, access ports `swp1–3`, VRR gateways `10.1.10/20/30.1/24`.
4. **Host Validation** (`lab_4`): Verify each server pings its local VRR gateway (`10.1.10/20/30.1`).
5. **BGP Unnumbered + 4-Way ECMP** (`lab_5`): Configure `leaf01–04` and `spine01–04`; confirm 4 Established peers per leaf.
6. **VRFs & EVPN Symmetric IRB** (`lab_6`, `lab_7`): Create `RED` (`4001`) and `BLUE` (`4002`), enable `l2vpn-evpn` and `arp-nd-suppress on`, apply the `leaf01/02` `vrf BLUE` ASN fix.
7. **Border Leaf & ASA** (`lab_8`, `lab_9`, `lab_10`): Connect spines `swp5` to `border01`, configure VLAN `101/102`, static routes + `redistribute static`, configure Cisco ASA `FW1` (`same-security-traffic permit inter-interface`).
8. **NetQ v4.15.0 Onboarding** (`lab_11`): Configure SSH Access Profile, upload `netq-agent`/`netq-apps 4.15.0`, discover/import switches, assign roles, create Validations.
