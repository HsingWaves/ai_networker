# Lab 2 Troubleshooting Guide

## 1. Layered Triage Methodology

Always isolate failures **bottom-up** (L1 → L2/MLAG/Bond → L3/Underlay → EVPN/VXLAN Overlay → Host/Automation):

```mermaid
flowchart LR
    L1["1. Physical / Link<br/>nv show interface brief"] --> L2["2. Bridge / MLAG / Bond<br/>nv show mlag & /proc/net/bonding"]
    L2 --> L3["3. Underlay BGP Unnum<br/>show ip bgp summary"]
    L3 --> L4["4. EVPN / VXLAN<br/>show bgp l2vpn evpn"]
    L4 --> L5["5. End-to-End Host<br/>ping / MTU / ARP"]
```

## 2. Essential Command Cheat Sheet

| Layer | Command | What to Check |
| :--- | :--- | :--- |
| System | `nv show system` | Cumulus version `5.12.1`, uptime, health |
| Interfaces | `nv show interface brief` | Admin/Oper `up`, MTU `9216`, LLDP neighbor |
| Bridge | `nv show bridge domain br_default` | VLAN `100` tagged, member ports forwarding |
| MLAG | `nv show mlag` | `peer-alive: True`, `backup-active: True`, `anycast-ip: 10.10.10.12` |
| MLAG Drift | `nv show mlag consistency-checker` | Zero conflicts (`-`) |
| MLAG Bond | `nv show interface bond1` | `mlag.status: dual` (NOT `single`!), `lacp-rate: fast` |
| VRR | `nv show interface vlan100 ip vrr` | `state: up`, identical IP & vMAC on `leaf01`/`02` |
| Underlay BGP | `sudo vtysh -c "show ip bgp summary"` | Established state, prefix counts |
| Underlay RIB | `sudo vtysh -c "show ip route bgp"` | Remote VTEP `/32` routes installed |
| EVPN Control | `sudo vtysh -c "show bgp l2vpn evpn"` | Type-2 MAC/IP, correct Next-Hop & `RT:1657:1000100` |
| EVPN State | `nv show evpn` | Operational VNIs and remote VTEPs |
| Host Bond | `cat /proc/net/bonding/uplink` | `Number of ports: 2`, valid Partner MAC, zero churn |
| Host Routing | `route -n` / `ip addr` | `192.168.100.0/24` on `uplink`, mgmt on `eth0` |
| MTU Test | `ping -M do -s 8972 <dst>` | Detects VXLAN overhead drops |

## 3. Symptom-to-Root-Cause Quick Table

| Symptom | First Command to Run | Likely Root Cause |
| :--- | :--- | :--- |
| `server01` pings `.254`, fails `.12` | `sudo vtysh -c "show bgp l2vpn evpn"` | Missing Type-2 route, VNI mismatch, or underlay `10.10.10.3/32` missing |
| `server01` shows `Partner Churn State: churned` | `nv show interface bond1` | LACP PDUs blocked or mismatched bond mode; `lacp-bypass` masking failure |
| Large packets hang, small pings work | `nv show interface brief` | MTU `1500` on link or host causing VXLAN fragmentation/drop |
| `spine01` BGP neighbor stuck `Active` | `nv show interface swp1` | Link down, IPv6 link-local missing, or wrong `remote-as` |
| `deploy.yml` fails with `state must be one of...` | Check task module | Used `nvidia.nvue.config` instead of `nvidia.nvue.command` |
| `deploy.yml` concatenates two commands | Check `leaf_main.j2` | Jinja2 `{% include %}` stripped newline (add `{{ '\n' }}`) |
| `sudo` fails on Ubuntu host in Ansible | Check `ansible-hosts/hosts` | Typo `ansible_bcome_pass` (missing `e`) |
