# Lab 2 Packet Walk (Control Plane & Data Plane)

## 1. Control-Plane Walk: BGP Unnumbered & EVPN Type-2 Advertisement

```mermaid
sequenceDiagram
    participant S1 as server01<br/>(192.168.100.11)
    participant L1 as leaf01 (MLAG Prim)<br/>(lo 10.10.10.1 / anycast .12)
    participant SP1 as spine01<br/>(ASN 4200000000)
    participant L3 as leaf03<br/>(lo 10.10.10.3)
    participant S2 as server02<br/>(192.168.100.12)

    Note over L1,SP1: 1. Underlay (RFC 5549 BGP Unnumbered)
    L1->>SP1: IPv6 RA (fe80::5201:ff:fe02:b) -> eBGP Open (ASN 4259841657)
    SP1->>L1: eBGP Update (10.10.10.3/32 via swp1)

    Note over S1,L1: 2. Local Host Learning
    S1->>L1: ARP/Frame (MAC 2a:af:ad:b3:a9:db, IP 192.168.100.11) on bond1 (VLAN 100)

    Note over L1,L3: 3. EVPN Type-2 Route Advertisement
    L1->>SP1: MP-BGP EVPN Type-2 [RD 10.10.10.1:2, RT 1657:1000100]<br/>MAC 2a:af:ad:b3:a9:db, IP 192.168.100.11, NH 10.10.10.12
    SP1->>L3: Re-advertise Type-2 (AS-Path: 4200000000 4259841657, NH 10.10.10.12 preserved)
    L3->>SP1: MP-BGP EVPN Type-2 [RD 10.10.10.3:2, RT 1657:1000100]<br/>MAC 50:01:00:06:00:01, IP 192.168.100.12, NH 10.10.10.3
    SP1->>L1: Re-advertise Type-2 (NH 10.10.10.3)
```

### Verified EVPN Type-2 Entries (`leaf01` Source Output)

- **Local host (`server01`)**:
  - RD: `10.10.10.1:2`
  - NLRI: `[2]:[0]:[48]:[2a:af:ad:b3:a9:db]:[32]:[192.168.100.11]`
  - Next Hop: **`10.10.10.12`** (MLAG shared anycast VTEP — NOT `10.10.10.1`!)
  - Extended Communities: `ET:8` (VXLAN encapsulation), `RT:1657:1000100`
- **Remote host (`server02`)**:
  - RD: `10.10.10.3:2`
  - NLRI: `[2]:[0]:[48]:[50:01:00:06:00:01]:[32]:[192.168.100.12]`
  - Next Hop: **`10.10.10.3`** (`leaf03` loopback)
  - AS-Path: `4200000000 4259972729` (`spine01` → `leaf03`)
  - Extended Communities: `RT:1657:1000100 ET:8`

## 2. Data-Plane Walk: `server01` → `server02` (Same VLAN 100, L2VNI `1000100`)

1. **`server01` transmits**:
   - Inner Ethernet: Src `2a:af:ad:b3:a9:db`, Dst `50:01:00:06:00:01` (same subnet `192.168.100.0/24`, no gateway lookup).
   - Inner IP: Src `192.168.100.11`, Dst `192.168.100.12` (ICMP Echo Request, TTL `64`).
   - Leaves via `uplink` bond (`eth1` or `eth2`).
2. **Ingress VTEP (`leaf01` or `leaf02`)**:
   - Receives untagged frame on `bond1`, classifies into `br_default` VLAN `100`.
   - MAC table hit for `50:01:00:06:00:01` points to remote VTEP `10.10.10.3`, VNI `1000100`.
   - **VXLAN Encapsulation**:
     - Outer IP: Src **`10.10.10.12`** (shared anycast VTEP), Dst **`10.10.10.3`**.
     - Outer UDP: Src hashed entropy port, Dst **`4789`**.
     - VXLAN Header: VNI **`1000100`**.
   - Routes via underlay BGP route `10.10.10.3/32` out `swp11` toward `spine01`.
3. **Spine Transit (`spine01`)**:
   - Performs standard **IPv4 lookup** on outer Dst `10.10.10.3` (no VXLAN decap/encap).
   - Forwards out `swp3` toward `leaf03`.
4. **Egress VTEP (`leaf03`)**:
   - Matches local VTEP `10.10.10.3`, strips outer Ethernet/IP/UDP/VXLAN headers.
   - Maps VNI `1000100` → local VLAN `100`.
   - Forwards untagged inner Ethernet frame out access port `swp1` to `server02`.
5. **Return Traffic (`server02` → `server01`)**:
   - `leaf03` encapsulates with outer Dst **`10.10.10.12`** (anycast VTEP).
   - `spine01` delivers to whichever MLAG peer (`leaf01` or `leaf02`) is selected (both advertise `10.10.10.12/32`).
   - That MLAG leaf decapsulates and sends the frame directly down its local `bond1` link to `server01` — avoiding peerlink traversal during normal operation.
