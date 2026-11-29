# Homelab Baseline Architecture & Setup

**Environment:** Arch Linux Host + VirtualBox Hypervisor  
**Network Design:** Isolated Dual-Adapter (`vboxnet0` Static Host-Only + Toggleable NAT)  
**Purpose:** Reproducible local attack/defense lab for network reconnaissance, raw protocol testing, firewall rule validation, and host/network telemetry analysis.

## 1. Architecture Overview

![Homelab Baseline Topology](assets/homelab-baseline-topology.png)

### Why Dual-Adapter (Host-Only + NAT) Instead of Bridged?
* **Zero External Exposure (Safety):** Deliberately exposed or misconfigured lab services (`vsftpd`, `nginx`, `SMB`, `RDP`) never touch the physical Wi-Fi or campus LAN.
* **Deterministic Addressing:** Static IPv4 assignments on `192.168.56.0/24` ensure consistent targets, firewall rules, and SIEM log attribution across reboots.
* **Air-Gap Toggle:** Adapter 2 (`NAT`) handles default routing for package updates (`apt`, Sysinternals) and can be disconnected (*Cable Connected: Off*) during live attack simulations without disrupting Host ↔ VM communication on `vboxnet0`.
* **Golden Image Workflow:** All Linux servers are cloned from an untouched `template` VM with newly generated MAC addresses, and each configured node is locked with a cold baseline snapshot for rapid teardown/restore.

---

## 2. Asset & Network Inventory (`192.168.56.0/24`)

| Hostname | Role | OS / Build | Static IP (`vboxnet0`) | Primary Services / Ports | Defensive Telemetry | Baseline Snapshot |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Arch Host** | Attacker & Analyst | Arch Linux | `192.168.56.1/24` | Client (`nmap`, `nc`, `curl`, `ssh`, `xfreerdp3`) | `wireshark`, `tcpdump` | N/A (Host) |
| **`dmz-web-01`** | Linux DMZ Target | Ubuntu Server | `192.168.56.10/24` | `21/TCP` (`vsftpd`), `22/TCP` (`sshd`), `80/TCP` (`nginx`) | `ufw`, `auditd`, `rsyslog`, `tcpdump` | `01-baseline-clean` |
| **`win-client-01`** | Windows Endpoint | Win10 Ent LTSC Eval | `192.168.56.20/24` | `135/TCP` (RPC), `139/445/TCP` (SMB), `3389/TCP` (RDP) | **Sysmon** (`SwiftOnSecurity`) + Event Logs | `01-win-baseline` |
| **`soc-siem-01`** | SIEM *(Planned)* | Ubuntu Server | `192.168.56.99/24` | Reserved for Wazuh / Elastic stack | Central log & alert correlation | *Pending* |

---

## 3. Node Configuration Summary

### A. Linux Target (`dmz-web-01`)
* **Provisioning:** Cloned from `template` Golden Image with new MAC addresses; renamed via `hostnamectl` and `/etc/hosts`.
* **Identity Hardening:** Created dedicated `sysadmin` sudoer account and locked default `ubuntu` account (`passwd -l ubuntu`).
* **Networking (Netplan):** Static `192.168.56.10/24` on `enp0s3` (intentionally **no default gateway** to avoid routing conflicts) and DHCP on `enp0s8` (`NAT`), with `optional: true` and `systemd-networkd-wait-online.service` masked for fast boot even in air-gap mode.
* **Installed Stack:** `openssh-server`, `nginx`, `vsftpd`, `ufw`, `tcpdump`, `auditd`, `rsyslog`, `neovim`, `tmux`, `jq`, `ripgrep`.

### B. Windows Endpoint (`win-client-01`)
* **Provisioning:** Clean offline OOBE installation of **Windows 10 Enterprise LTSC Evaluation** (no bloatware, minimal background log noise) using local account `labuser` + VirtualBox Guest Additions.
* **Networking:** Static `192.168.56.20/24` on Host-Only adapter (`Private` network profile, no gateway) + toggleable NAT adapter for outbound updates.
* **Enabled Access & Telemetry:** Enabled RDP (`3389/TCP`) and inbound ICMPv4 for reachability checks; installed **Sysmon64** with the `SwiftOnSecurity` XML baseline configuration to capture process creation (`Event ID 1`), network connections (`Event ID 3`), and registry/file modifications.

---

## 4. Baseline Verification

Connectivity and exposed baseline attack surface verified from the Arch Linux host (`192.168.56.1`) prior to taking cold snapshots:

```bash
# 1. Verify reachability across isolated Host-Only segment
ping -c 2 192.168.56.10
ping -c 2 192.168.56.20

# 2. Baseline service fingerprint on dmz-web-01
nmap -sV -p 21,22,80 192.168.56.10

# 3. Baseline service fingerprint on win-client-01
nmap -sV -p 135,139,445,3389 192.168.56.20
```

> **Tip:** Paste a clean snippet of your actual `nmap` output right here (or embed `assets/verify-sysmon-running.png`) as proof of baseline readiness.

## 5. Snapshot & Teardown Policy
1. Always power off VMs cleanly (`sudo poweroff` / `Stop-Computer`) before taking **cold snapshots**.
2. Before starting any new simulation, verify both nodes sit at `01-baseline-clean` and `01-win-baseline`.
3. After capturing logs/PCAPs and documenting findings, revert to baseline to prevent configuration drift between experiments.