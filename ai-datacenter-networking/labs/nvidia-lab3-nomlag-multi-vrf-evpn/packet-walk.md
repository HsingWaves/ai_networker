# Lab 3 Packet Walk (Symmetric IRB & Inter-VRF ASA)

## 1. Intra-VRF Cross-Subnet Walk (Symmetric IRB): `server01` → `server05` (VRF `RED`)

- **Source**: `server01` (`10.1.10.11`, VLAN `10`, VRF `RED`, active on `leaf01:swp1`).
- **Destination**: `server05` (`10.1.20.15`, VLAN `20`, VRF `RED`, active on `leaf03:swp2`).

1. **`server01` sends frame**: Dst IP `10.1.20.15` (remote subnet) → sends to VRR GW `10.1.10.1` (vMAC `00:00:00:00:01:00`).
2. **`leaf01` (Ingress VTEP)**:
   - Terminates L2, routes inside **VRF `RED`** (`show ip route vrf RED`).
   - Matches host route: `B>* 10.1.20.15/32 via 10.255.255.3, vlan3159_l3 onlink` (learned via EVPN Type-2 with `RT:58399:20 RT:58399:4001 Rmac:50:00:00:09:00:19`).
   - Decrements TTL (`64 → 63`). Rewrites **inner Dst MAC** to `leaf03`'s **Router MAC (`50:00:00:09:00:19`)** and **encapsulates in VXLAN using L3VNI `4001`** (NOT L2VNI `20`!).
   - Outer IP: Src `10.255.255.1`, Dst `10.255.255.3`, UDP Dst `4789`.
   - Picks 1 of 4 equal-cost spine links (`swp11–14`) via ECMP hash.
3. **Spine Transit (`spine01–04`)**: Plain IPv4 lookup on `10.255.255.3` → forwards to `leaf03`.
4. **`leaf03` (Egress VTEP)**:
   - Strips outer VXLAN header, maps L3VNI **`4001`** → **VRF `RED`**.
   - Routes `10.1.20.15/32` out `vlan20` / `swp2` (`TTL 63 → 62`) to `server05`.

## 2. Inter-VRF Firewall-on-a-Stick Walk: `server01` (`RED`) → `server03` (`BLUE`)

```mermaid
sequenceDiagram
    participant S1 as server01<br/>(RED 10.1.10.11)
    participant L1 as leaf01<br/>(RED/BLUE VTEP)
    participant SP as spine01-04<br/>(4-Way ECMP)
    participant B1 as border01<br/>(10.255.255.21)
    participant FW as Cisco ASA FW1<br/>(RED .101.254 / BLUE .102.254)
    participant S3 as server03<br/>(BLUE 10.1.30.13)

    S1->>L1: IP 10.1.10.11 -> 10.1.30.13 (TTL 64)
    L1->>SP: VXLAN L3VNI 4001 (10.255.255.1 -> .21) [EVPN Type-5]
    SP->>B1: Underlay IPv4 forward
    B1->>FW: VLAN 101 untagged -> Gi0/0 (10.1.101.254)
    Note over FW: Stateful inspect + same-security permit
    FW->>B1: Gi0/1 (10.1.102.254) -> VLAN 102 (BLUE)
    B1->>SP: VXLAN L3VNI 4002 (10.255.255.21 -> .1)
    SP->>L1: Underlay IPv4 forward
    L1->>S3: VRF BLUE -> VLAN 30 -> swp3 (TTL 60 observed)
```

*(Note: Observed `server01 → server03` ping in `lab_10_asa.md` shows `ttl=60 time=22.9 ms`, confirming 4 L3 hops decremented TTL: `leaf01 [RED]` → `border01 [RED]` → `FW1` [transparent/L3] → `border01 [BLUE]` → `leaf01 [BLUE]`.)*

## 3. Observed `server01 → server04` Anomaly

In both `lab_7_leaf_spine_evpn_vxlan.md` and `lab_10_asa.md`, the captured `ping 10.1.10.14` command output contains **zero ICMP replies** despite `10.1.10.14/32` appearing in `leaf01`'s `show ip route vrf RED` table. This must be treated as **[Anomaly Observed in Source Output]** until re-verified live (likely stale ARP/MAC or capture truncation, or duplicate SVI interference).
