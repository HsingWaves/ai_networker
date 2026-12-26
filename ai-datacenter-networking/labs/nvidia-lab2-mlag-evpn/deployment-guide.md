# Lab 2 Deployment Guide (Sanitized)

> **Read-Only Notice**: Deployment scripts and playbooks were **NOT** executed during this initial analysis. Replace all `<REDACTED>` / `<LAB_PASSWORD>` placeholders with secrets stored in Ansible Vault or environment variables before running in an isolated lab.

## 1. Prerequisites

- Virtual lab platform hosting 4 Cumulus Linux **5.12.1** switches (`spine01`, `leaf01`, `leaf02`, `leaf03`) and 2 Ubuntu hosts (`server01`, `server02`).
- Out-of-band management network `10.1.1.0/24` reachable from the Ansible control node.
- Ansible control node with `nvidia.nvue` collection (source lab tested on **v1.2.9**):
  ```bash
  ansible-galaxy collection install nvidia.nvue
  ansible-galaxy collection list nvidia.nvue
  ```

## 2. Pre-Deployment Fixes (Source Lab Bugs)

Before deploying Lab 2, fix these issues discovered in the source repository:
1. **Inventory typo**: In `ansible-hosts/hosts`, change `ansible_bcome_pass` to `ansible_become_pass`.
2. **Externalize credentials**: Remove plaintext passwords (`<LAB_PASSWORD>`, `<HOST_PASSWORD>`) and hashed passwords (`<REDACTED_SHA512_HASH>`) from Git; use `ansible-vault` or `--ask-pass --ask-become-pass`.
3. **Host MTU alignment**: Align `server01`/`server02` data interface MTU with switch MTU (`9216`) if jumbo frames are tested (source Netplan defaults to `1500`).
4. **Optional template cleanup**: Remove unnecessary `nve vxlan enable on` / `source address` / `route-export to-evpn` rendering from `spine_main.j2` (`modules/evpn.j2`).

## 3. Phased Deployment Workflow

### Phase 0 — Day-0 Bootstrap Reset (`start_lab.yml`)
1. Test SSH/Ansible reachability:
   ```bash
   ansible all -m ping -i ansible-hosts/hosts
   ```
2. Reset switch NVUE configs (`nv config replace` + `nv config apply -y`) and host Netplan configs:
   ```bash
   ansible-playbook playbook/start_lab.yml -i ansible-hosts/hosts
   ```
   *(Optionally target one host during bring-up: `--limit server01`.)*

### Phase 1 — Syntax Check & Single-Switch Canary (Automated Path)
```bash
ansible-playbook playbook/nvue_templates/deploy.yml -i ansible-hosts/hosts --syntax-check
ansible-playbook playbook/nvue_templates/deploy.yml -i ansible-hosts/hosts --limit leaf01
```
Review `nvue_result` output before rolling out to the full fabric:
```bash
ansible-playbook playbook/nvue_templates/deploy.yml -i ansible-hosts/hosts
```

### Phase 2 — Manual Staged Bring-Up Order (Alternative Learning Path)
1. **Basic Leaf & Spine** (`lab_1_leaf_basic.md`, `lab_2_spine_basic.md`): Hostnames, `swp` link-up, `lo`, `br_default`, VLAN `100`, SVI `vlan100`.
2. **MLAG & VRR** (`lab_3_mlag.md`): `peerlink`, MLAG backup/MAC/priority, `bond1`, VRR on `leaf01`/`leaf02`. Verify `consistency-checker` before moving on.
3. **Host Bonding** (`lab_4_server_if_config.md`): Apply Netplan via `start_lab.yml --limit server01` and `--limit server02`. Verify LACP reaches **2 aggregated ports** (do not rely on `lacp-bypass`).
4. **BGP Unnumbered** (`lab_5_bgp.md`): Configure Auto-ASN `leaf`/`spine`, `remote-as external`, `redistribute connected`. Verify 3 Established peers on `spine01`.
5. **EVPN-VXLAN** (`lab_6_evpn.md`): Map VLAN `100` → VNI `1000100`, configure VTEP `source address` and `mlag shared-address 10.10.10.12`, enable `l2vpn-evpn` AF.

## 4. Rollback & Safe Recovery

- **Per-switch NVUE rollback**: Inspect revisions with `nv config history`, revert using `nv config apply <revision_id>`.
- **Full lab reset**: Re-run `ansible-playbook playbook/start_lab.yml -i ansible-hosts/hosts`.
