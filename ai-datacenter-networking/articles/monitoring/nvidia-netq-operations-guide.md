# NVIDIA NetQ Operations, Telemetry, and Validations

> **Evidence Labels**: References **NVIDIA Lab 3** NetQ **v4.15.0** UI observations alongside **NetQ 5.3** standalone deployment and acceptance architecture.

## 1. Overview

**NVIDIA NetQ** is a fabric-wide network operations, telemetry, and validation platform for Cumulus Linux (and SONiC/Spectrum) fabrics. It turns per-switch CLI checks into continuous, fabric-level observability and automated assertions.

## 2. Problem Statement

Logging into dozens or hundreds of switches via SSH to run `show ip bgp summary` and `show bgp l2vpn evpn` after every change does not scale — and misses subtle cross-node mismatches (like asymmetric MTUs, missing VRFs, or unconfigured border leafs).

## 3. Technical Background

NetQ runs lightweight **`netq-agent`** daemons on switches and streams structured state (LLDP, interfaces, BGP, EVPN, VXLAN, NTP, sensors, WJH events) to the **NetQ Platform** appliance, which stores history for time-travel queries and runs automated **Validations**.

### NetQ 5.3 Standalone Sizing & Network Prerequisites
When deploying a standalone NetQ 5.3 appliance (OVA + bundled TGZ installer):
- **Compute & Storage Baseline**: 16 vCPU, 64 GB RAM, 500 GB SSD, at least 1 GbE NIC, and SSD storage meeting **≥ 1,000 IOPS (4 KB)** with **P99 I/O latency < 10 ms**.
- **Non-Overlapping Internal Subnets**: Assign dedicated internal Pod and Service CIDRs (for the built-in Kubernetes stack) that do **not** overlap with management, fabric, or existing cluster ranges (for example, avoid collisions with common defaults such as `10.244.0.0/16` or `10.96.0.0/12`).
- **Network Hygiene**: Use a **static** management IP with DHCP disabled, a lowercase hostname resolving in `/etc/hosts`, and verified NTP time synchronization before running the installer.

| Communication Direction | Typical Port / Protocol | Purpose |
| :--- | :--- | :--- |
| Operator → NetQ | TCP `22` (SSH), TCP `443` (HTTPS) | Appliance management & Web GUI |
| NetQ → Switches | TCP `22` (SSH) | Discovery and agent onboarding |
| Switch Agent → NetQ | TCP `31980` or TLS TCP `31982` | Streaming telemetry transport |

## 4. Architecture

```mermaid
flowchart LR
    SW1["Cumulus Leaf/Spine<br/>(netq-agent)"] -->|"mgmt VRF telemetry"| NETQ["NetQ Platform<br/>(UI + Time-Series DB + Validation Engine)"]
    SW2["Border Leaf<br/>(netq-agent)"] -->|"mgmt VRF telemetry"| NETQ
    OP["Operator / CI Pipeline"] -->|"Web UI / CLI / REST"| NETQ
```

## 5. How It Works (Onboarding & Deployment Workflow)

### Appliance Deployment & Precheck Flow (NetQ 5.3 Standalone)
1. **Verify Baseline**: Confirm CPU/RAM/disk, static IP (disable DHCP safely with rollback), hostname, and NTP sync, then run `sudo opta-check` to validate vendor prerequisites.
2. **Install Standalone Platform**: Execute the offline bundle installer specifying the management interface and dedicated Pod/Service IP ranges.
3. **Allow Stabilization**: Wait 15–30 minutes after installation completes for built-in Kubernetes workloads and NetQ applications to become healthy.
4. **Separate Acceptance Gates**: Installer completion (`FINISHED`) and HTTPS `HTTP 200` only prove platform reachability. Independently verify:
   - First Web GUI login and password rotation (separate from the Linux OS account)
   - License / entitlement status
   - Onboarded switch agents showing `Fresh`

### Switch Onboarding Workflow (Verified in Lab 3, v4.15.0)
1. Configure SSH **Access Profile** for switch discovery/onboarding.
2. Stage compatible `netq-agent` and `netq-apps` `.deb` packages (version must match the NetQ server!).
3. Discover switches across the `mgmt` subnet and import them.
4. Assign fabric **roles** (`spine`, `leaf`, `border`) so topology tiers render properly.
5. Inspect **Topology**, **BGP**, and **EVPN** views, and execute **Validations**.

