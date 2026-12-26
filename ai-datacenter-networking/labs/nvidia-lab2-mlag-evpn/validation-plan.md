# Lab 2 Validation Plan

Every verification check below is tagged honestly based on the source lab outputs.

| # | Layer | Device | Command | Key Pass Criterion | Source Status |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | System | `leaf01`, `spine01` | `nv show system` | `product-release: 5.12.1`, `health-status: OK` | **[Verified in Source Lab Output]** |
| 2 | L1/L2 | `leaf01`, `spine01` | `nv show interface brief` | `swp1,9-11` (leaf) and `swp1-3` (spine) `up/up`, MTU `9216` | **[Verified in Source Lab Output]** |
| 3 | Bridge | `leaf01` | `nv show bridge domain br_default` | `type: vlan-aware`, tagged VLAN `100` | **[Verified in Source Lab Output]** |
| 4 | MLAG | `leaf01` | `nv show mlag` | `local-role: primary`, `peer-alive: True`, `backup-active: True`, `anycast-ip: 10.10.10.12` | **[Verified in Source Lab Output]** |
| 5 | MLAG Consistency | `leaf01` | `nv show mlag consistency-checker` | Zero conflicts (`-`) across all global parameters | **[Verified in Source Lab Output]** |
| 6 | MLAG Bond | `leaf01` | `nv show interface bond1` | `mlag.status: dual` | **[Anomaly Observed in Source Output: `single`]** |
| 7 | Server Bond | `server01` | `cat /proc/net/bonding/uplink` | `Number of ports: 2`, valid Partner MAC, `none` churn | **[Anomaly Observed in Source Output: `1 port`, Partner MAC `00:00:00:00:00:00`, `churned`]** |
| 8 | Host GW Ping | `server01` | `ping 192.168.100.254` | 0% loss ICMP replies | **[Verified in Source Lab Output: `time=4.85 ms`]** |
| 9 | Underlay BGP | `spine01` | `sudo vtysh -c "show ip bgp summary"` | 3 peers (`swp1-3`), state numeric (Established), prefixes received | **[Verified in Source Lab Output: 3/3/2 pfx rcvd]** |
| 10 | Underlay RIB | `spine01`, `leaf01` | `sudo vtysh -c "show ip bgp"` | `10.10.10.1-3/32` and `10.10.10.12/32` present | **[Verified in Source Lab Output]** |
| 11 | EVPN Control | `leaf01` | `sudo vtysh -c "show bgp l2vpn evpn"` | Type-2 for `.11` NH `10.10.10.12` and `.12` NH `10.10.10.3` | **[Verified in Source Lab Output]** |
| 12 | Data Plane E2E | `server01` | `ping 192.168.100.12` | 0% loss ICMP replies across VXLAN | **[Verified in Source Lab Output: `6.56–6.89 ms`]** |
| 13 | Jumbo MTU | `server01` | `ping -M do -s 8972 192.168.100.12` | Pass after host MTU raised to `9000`/`9216` | **[Expected Result — Pending Live Lab Execution]** |
| 14 | Ansible Syntax | Controller | `ansible-playbook playbook/nvue_templates/deploy.yml -i ansible-hosts/hosts --syntax-check` | Exit code `0`, no errors | **[Expected Result — Pending Live Lab Execution]** |
| 15 | MLAG Failover | `server01` | Shut `leaf01:swp1`, ping `192.168.100.12` | Continuous reachability via `leaf02` after LACP fix | **[Expected Result — Pending Live Lab Execution]** |
