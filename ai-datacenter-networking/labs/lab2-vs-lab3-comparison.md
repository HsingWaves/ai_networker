# NVIDIA Lab 2 vs. Lab 3 — Portfolio Comparison

| Attribute | Lab 2 (`nvidia-lab2-mlag-evpn`) | Lab 3 (`nvidia-lab3-nomlag-multi-vrf-evpn`) |
| :--- | :--- | :--- |
| **NOS / Version** | Cumulus Linux `5.12.1` (virtual) | Cumulus Linux `5.12.1` (virtual) |
| **Topology** | 1 Spine, 3 Leafs, 2 Servers | 4 Spines, 4 Leafs, 1 configured Border (`border02` unconfigured), 6 Servers, Cisco ASA `FW1`, NetQ v4.15.0 |
| **Underlay ECMP** | **No** (single spine SPOF) | **Yes** (4-way ECMP, `aspath-ignore on`) |
| **Redundancy** | MLAG (`leaf01`/`02`) + 802.3ad LACP | **No-MLAG** + host `active-backup` bond |
| **Gateway** | VRR (`192.168.100.254/24`) | VRR Anycast (`10.1.10/20/30.1/24`) |
| **Overlay** | L2VNI only (`1000100`, `default` VRF) | Multi-VRF Symmetric IRB (`RED` `4001`, `BLUE` `4002`, `arp-nd-suppress on`) |
| **Inter-VRF Security** | None | `border01` + Cisco ASA `FW1` (EVPN Type-5) |
| **Automation** | Modular NVUE Jinja2 templates (`nvidia.nvue.command`) | `start_lab.yml` reset only (no NVUE templates) |
| **Monitoring** | WJH config only (no NetQ) | WJH config + **NetQ v4.15.0** UI |
| **QoS / RoCEv2 / PFC / ECN** | **Absent** | **Absent** |
| **Key Source Bugs** | LACP `churned` masked by `lacp-bypass`; `ansible_bcome_pass` typo; unnecessary spine NVE config | `leaf01/02` missing `vrf BLUE` ASN; duplicate `.2/.3` SVIs; `border01` SPOF; unreplied `10.1.10.14` ping; `ansible_bcome_pass` typo |

## Combined Portfolio Takeaway

Together, **Lab 2 + Lab 3** demonstrate progression from a single-spine MLAG L2VNI fabric with strong **Ansible NVUE automation** (Lab 2) to a scaled **4-way ECMP No-MLAG multi-VRF Symmetric IRB fabric with stateful border firewalling and NetQ observability** (Lab 3). The natural next step is building a **hardware-backed (or soft-RoCE) lossless RoCEv2 lab** to complement these two fabrics.
