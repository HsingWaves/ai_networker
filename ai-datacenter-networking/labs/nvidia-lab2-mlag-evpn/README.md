# NVIDIA Lab 2 — Cumulus Linux 5.12.1 MLAG & EVPN-VXLAN Fabric

> **Source Basis**: Read-only static configuration & topology analysis (original lab files are strictly excluded from this public repository).  
> **Evidence Level**: Configuration-grounded analysis. Runtime verification outputs are explicitly marked as *Expected* vs *Unverified* until executed personally in NVIDIA Air / Cumulus VX.

## Overview

NVIDIA Lab 2 models a classic **2-Spine / 4-Leaf Cumulus Linux 5.12.1 Clos fabric** using **MLAG (CLAG)** pairs for dual-homed servers, **RFC 5549 BGP Unnumbered** in the eBGP underlay, **EVPN-VXLAN L2VNI** bridging (`VLAN 10` → `VNI 10010`), and an **Anycast Gateway** on the leaf pairs. **RoCEv2, PFC, ECN, DCQCN, and QoS are NOT configured in this lab.**

## Quick Facts

| Attribute | Value |
| :--- | :--- |
| **NOS & Version** | NVIDIA Cumulus Linux `5.12.1` |
| **Topology** | 2 Spines, 4 Leafs (2 MLAG pairs), 4 Dual-Homed Servers, 1 OOB Mgmt Switch |
| **Underlay** | eBGP Unnumbered (RFC 5549, IPv6 Link-Local), ECMP multipath |
| **Overlay** | EVPN-VXLAN L2VNI (`VNI 10010`, `VLAN 10`), Shared Anycast VTEP |
| **Redundancy** | MLAG (`clag` peerlink + backup IP) + Anycast Gateway |
| **RoCEv2 / PFC / ECN** | **Absent** (standard EVPN-VXLAN fabric lab) |
| **Automation** | Modular Ansible + NVUE Jinja2 templates |

## Documentation Index

| Document | Scope |
| :--- | :--- |
| [architecture.md](./architecture.md) | System & fabric architecture, device inventory, control/data plane |
| [topology.md](./topology.md) | Mermaid topology, link & interface mapping, IP/ASN plan |
| [configuration-explained.md](./configuration-explained.md) | Line-by-line NVUE, BGP, MLAG, EVPN, Anycast GW breakdown |
| [deployment-guide.md](./deployment-guide.md) | Sanitized lab bring-up procedure & dependencies |
| [packet-walk.md](./packet-walk.md) | End-to-end L2VNI ARP + east-west VXLAN packet walks |
| [validation-plan.md](./validation-plan.md) | Expected vs unverified command checks & acceptance matrix |
| [failure-scenarios.md](./failure-scenarios.md) | 12 failure scenarios (MLAG, LACP, BGP, EVPN, VXLAN, GW) |
| [troubleshooting-guide.md](./troubleshooting-guide.md) | Layered CLI troubleshooting runbook |
| [design-decisions.md](./design-decisions.md) | Trade-offs, MLAG vs no-MLAG, L2VNI vs L3VNI |
| [interview-questions.md](./interview-questions.md) | 32 progressive English interview Q&As |
| [interview-story.md](./interview-story.md) | STAR-format engineering narrative |
| [practical-exercises.md](./practical-exercises.md) | Hands-on break-fix & validation exercises |
| [lessons-learned.md](./lessons-learned.md) | Key takeaways & personal practice checklist |
