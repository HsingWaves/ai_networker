# Lab 3 Design Decisions & Trade-Offs

## 1. No-MLAG (Host `active-backup`) vs. MLAG vs. EVPN Multihoming
- **Why No-MLAG?** Eliminates `peerlink`, `clagd` split-brain risks, strict peer consistency checks, and 2-switch failure domain coupling.
- **Cost of `active-backup`**: Uses only 50% of host NIC bandwidth under normal load and introduces brief failback churn (`primary_reselect always`).
- **Best alternative for high-throughput hosts**: **EVPN Multihoming (ESI-LAG)** (active-active without peerlink) or **L3-to-the-Host** (BGP on host / multi-rail NICs for AI GPU nodes).

## 2. 4-Spine ECMP vs. Single Spine (Lab 2)
- 4 spines provide **N+1 resiliency** (one spine loss degrades capacity by 25%, not 100%) and **4-way ECMP** scaling.
- `path-selection multipath aspath-ignore on` ensures ECMP remains functional even if spines move from a shared ASN (`4200000000`) to distinct ASNs.

## 3. Symmetric IRB vs. Asymmetric IRB
- **Symmetric IRB** (`RED` L3VNI `4001`, `BLUE` L3VNI `4002`) only requires leafs to instantiate VLANs/VNIs for **locally attached** subnets while routing cross-subnet traffic over a single per-VRF L3VNI. Much better TCAM/MAC scale than Asymmetric IRB.

## 4. Firewall-on-a-Stick (`border01` + ASA) vs. Distributed Route Leaking
- Centralized stateful ASA enables L4–L7 inspection and session tracking between `RED` and `BLUE`, at the cost of extra latency (4 L3 hops observed: TTL `60`, ~`22.9 ms` VM RTT) and a **SPOF** unless `border02` + HA firewall are added.
- Note: **Adding `border02` without stateful firewall clustering risks asymmetric TCP drops!**

## 5. `arp-nd-suppress on`
- Dramatically lowers BUM ARP flooding across VXLAN tunnels by answering ARP requests locally from EVPN Type-2 MAC/IP entries. Trade-off: requires clean EVPN mobility updates to avoid stale cache entries.

## 6. Missing Automation Templates (vs. Lab 2)
- Lab 3 lacks Lab 2's modular NVUE Jinja2 templates — and **that directly explains** why manual copy-paste bugs crept in (`leaf01`/`02` missing `vrf BLUE` ASN, duplicate SVI `.2`/`.3` IPs, `border01` missing `aspath-ignore`). Automating Lab 3 with role-based NVUE templates is the highest-ROI engineering upgrade.
