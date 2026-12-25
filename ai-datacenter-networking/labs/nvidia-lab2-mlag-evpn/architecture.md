# Lab 2 Architecture

## 1. Layered Architecture Overview

Lab 2 separates the fabric into four planes across **4 Cumulus Linux 5.12.1 virtual switches** (`spine01`, `leaf01`, `leaf02`, `leaf03`) and **2 Ubuntu servers** (`server01`, `server02`):

```mermaid
flowchart TB
    subgraph Mgmt["Management Plane (Out-of-Band VRF: mgmt, 10.1.1.0/24)"]
        ANS["Ansible Controller<br/>(nvidia.nvue v1.2.9)"]
        ETH0["eth0 on all switches & servers<br/>SSH / NVUE REST API / NTP / MLAG Backup"]
    end

    subgraph Underlay["Underlay Control & Data Plane (VRF: default)"]
        BGP["eBGP Unnumbered (RFC 5549)<br/>IPv6 Link-Local RAs + Auto-ASN<br/>Advertises Loopbacks /32 & Connected"]
    end

    subgraph Overlay["Overlay Control & Data Plane (MP-BGP EVPN + VXLAN)"]
        EVPN["L2VPN EVPN (Type-2 MAC/IP, Type-3 IMET)<br/>VLAN 100 -> L2VNI 1000100<br/>Shared Anycast VTEP: 10.10.10.12 (leaf01/02)"]
    end

    subgraph Access["Host Access Plane"]
        MLAG["MLAG Pair (leaf01 + leaf02)<br/>Peerlink: swp9-10 | bond1 (mlag id 1)<br/>VRR GW: 192.168.100.254/24"]
        SH["Single-Homed Leaf (leaf03)<br/>swp1 Access VLAN 100"]
    end

    Mgmt --> Underlay --> Overlay --> Access
```

## 2. Plane-by-Plane Breakdown

### Underlay Plane
- **Protocol**: eBGP Unnumbered (`remote-as external`) using IPv6 Router Advertisements (RAs) and link-local addresses on `swp11` (leafs) and `swp1-3` (spine).
- **ASN Assignment**: Cumulus Auto-ASN keywords:
  - `spine` → `4200000000`
  - `leaf` → unique private 4-byte ASNs (`4259841657`, `4259907193`, `4259972729`)
- **Prefix Advertisement**: `redistribute connected` under `ipv4-unicast` advertises `/32` loopbacks (`10.10.10.1/32`, `.2/32`, `.3/32`, `.12/32` anycast VTEP) and `192.168.100.0/24`.
- **ECMP**: **Not applicable** — only one spine (`spine01`) exists, so each leaf has a single uplink path.

### Overlay Plane (EVPN-VXLAN L2VNI)
- **Encapsulation**: VXLAN over UDP port `4789` (standard kernel/switch VXLAN).
- **VNI Mapping**: Single L2VNI: VLAN `100` → VNI `1000100` inside `br_default` (VLAN-aware bridge, RSTP enabled, ageing `1800s`, native untagged VLAN `1`).
- **VTEP Design**:
  - `leaf01` source: `10.10.10.1`, MLAG shared anycast IP: `10.10.10.12`
  - `leaf02` source: `10.10.10.2`, MLAG shared anycast IP: `10.10.10.12`
  - `leaf03` source: `10.10.10.3`
- **No L3VNI / Tenant VRFs**: Routing remains in VRF `default`; no inter-VRF isolation or symmetric IRB is configured.

### Redundancy & First-Hop Plane
- **MLAG (`clag`)**: Package `1.6.0-cl5.12.0u3`, protocol `1.7.0`. Uses `peerlink` (`swp9-10`, auto-created sub-interface `peerlink.4094`), `peer-ip linklocal`, `backup` over `mgmt` VRF, shared system MAC `44:38:39:BE:EF:BB`, `init-delay 10`, and `priority 1000` on `leaf01` (`32768` default on `leaf02`).
- **VRR**: Active-active virtual gateway `192.168.100.254/24` with vMAC `00:00:00:00:01:00` on `vlan100` of both `leaf01` and `leaf02`.

### Management, Security & Telemetry Plane
- **Out-of-Band VRF (`mgmt`)**: Table `1001` isolates `eth0` management (`10.1.1.0/24`) from data-plane routing.
- **NVUE REST API & SSH**: Enabled on all switches (`system.api.state: enabled`, `system.ssh-server.state: enabled`).
- **AAA & Password Hardening**: `password-hardening` is **disabled** for lab convenience; role `system-admin` grants `nvapply` and `sudo`. Default lab credentials must be replaced outside isolated labs.
- **What Just Happened (WJH)**: Enabled on all switches in bootstrap `config.yaml` (`forwarding` triggers for `l2`, `l3`, `tunnel`).
- **NTP**: Configured inside `mgmt` VRF pointing to `0-3.cumulusnetworks.pool.ntp.org`.

### Automation Plane
- **Day-0 Reset (`playbook/start_lab.yml`)**: Copies static NVUE YAML bootstrap files (`nv config replace /tmp/config.yaml` + `nv config apply -y`) to switches and Netplan configs to Ubuntu hosts (`apt install traceroute net-tools`, flush ARP).
- **Day-1 Deployment (`playbook/nvue_templates/deploy.yml`)**: Dynamically includes `host_vars/<hostname>.yml`, chooses `leaf_main.j2` or `spine_main.j2`, and executes `nvidia.nvue.command` with `atomic: true`, `assume_yes: true`, `save: true`.

## 3. Hardware & Simulation Limitations

| Dimension | Lab 2 Virtual Environment | Production NVIDIA Spectrum ASIC Hardware |
| :--- | :--- | :--- |
| Platform | `N/A` (virtual switch image) | Spectrum-2/3/4 ASIC |
| Port Speed | `1G` virtual NICs (`auto-negotiate: off`) | 100G / 200G / 400G / 800G |
| Memory | `2.65 GB` total (~`1.15 GB` free) | Much larger control-plane RAM + hardware TCAM/tables |
| Data Plane Forwarding | Linux kernel / virtual bridge | Hardware ASIC pipeline (line-rate) |
| WJH Hardware Drops | Config present, but ASIC drop telemetry is unavailable | Full real-time hardware packet drop visibility |
| Lossless RoCEv2 / PFC / ECN | **Not supported / not configured** | Hardware-accelerated PFC, ECN, DCQCN, adaptive routing |
| Observed RTT | `~4.85–6.89 ms` ICMP (VM overhead) | Sub-10 µs fabric switching latency |
