# NVIDIA Lab 3 — Cumulus Linux 5.12.1 No-MLAG Multi-VRF EVPN-VXLAN + ASA + NetQ

> **Source Basis**: Read-only static configuration, topology & NetQ `v4.15.0` screenshot analysis (original lab files are strictly excluded from this public repository).  
> **Evidence Level**: Configuration-grounded analysis. Runtime states are distinguished from static design expectations.

## Overview

NVIDIA Lab 3 models a **no-MLAG multi-VRF EVPN-VXLAN fabric** on **Cumulus Linux `5.12.1`** featuring **Symmetric IRB**, **border leaf / external ASAv routing**, and **NVIDIA NetQ `4.15.0` telemetry**. **RoCEv2, PFC, ECN, DCQCN, and QoS are NOT configured in this lab.**

## Documentation Index

| Document | Scope |
| :--- | :--- |
| [architecture.md](./architecture.md) | No-MLAG multi-VRF EVPN architecture & control/data planes |
| [topology.md](./topology.md) | Mermaid topology, link & interface mapping, VRF/VNI/IP plan |
| [configuration-explained.md](./configuration-explained.md) | NVUE, Symmetric IRB, VRF-lite, ASA, and NetQ breakdown |
| [deployment-guide.md](./deployment-guide.md) | Sanitized lab bring-up & dependency sequence |
| [packet-walk.md](./packet-walk.md) | Symmetric IRB L3VNI & inter-VRF routing packet walks |
| [validation-plan.md](./validation-plan.md) | Verification commands, NetQ checks & acceptance criteria |
| [failure-scenarios.md](./failure-scenarios.md) | 12 failure scenarios (multi-VRF, Symmetric IRB, border, NetQ) |
| [troubleshooting-guide.md](./troubleshooting-guide.md) | Layered troubleshooting runbook across underlay/EVPN/NetQ |
| [design-decisions.md](./design-decisions.md) | No-MLAG vs MLAG, Symmetric vs Asymmetric IRB, border design |
| [interview-questions.md](./interview-questions.md) | 32 progressive English interview Q&As |
| [interview-story.md](./interview-story.md) | STAR-format engineering narrative |
| [practical-exercises.md](./practical-exercises.md) | Hands-on break-fix & validation exercises |
| [lessons-learned.md](./lessons-learned.md) | Key takeaways & personal practice checklist |

## Related Cross-Lab Documents

- [Lab 2 vs. Lab 3 Configuration-Grounded Comparison](../lab2-vs-lab3-comparison.md)
- [Hypothesis-Driven Lab Technical Validation (H01–H10)](../lab-technical-validation.md)
