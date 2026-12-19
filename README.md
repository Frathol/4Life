# 4Life

![Host](https://img.shields.io/badge/Host-Arch%20Linux-1E293B?style=flat-square&logo=archlinux&logoColor=white)
![Hypervisor](https://img.shields.io/badge/Lab-VirtualBox%20Host--Only-1E293B?style=flat-square&logo=virtualbox&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-NetSec%20%7C%20Detection%20%7C%20Systems-0F766E?style=flat-square)

Personal systems, networking, and security engineering repository. Contains an isolated VirtualBox attack/defense homelab, protocol architecture diagrams, host/network telemetry analysis, and CLI references.

---

## Homelab Architecture

All simulations run on an isolated `192.168.56.0/24` Host-Only segment (`vboxnet0`) with toggleable NAT egress for package updates and cold-snapshot baselines for reproducible teardown.

![Homelab Baseline Topology](labs/homelab/assets/homelab-baseline-topology.png)

### Asset Inventory (`192.168.56.0/24`)

| Node | Role | OS | Static IP | Exposed Services | Telemetry & Controls |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Arch Host** | Attacker / Analyst | Arch Linux | `192.168.56.1` | — | `nmap`, `ncat`, `tcpdump`, Wireshark, `xfreerdp3` |
| **`dmz-web-01`** | Linux DMZ Target | Ubuntu Server | `192.168.56.10` | `21` (vsftpd), `22` (SSH), `80` (Nginx) | `ufw`, `auditd`, `rsyslog`, `tcpdump` |
| **`win-client-01`** | Windows Endpoint | Win10 Ent LTSC | `192.168.56.20` | `135` (RPC), `445` (SMB), `3389` (RDP) | **Sysmon** (`SwiftOnSecurity`), Event Logs |
| **`soc-siem-01`** | Central SIEM *(Next)* | Ubuntu Server | `192.168.56.99` | Reserved | Wazuh / Elastic log ingestion & correlation |

> Full provisioning steps, Netplan/PowerShell configs, and snapshot policy: **[`00-lab-baseline-setup.md`](labs/homelab/00-lab-baseline-setup.md)**

---

## Lab Simulations & Telemetry

| ID | Lab / Scenario | Focus & MITRE ATT&CK | Artifacts Analyzed | Status |
| :--- | :--- | :--- | :--- | :--- |
| `00` | [Isolated VirtualBox Lab Baseline](labs/homelab/00-lab-baseline-setup.md) | Dual-adapter isolation, Golden Image cloning, baseline hardening | Netplan, `ss`, `nmap -sV`, Sysmon service | Done |
| `01` | [Netcat Internals, Raw Protocols & Telemetry](labs/homelab/01-netcat-internals-and-telemetry.md) | `T1046` (Port Scan), `T1048.003` (Cleartext Exfil), `T1059.004` (Unix Shell) | 3 PCAPs (`vsftpd`/`OpenSSH`/`exfil`/`shell`), `UFW BLOCK`, Sysmon ID `3` | Done |

---

## Engineering Notes & Diagrams

Structured technical references and PlantUML architecture diagrams mapped to the **HTB Academy — Junior Cybersecurity Analyst (CJCA)** track.

| Module | Core Topics & Architecture Visuals | Status |
| :--- | :--- | :--- |
| [Linux Fundamentals](academy/01-cjca/linux-fundamentals.md) | Filesystem hierarchy, permissions, process/service management, CLI pipelines | Done |
| [Windows Fundamentals](academy/01-cjca/windows-fundamentals.md) | Registry hives, UAC, SIDs, WMI/CIM, services, SMB shares | Done |
| [Network Foundations](academy/01-cjca/network-foundations.md) | Encapsulation, BitTorrent P2P, 802.11 RF security, `pf`/DMZ/Suricata, NAT, raw FTP/HTTP *(4 PlantUML diagrams)* | Done |
| [Introduction to Networking](academy/01-cjca/intro-to-networking.md) | CIDR/IPv6, Packet/IP-ID forensics, Proxy dual-socket internals, 802.11, VLAN/VXLAN, IPsec/IKE, Auth & Crypto *(PlantUML diagram)* | Done |
| [Introduction to Bash Scripting](academy/01-cjca/intro-to-bash-scripting.md) | Shebang/subshell, exit codes, quoting & IFS, comparison operators, loops, FD redirection (`2>&1`), `tee`, and debugging (`-x`, `-n`, `set -euo pipefail`) | Done |
| [Web Requests](cheatsheets/curl-http.md) | HTTP/HTTPS & L7 separation, DNS hierarchy/records, TLS handshake & PKI trust chain, headers, Basic/Cookie/JWT auth, CRUD APIs (`curl`, `jq`, `dig`, `openssl`) | Done |
| [Introduction to Web Applications](academy/01-cjca/intro-to-web-applications.md) | Three-Tier & microservices architecture, Front-End vs. Back-End, OWASP Top 10, HTMLi/XSS/CSRF, Web Servers & HTTP codes, SOAP/REST APIs, SQLi/CMDi/File Upload, CVE/Exploit/Payload lifecycle | Done |
| [Introduction to Penetration Testing](academy/01-cjca/intro-to-penetration-testing.md) | Compliance/GRC, ethics, legal prerequisites (`MSA`/`SoW`/`RoE`/`NDA`), `PTES`/`NIST`/`OWASP`/`MITRE ATT&CK`, Cloud/Mobile/RE testing, remediation lifecycle | Done |
| Pentest in a Nutshell | End-to-end practical pentest walkthrough, recon, enumeration, exploitation, post-exploitation, reporting | In Progress |
| Network Enumeration with Nmap | Host discovery, SYN/UDP scanning, NSE scripting, firewall/IDS evasion | Queued |

## CLI Field Cheatsheets

| Reference | Scope |
| :--- | :--- |
| [`cheatsheets/linux.md`](cheatsheets/linux.md) | Systemd, permissions, process/socket triage, log grep pipelines |
| [`cheatsheets/windows.md`](cheatsheets/windows.md) | PowerShell, CMD, Registry queries, Event Log & Sysmon inspection |
| [`cheatsheets/networking.md`](cheatsheets/networking.md) | `ip`, `ss`, `nmap`, `tcpdump`, `nc` raw protocol interaction, `curl` |
| [Bash Scripting](cheatsheets/bash.md) | Safe quoting, `${#var}` & slicing, `while IFS= read -r`, FD redirection, `sudo tee`, and tracing flags | Active |

---

## Repository Structure

```text
4Life/
├── academy/01-cjca/        # Technical notes & PlantUML architecture diagrams
├── cheatsheets/            # Concise OS & networking CLI references
└── labs/homelab/           # Baseline configs, topology diagrams & attack/defense write-ups
```

## Technical Stack

* **OS & Systems:** Arch Linux, Ubuntu Server (Netplan, `systemd`, `auditd`, `ufw`), Windows 10 LTSC (PowerShell, Registry, Sysmon)
* **Networking:** TCP/IP, VLANs, DHCP/DNS/NAT troubleshooting, stateful firewalls (`pf`/`ufw`), IDS/IPS (`Suricata`)
* **Tooling:** VirtualBox, `nmap`, `nc`/`ncat`, `tcpdump`, Wireshark, `curl`, PlantUML, Git

---

<sub>All lab tests run strictly inside isolated local environments. HTB Academy notes cover underlying protocols, architecture, and defensive takeaways only—no active assessment flags or live machine spoilers are published.</sub>
