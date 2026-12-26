# Lab 3 Interview Story (Honest Narrative)

## 60-Second English Pitch

> "My second portfolio project is an engineering analysis of a virtual Cumulus Linux 5.12.1 4-Spine × 4-Leaf + Border Leaf EVPN-VXLAN fabric built **without MLAG**. Unlike Lab 2's single-spine L2VNI design, Lab 3 introduces 4-way ECMP using BGP Unnumbered with `multipath aspath-ignore on`, host-side `active-backup` bonding with VRR anycast gateways, multi-tenant Symmetric IRB (`RED` L3VNI `4001`, `BLUE` L3VNI `4002`, `arp-nd-suppress on`), inter-VRF firewalling through a Cisco ASA on `border01`, and **NVIDIA NetQ v4.15.0** monitoring.
>
> Auditing the actual configs surfaced several real defects: `leaf01` and `leaf02` omitted the `vrf BLUE` BGP ASN, real SVI IPs (`.2`/`.3`) were duplicated across pods in the same L2VNI, `border02` was unconfigured leaving `border01` as a SPOF, and the `server01 → server04` ping capture showed zero replies. I documented the full packet walks, 12 failure scenarios, and 32 progressive interview Q&As — plus an honest plan to deploy, fix, and automate the fabric with modular NVUE templates."

## 3-Minute Technical Walkthrough

- **Architecture Contrast**: Explain why moving from Lab 2 (MLAG + 1 spine + L2VNI) to Lab 3 (No-MLAG + 4 spines + multi-VRF Symmetric IRB + ASA + NetQ) reflects real data-center scaling pressures.
- **Real Bugs Caught**: Mention `vrf BLUE` ASN omission, duplicate `.2`/`.3` SVIs, `border01` SPOF, `border01` missing `aspath-ignore`, `ansible_bcome_pass` typo, and NetQ v4.15.0 vs 5.3 version delta.
- **AI DC Networking Bridge**: Clearly explain why backend GPU training networks generally avoid stateful firewall hairpinning and keep RoCEv2 lossless queues physically or logically isolated from tenant/management traffic.
- **Next Hands-On Goal**: Personally rebuild Lab 3, execute failover tests (`eth1` down, `spine02` down, `border01` down), add `border02` HA design, and build Jinja2 NVUE templates matching Lab 2's pattern.
