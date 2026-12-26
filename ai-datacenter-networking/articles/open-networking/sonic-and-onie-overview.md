# SONiC Architecture and ONIE Provisioning Overview

> **Evidence Labels**: Conceptual reference grounded in open-source SONiC and OCP ONIE specifications. Operational examples clearly distinguish **verified command patterns** from **illustrative placeholders**.

## 1. Overview

**SONiC (Software for Open Networking in the Cloud)** is a Linux-based, containerized open-source network operating system widely deployed by hyperscalers and AI cloud operators. It decouples switch software from underlying ASIC hardware through the **Switch Abstraction Interface (SAI)**, enabling a single NOS stack across multiple switch silicon vendors. **ONIE (Open Network Install Environment)** is the standardized bare-metal boot and install environment pre-installed on white-box/OCP switches to load, replace, or recover NOS images such as Cumulus Linux or SONiC.

## 2. SONiC Architecture

```mermaid
flowchart TB
    FRR["BGP / FRR Container"] <--> REDIS["Redis DB (ConfigDB / AppDB / StateDB)"]
    SWSS["SwSS (Orchestration)"] <--> REDIS
    SYNC["syncd (SAI Adapter)"] <--> REDIS
    SYNC --> ASIC["Switch ASIC SDK<br/>(Broadcom / NVIDIA / Marvell)"]
```

- **Redis DB Decoupling**: Containers communicate via a central pub/sub Redis database rather than tight monolithic IPC — allowing independent upgrades, debugging, and restarts.
- **SAI (Switch Abstraction Interface)**: Abstracts vendor ASIC SDKs so SONiC runs across multiple switch silicon families (for example, NVIDIA Spectrum, Broadcom, Marvell, or the virtual `vs` software ASIC in labs).

### Containerized Service Architecture

SONiC isolates control-plane and platform functions into separate Docker containers sharing the central `database` container (`redis-server`):

| Container | Key Daemons / Components | Primary Responsibility |
| :--- | :--- | :--- |
| `database` | `redis-server` | Central shared state bus connecting all containers, CLI tools, and `sonic-cfggen`. |
| `swss` | `portsyncd`, `intfsyncd`, `neighsyncd`, `orchagent`, `intfmgrd`, `vlanmgrd` | Switch State Service; reconciles intent from `CONFIG_DB`/`APPL_DB` and drives forwarding objects toward the ASIC. |
| `syncd` | `syncd`, SAI API, vendor ASIC SDK | Translates `ASIC_DB` operations into vendor SDK calls that program kernel/platform drivers and switch silicon. |
| `bgp` | `bgpd`, `zebra`, `fpmsyncd` | FRR routing stack handling BGP/EVPN control plane and exporting routes into `APPL_DB` via FPM. |
| `teamd` | `teamd`, `teamsyncd` | LAG / PortChannel management and LACP state synchronization. |
| `lldp` | `lldpd`, `lldpmgrd`, `lldp_syncd` | Neighbor discovery and LLDP table synchronization. |
| `pmon` / `snmp` / `dhcp-relay` | `fancontrol`, `sensord`, `snmpd`, `dhcrelay` | Platform hardware monitoring, SNMP telemetry, and DHCP relay. |
| `iccpd` *(feature)* | `iccpd`, `mclagdctl` | Inter-Chassis Communication Protocol daemon used for MC-LAG keepalive and state sync. |

### Core Redis Databases

Understanding which Redis database owns a given state speeds up troubleshooting when a CLI change does not take effect in hardware:

| Database | Role | Typical Content / Troubleshooting Use |
| :--- | :--- | :--- |
| `CONFIG_DB` | Operator intent (source of truth) | Interfaces, VLANs, PortChannels, `DEVICE_METADATA`, MC-LAG, and startup persistence source for `config_db.json`. |
| `APPL_DB` | Desired runtime forwarding state | Processed ports, routes (from `fpmsyncd`), neighbors, and LAGs awaiting orchestration by `orchagent`. |
| `ASIC_DB` | SAI-level object programming | Abstracted ASIC objects (RIFs, routes, FDB, QoS queues) sent from `orchagent` to `syncd` for silicon programming. |
| `STATE_DB` | Live operational state | Link/interface status, transceiver info, and component readiness published by daemons and platform drivers. |
| `COUNTERS_DB` | Telemetry & hardware counters | Port byte/packet counters, queue drops, PFC, and ECN statistics polled from the ASIC. |

### CLI & Configuration Persistence Workflow

SONiC operators interact with two distinct command layers depending on the subsystem and image build:

