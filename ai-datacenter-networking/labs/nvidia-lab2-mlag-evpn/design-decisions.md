# Lab 2 Design Decisions & Trade-Offs

## 1. MLAG vs. EVPN Multihoming (ESI-LAG) vs. Host Active-Backup

| Option | Pros | Cons | Verdict in Lab 2 |
| :--- | :--- | :--- | :--- |
| **MLAG** (`leaf01`/`02`) | Simple for hosts (standard 802.3ad LACP); active-active forwarding | Requires dedicated `peerlink`, strict config consistency, complex split-brain logic, limited to 2-switch pair | **Chosen in Lab 2** (classic DC access redundancy) |
| **EVPN Multihoming (ESI-LAG)** | Eliminates peerlink; scales >2 leafs; single control plane (BGP EVPN) | More complex EVPN Type-1/Type-4 troubleshooting; newer NOS maturity | Better modern alternative (especially on Cumulus 5.x) |
| **Host Active-Backup** | Zero switch-side MLAG/ESI config; simplest failure domains | Wastes 50% host bandwidth; slower failover / MAC mobility | **Chosen in Lab 3** (no-MLAG) |

## 2. Single Spine vs. Multi-Spine ECMP
- Lab 2 uses **1 spine (`spine01`)** to minimize VM RAM/CPU footprint while demonstrating MLAG + EVPN mechanics.
- **Production verdict**: Unacceptable due to complete SPOF and zero ECMP load balancing. Production fabrics require ≥2 spines (4 spines in Lab 3).

## 3. BGP Unnumbered (RFC 5549) & Auto-ASN vs. Static IP/ASN
- **Pros**: Eliminates hundreds of `/31` point-to-point subnets, reduces human error, accelerates scaling.
- **Cons**: Requires IPv6 link-local familiarity; Auto-ASN generates non-sequential 4-byte ASNs (`4259841657`) that are harder to recognize on sight than structured numbering.

## 4. L2VNI-Only vs. Multi-VRF Symmetric IRB
- Lab 2 implements **L2VNI only** (single VLAN `100`, VRF `default`), which is clean for learning MAC/IP learning and MLAG shared VTEPs.
- For multi-tenant isolation and scalable L3 routing across subnets, **Symmetric IRB with L3VNIs** (Lab 3) is required.

## 5. Modular NVUE Jinja2 Templates vs. Manual CLI
- Lab 2's `playbook/nvue_templates/` is the **strongest engineering artifact** in the entire source lab: separating `host_vars` from reusable role templates (`base`, `interfaces`, `mlag`, `bgp`, `evpn`) with `atomic: true` prevents partial commits.
- **Minor flaw to improve**: Move `nve vxlan enable on` and `route-export to-evpn` out of `spine_main.j2` because pure spines do not terminate VXLAN tunnels.

## 6. What Must Change to Run RoCEv2 / AI Training on Lab 2
Lab 2 **cannot** carry lossless AI training traffic as designed. To support RoCEv2, you would need:
1. Hardware NVIDIA Spectrum ASICs (not virtual Cumulus).
2. Multi-spine non-blocking Clos fabric (no single-spine SPOF) + rail-optimized cabling where appropriate.
3. Dedicated QoS policy: DSCP-to-TC classification, lossless buffer pool & headroom reservation, **PFC (802.1Qbb)** + PFC watchdog, **ECN (RFC 3168)** / WRED thresholds set below PFC.
4. Separation of management/TCP traffic from the lossless RoCEv2 queue.
5. ConnectX NIC configuration (`roce_v2`, MTU `9000`, `mlnx_qos`, DCQCN parameters).
