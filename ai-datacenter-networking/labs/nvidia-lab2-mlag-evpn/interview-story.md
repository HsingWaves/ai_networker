# Lab 2 Interview Story (Honest Narrative)

> **Honesty Rule**: Clearly distinguish between **configuration analysis / virtual lab design** and **production experience**. Never fabricate throughput numbers or outages you did not personally resolve.

## 60-Second English Pitch

> "As part of my transition from CCNP Enterprise software engineering into AI Data Center Networking, I analyzed and documented a Cumulus Linux 5.12.1 Leaf-Spine EVPN-VXLAN lab using MLAG, BGP Unnumbered, VRR, and Ansible modular NVUE Jinja2 templates. The fabric uses a single spine, an MLAG pair with a shared anycast VTEP (`10.10.10.12`), and a standalone leaf stretching VLAN `100` over L2VNI `1000100`.
>
> Reviewing the real CLI captures and automation code uncovered three subtle engineering issues: first, `server01`'s LACP bond was actually failing (`churned`, zero partner MAC, MLAG `status: single`), masked only because `lacp-bypass` was enabled; second, the Ansible inventory had an `ansible_bcome_pass` typo and hardcoded lab credentials; and third, the Jinja2 templates rendered unnecessary VXLAN settings on the spine and had to normalize YAML `on`/`off` booleans for NVUE. I documented the full architecture, 12 failure scenarios, packet walks, and 32 progressive interview Q&As while clearly separating verified source outputs from items still awaiting my live lab execution."

## 3-Minute STAR-Style Technical Walkthrough

- **Context**: Needed a concrete, production-realistic Cumulus Linux 5.x fabric to bridge my CCNP Enterprise routing/switching foundation into modern Clos fabrics and network automation.
- **Technical Design Reviewed**:
  - Underlay: eBGP Unnumbered (RFC 5549) over IPv6 link-local with Auto-ASN (`leaf`/`spine`).
  - Redundancy: MLAG (`leaf01`/`02`) with `peerlink`, `mgmt` VRF backup, `init-delay 10`, and active-active VRR (`192.168.100.254/24`).
  - Overlay: EVPN-VXLAN L2VNI `1000100`, shared anycast VTEP `10.10.10.12`.
  - Automation: `playbook/nvue_templates/deploy.yml` using `nvidia.nvue.command` v1.2.9 (`atomic: true`) and modular Jinja2 role templates.
- **Real Engineering Findings (Differentiator)**:
  1. Identified that `lacp-bypass` masked an active LACP negotiation failure in the captured outputs.
  2. Flagged spine over-configuration (`nve vxlan enable on` / `route-export to-evpn`).
  3. Caught inventory typo (`ansible_bcome_pass`) and secret-hygiene gaps.
  4. Explicitly noted that **Lab 2 has no RoCEv2, PFC, ECN, or ECMP** — explaining precisely what hardware and QoS changes are needed for AI GPU training fabrics.
- **Next Hands-On Step**: Re-deploy in Cumulus VX / NVIDIA Air, fix LACP to reach `dual`, capture live EVPN Type-2 packets, and migrate the lab to Ansible Vault.
