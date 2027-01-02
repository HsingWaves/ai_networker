# AI Data Center Networking Portfolio

Welcome! I am a **CCNP Enterprise-certified software engineer** transitioning into **AI Data Center Networking, NVIDIA Networking, HPC, and Network Automation**.

This public repository contains **original English technical documentation, Mermaid diagrams, and deep read-only analyses of Cumulus Linux 5.12.1 lab fabrics**. It contains **zero proprietary course files, slides, raw PDFs, videos, or credentials**.

> **Progress**: Incremental 30-day technical publication series (Snapshot: Day 10 of 30).

---

## Primary Hands-On Fabric Analyses (NVIDIA Labs)

- [NVIDIA Lab 2 — Cumulus Linux 5.12.1 MLAG & EVPN-VXLAN L2VNI](./labs/nvidia-lab2-mlag-evpn/README.md) (14 docs, 12 failure scenarios, 32 progressive Q&As)
- [NVIDIA Lab 3 — Cumulus Linux 5.12.1 No-MLAG Multi-VRF EVPN-VXLAN + ASA + NetQ](./labs/nvidia-lab3-nomlag-multi-vrf-evpn/README.md) (14 docs, 12 failure scenarios, 32 progressive Q&As)
- Hypothesis-Driven Lab Technical Validation (H01–H10) *(Scheduled Day 11)*
- Lab 2 vs. Lab 3 Configuration-Grounded Comparison *(Scheduled Day 11)*

## Technical Articles (Original English Guides)

### RDMA & RoCEv2
- [RoCEv2 Architecture and Lossless Ethernet](./articles/rdma-rocev2/rocev2-architecture-and-lossless-ethernet.md)
- RoCEv2 Host Preparation and ConnectX NIC Tuning *(Scheduled Day 12)*

### Lossless Ethernet & Congestion Control
- PFC (IEEE 802.1Qbb) Deep Dive and Deadlock Prevention *(Scheduled Day 12)*
- ECN, CNP, and Buffer Watermark Tuning *(Scheduled Day 13)*
- DCQCN Congestion Control Explained *(Scheduled Day 14)*

### Fabric Design & Load Balancing
- Spine-Leaf Clos and Rail-Optimized AI Topologies *(Scheduled Day 15)*
- ECMP Hash Polarization and Adaptive Routing *(Scheduled Day 16)*

### Cumulus Linux, Automation & Monitoring
- Cumulus Linux 5.x NVUE and BGP Unnumbered (RFC 5549) *(Scheduled Day 17)*
- Ansible Modular NVUE Jinja2 Templates *(Scheduled Day 18)*
- NVIDIA NetQ Operations, Telemetry, and Validations *(Scheduled Day 19)*

### InfiniBand & Fabric Management
- InfiniBand Architecture Fundamentals *(Scheduled Day 20)*
- InfiniBand vs. RoCEv2: Engineering Selection Framework *(Scheduled Day 21)*
- OpenSM and NVIDIA UFM Fabric Operations *(Scheduled Day 22)*
- InfiniBand Switch Deployment and Diagnostics *(Scheduled Day 22)*

### GPU Networking, NCCL, DPU & Kubernetes
- GPU Topology, Parallelism, and AI Collective Communications *(Scheduled Day 23)*
- GPUDirect RDMA (GDR) and GPUDirect Storage (GDS) *(Scheduled Day 24)*
- NCCL Collectives, Tuning, and Troubleshooting *(Scheduled Day 25)*
- BlueField DPU Offloading and Kubernetes RDMA Integration *(Scheduled Day 29)*

### Testing, Troubleshooting, Open Networking & Interview Prep
- RDMA Benchmarking with `perftest` (`ib_write_bw`, `ib_read_lat`) *(Scheduled Day 26)*
- Lossless Network Troubleshooting Runbook *(Scheduled Day 27)*
- SONiC Architecture and ONIE Provisioning Overview *(Scheduled Day 28)*
- AI Data Center Networking Interview Playbook (30-Day Capstone) *(Scheduled Day 30)*

---

## Disclaimer

All documentation in this directory is independently authored original technical writing for educational and portfolio purposes. Commands marked `[Verified]` reflect validated syntax or configurations; commands/outputs marked `[Illustrative]` are reference examples and never fabricated benchmark results.