*(Lab 3 Note: NetQ clearly revealed `4 spines + 5 leaf/border devices`, `20` vertical links, `2` horizontal `leaf01–leaf02` links, and confirmed `border02` was **not** onboarded.)*

## 6. Configuration / CLI Examples

**[Verified — NetQ 5.3 Precheck & Platform Health]**
```bash
sudo opta-check
sudo netq show status
sudo netq show opta-health
```
*(Always redact sensitive fields such as activation keys from `netq show status` output before storing or sharing logs.)*

**[Illustrative — NetQ 5.3 Standalone Install Syntax]**
```bash
sudo netq install standalone full interface eth0 \
  bundle /mnt/installables/<NetQ-5.3.0-bundle.tgz> \
  pod-ip-range <pod-cidr> \
  service-ip-range <service-cidr>
```

**[Illustrative — NetQ CLI Validation Checks]**
```bash
netq check interfaces
netq check bgp
netq check evpn
netq check mtu
```
*(Exact CLI flags and Spectrum-X RoCE/Adaptive Routing UI tabs vary between **NetQ v4.15.0** and **NetQ 5.3**.)*

## 7. Verification Commands

**[Verified — Switch Agent & Appliance Checks]**
```bash
systemctl status netq-agent
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get pods -A
```
- Confirm all expected switches appear green (`Fresh`) in NetQ UI `Agents` tab (catching missing nodes like Lab 3's `border02` immediately).
- Verify internal Pod and Service IP pools match the non-overlapping ranges chosen at install time.

## 8. Common Failure Scenarios

1. **Agent / Server Version Mismatch**: Mixing `netq-agent 4.15.0` with a `NetQ 5.3` server breaks registration or telemetry schemas.
2. **`mgmt` VRF Reachability Blocked**: Switches cannot stream updates if firewall/routing drops TCP `31980` / TLS `31982`.
3. **Internal CIDR Overlap**: Built-in Kubernetes Pod/Service ranges colliding with management or lab routes break appliance routing.
4. **Inadequate Disk I/O**: Slow HDD or noisy virtual storage exceeding 10 ms P99 synchronous write latency destabilizes the platform database.
5. **Virtual Platform Limits**: In virtual labs (`platform: N/A`), physical optical DOM power and hardware WJH ASIC drop counters are unavailable.

## 9. Troubleshooting Methodology

1. Verify `mgmt` IP connectivity, NTP sync, and open telemetry ports (`31980`/`31982`) between switches and the NetQ server.
2. Confirm exact `netq-agent` version compatibility.
3. On persistent unhealthy states after install (beyond 30 minutes), capture `netq show status`, `netq show opta-health`, and collect an `opta-support` bundle rather than immediately resetting the appliance.
4. Maintain a pre-install VM snapshot and Netplan backup for clean rollback before changing management addressing.
5. Review NetQ **Events** and **Validations** history *before* and *after* every maintenance window.

## 10. Design Trade-Offs

- **NetQ vs. Prometheus + Grafana + gNMI**: NetQ excels at turnkey Cumulus/Spectrum validation logic, time-travel queries, and WJH/Spectrum-X integration; open-source gNMI + Prometheus offers vendor-neutral customization at higher engineering effort.

## 11. Interview Questions and Answers

1. **How does NetQ differ from traditional SNMP polling?**  
   NetQ uses streaming agent telemetry and maintains a stateful fabric model for automated cross-node Validations (BGP/EVPN/MTU/VLAN consistency) rather than polling raw OID counters.
2. **Why should you run NetQ Validations *both* before and after a maintenance change?**  
   Pre-change runs capture existing baseline defects; post-change diffs prove the change introduced zero regressions.
3. **Why is `netq install` reporting completion not sufficient for production acceptance?**  
   You must independently verify `netq show opta-health` (all applications healthy), Web GUI login & password rotation, license entitlements, and `Fresh` switch agent telemetry.

## 12. References

- **NVIDIA NetQ User Guide** (v4.15.x / 5.3)
- **NVIDIA NetQ 5.3 Standalone Deployment & Backup/Restore Documentation**