- **Switch Management (`sonic-cli` / `config` / `show` in Bash)**: `show` inspects live status (e.g., `show version`, `show interfaces status`, `show ip interfaces`, `show lldp table`, `show vlan brief`), while `sudo config ...` updates `CONFIG_DB`. Some enterprise builds also provide a unified `sonic-cli` wrapper.
- **Direct Redis Access (`sonic-db-cli`)**: Reads or modifies keys directly (e.g., reading the system MAC from `DEVICE_METADATA|localhost` or setting fields that a specific image's `config` CLI does not expose, such as port-channel MTU or shared SVI `mac_addr`). Direct writes take effect in `CONFIG_DB` and are persisted on `config save`.
- **Routing Stack (`vtysh` inside `bgp`)**: In **`split-unified` mode**, BGP/EVPN configuration is maintained inside FRR separately from `CONFIG_DB`!

**[Verified Command Pattern — Persistence & Inspection]**
```bash
# Save running CONFIG_DB to /etc/sonic/config_db.json (runs sonic-cfggen -d --print-data)
sudo config save -y

# Read a CONFIG_DB attribute directly
sudo sonic-db-cli CONFIG_DB HGET 'DEVICE_METADATA|localhost' mac

# Inspect or push FRR BGP/EVPN config inside the bgp container (save separately with `write memory`)
sudo docker exec -i bgp vtysh
```

> **Operational Caveat**: Running `sudo config save -y` alone does **not** guarantee FRR routing changes are saved in `split-unified` deployments. Always run `write memory` inside `vtysh` after modifying BGP/EVPN configuration.

## 3. ONIE Bare-Metal Provisioning Flow

1. Switch boots into **ONIE** Rescue or Install mode (via serial console or out-of-band `mgmt` port).
2. Obtains a NOS installer `.bin` image either automatically (DHCP/HTTP/TFTP discovery) or manually after stopping discovery with `onie-nos-install <url>`.
3. Verifies checksum, platform compatibility, and system RAM, then partitions storage, installs the NOS (Cumulus Linux or SONiC), and reboots into the operational OS (keeping an `ONIE` entry in GRUB).

### ONIE GRUB Operating Modes

| Menu Item | Purpose | Typical Use |
| :--- | :--- | :--- |
| `ONIE: Install OS` | Default installer mode; runs auto-discovery until stopped | Execute `onie-nos-install <URL>` to flash SONiC or Cumulus. |
| `ONIE: Rescue` | Disables auto-installer and drops to a root shell | Inspect disks (`fdisk -l`), wipe partition tables, and troubleshoot boot issues. |
| `ONIE: Embed ONIE` | Writes a clean ONIE image onto the switch's system disk | Reinstall ONIE from a recovery USB after wiping the disk. |
| `ONIE: Uninstall OS` / `Update ONIE` | Removes the current NOS or upgrades ONIE itself | Decommissioning or bootloader maintenance. |

### Clean OS-Swap & Provisioning Caveats

When switching between different NOS families (e.g., Cumulus Linux ↔ SONiC) on bare-metal hardware, a **two-round recovery workflow** avoids leftover partition or bootloader conflicts:

1. **Round 1 — Wipe in `ONIE: Rescue`**: Boot from the ONIE recovery USB into `ONIE: Rescue`. Confirm the target system disk by **capacity and partition type** with `fdisk -l` (never guess by device letter such as `/dev/sda` vs `/dev/sdb`!). Rebuild a fresh GPT label (`parted <disk> mklabel gpt`), then **reboot immediately** because the kernel continues referencing old partition entries until restart.
2. **Round 2 — Rewrite with `ONIE: Embed ONIE`**: Boot from the recovery USB again and select `ONIE: Embed ONIE`. Wait without interrupting while ONIE writes itself back to the system disk and auto-reboots into the system disk's `ONIE: Install OS` menu.
3. **Install the Target NOS**: Stop auto-discovery (`onie-discovery-stop`—note newer ONIE builds emit a deprecation notice recommending `onie-stop`, which has the same effect), then run `onie-nos-install <HTTP_URL>`.

**[Illustrative — Replace `<HTTP_IMAGE_URL>` with Your Reachable Image Server]**
```bash
# Inside ONIE Install OS shell:
onie-stop   # or `onie-discovery-stop` on older ONIE releases
onie-nos-install http://<HTTP_IMAGE_URL>/sonic-installer.bin
```

**Lifecycle & Recovery Gotchas:**
- **Match Serial Baud Rate**: Recovery USB images often ship in separate `115200` and `9600` baud variants—verify which matches your switch console before booting.
- **Keep Rollback & Backup Ready**: Export existing switch configs, confirm serial console access and a matching rollback `.bin` image are reachable, and **never power off** during disk formatting or flashing.
- **Verify Hardware Identity Post-Install**: After first boot, check platform/ASIC recognition (`show version` / `show interfaces status` on SONiC, or `nv show platform` / `nv show interface` on Cumulus) and watch for first-login password-change prompts or active ZTP daemons in lab setups.

## 4. Cumulus Linux vs. SONiC Trade-Offs

| Aspect | NVIDIA Cumulus Linux 5.x | SONiC |
| :--- | :--- | :--- |
| **UX / CLI** | Unified declarative **NVUE** + REST API | `config_db.json` + container CLIs (`config`, `show`, `vtysh`, `sonic-db-cli`) |
| **Config Persistence** | Single unified configuration commit model | Split-unified common: `config save -y` (`CONFIG_DB`) + FRR `write memory` |
| **Vendor Support** | Commercial NVIDIA Spectrum integration & WJH/NetQ | Multi-vendor open ecosystem (Broadcom/NVIDIA/Marvell) |
| **Customization** | Opinionated, faster time-to-deploy | Highly modular/containerized for custom hyperscaler tooling |

## 5. Key Interview Questions

1. **What role does Redis play inside SONiC?**  
   It serves as the central state bus (`CONFIG_DB`, `APPL_DB`, `ASIC_DB`, `STATE_DB`, `COUNTERS_DB`) decoupling routing, orchestration, and ASIC programming containers.
2. **What is the purpose of ONIE?**  
   It acts as a standardized bare-metal installer environment on OCP switches, separating switch hardware procurement from NOS selection.
3. **Why might a SONiC BGP change disappear after a reboot even if you ran `sudo config save -y`?**  
   In `split-unified` mode, `config save -y` only persists `CONFIG_DB` to `/etc/sonic/config_db.json`; FRR routing configuration must be saved separately with `write memory` inside `vtysh`.
4. **How does `orchagent` interact with `syncd`?**  
   `orchagent` (in `swss`) reads desired state from `CONFIG_DB`/`APPL_DB` and writes SAI-abstracted objects to `ASIC_DB`; `syncd` consumes `ASIC_DB` and invokes the vendor ASIC SDK to program the switch hardware.

## 6. References

- **Open Compute Project (OCP) — ONIE & SAI Specifications**
- **SONiC Foundation Architecture Documentation**
