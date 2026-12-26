# InfiniBand vs. RoCEv2: Engineering Selection Framework

> **Evidence Labels**: Objective architectural trade-off framework — no vendor hype or fabricated benchmarks.

## 1. Overview

Choosing between **InfiniBand (IB)** and **RoCEv2 (Lossless Ethernet)** is one of the highest-impact architectural decisions for an AI data center. Neither wins universally; the right choice depends on **scale, workload sensitivity, multi-tenancy, TCO, and team operations**.

## 2. Five-Dimension Decision Matrix

| Dimension | InfiniBand (Quantum-2/XDR) | RoCEv2 (Spectrum-X / Standard Ethernet) |
| :--- | :--- | :--- |
| **1. Performance & Tail Latency** | Deterministic ultra-low latency; native credit-based flow control; **SHARP** in-network compute | Very competitive on Spectrum-X (AR + congestion control); slightly higher tail-latency sensitivity on commodity switches |
| **2. Lossless Mechanism** | Native per-VL credits (no pause storms) | PFC (`802.1Qbb`) + ECN (`RFC 3168`) + DCQCN (or newer AR/UEC) |
| **3. Control Plane & Ops** | Centralized **OpenSM / UFM** (turnkey, specialized skills) | Distributed **BGP / EVPN / Ansible / NetQ / gNMI** (leverages huge Ethernet talent pool) |
| **4. Multi-Tenancy & Cloud** | PKey isolation; fewer cloud-native overlay primitives | Strong multi-tenant integration (EVPN-VXLAN, VPCs, standard firewalls, frontend convergence) |
| **5. Ecosystem & TCO** | Higher CapEx, single primary switch ecosystem (NVIDIA) | Broad multi-vendor competition (NVIDIA, Arista, Cisco, Broadcom, SONiC); reuses DC cabling & tooling |

## 3. Architecture Summary

```mermaid
flowchart TB
    REQ["AI Cluster Requirement"] --> Q1{"Turnkey HPC / extreme latency<br/>& single-tenant superpod?"}
    Q1 -->|Yes| IB["InfiniBand + UFM<br/>(Native credits + SHARP)"]
    Q1 -->|No| Q2{"Multi-tenant cloud, Ethernet team,<br/>or open SONiC/UEC strategy?"}
    Q2 -->|Yes| ROCE["RoCEv2 (Spectrum-X / Ethernet)<br/>(ECMP/AR + ECN/DCQCN + PFC)"]
```

## 4. When to Choose Each

- **Choose InfiniBand** when building tightly coupled HPC simulations or dedicated frontier LLM training pods where minimizing tail latency and maximizing turnkey NVIDIA integration outweigh CapEx and single-vendor risk.
- **Choose RoCEv2** when operating hyperscale multi-tenant AI clouds, inference fleets, mixed storage+training environments, or organizations with deep Ethernet/BGP/Ansible automation teams.

## 5. Common Interview Questions

1. **In an interview with a CTO preferring IB while you support RoCEv2 (or vice versa), how do you frame the discussion?**  
   Never dogmatically champion one protocol. Present a structured comparison across **latency/tail behavior, multi-tenancy, CapEx/OpEx, supply-chain flexibility, and team operational readiness** tied to the company's actual workload.
2. **Why do inference clusters strongly favor RoCEv2 / Ethernet?**  
   Inference has lower sustained east-west collective pressure than pre-training, prioritizes cost-efficiency, integrates directly with Kubernetes/frontend load balancers, and benefits from standard Ethernet ops.
3. **What is the role of the Ultra Ethernet Consortium (UEC) in this debate?**  
   UEC aims to standardize Ethernet-native features (Link-Local Retry, packet spraying, modern congestion control) to narrow the historical reliability/latency gap with InfiniBand.

## 6. References

- **IBTA Specification & RoCEv2 Annex A17**
- **NVIDIA Quantum InfiniBand & Spectrum-X Architecture Overviews**
- **Ultra Ethernet Consortium (UEC) Technical Whitepaper**
