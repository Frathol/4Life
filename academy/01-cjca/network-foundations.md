# Network Foundations

**Source:** HTB Academy (CJCA Path)  
**Focus:** Encapsulation & addressing, P2P architecture (BitTorrent), 802.11 wireless RF security, perimeter defense (Firewall/DMZ/IDS-IPS), NAT/Loopback, and raw protocol interaction (FTP/HTTP).

## 1. Encapsulation, Addressing & Transport
* **Layer-by-Layer Identity:** Layer 2 (`MAC`) is rewritten at every router hop within each broadcast domain; Layer 3 (`IP`) persists end-to-end (unless translated by NAT); Layer 4 (`Port`: Well-Known `0–1023`, Registered `1024–49151`, Ephemeral `49152–65535`) maps traffic to OS processes.
* **TCP vs. UDP vs. uTP:**
  * **TCP:** Connection-oriented (`SYN` → `SYN-ACK` → `ACK`), loss-based congestion control; guarantees order and reliability.
  * **UDP:** Connectionless, low-overhead best-effort delivery (DNS, DHCP, VoIP, DHT).
  * **uTP (BitTorrent BEP 29):** Reliable transport built over UDP using delay-based congestion control (**LEDBAT**) to avoid router bufferbloat and simplify NAT traversal.

## 2. Peer-to-Peer Architecture (BitTorrent)
BitTorrent separates **Control Plane** (peer discovery via Hybrid Tracker or trackerless **Kademlia DHT** using 160-bit bitwise XOR routing $d(A,B) = A \oplus B$) from **Data Plane** (parallel block transfers across the swarm).
* **Chunking & Integrity:** Files are split into uniform power-of-two **Pieces** (enabling $O(1)$ disk offset calculation and compact `Bitfield` maps) and transmitted in **16 KB Blocks** addressed via explicit `REQUEST(index, begin, length)` coordinates. Integrity is verified per piece via SHA-1 (v1) or per 16 KB block via Merkle SHA-256 trees (v2).
* **Swarm Scheduling:** Combines **Rarest-First** piece selection (prevents swarm death if the Initial Seeder disconnects) with **Tit-for-Tat** choking/unchoking and periodic Optimistic Unchoke.

![BitTorrent P2P Architecture](assets/bittorrent-architecture.png)

![BitTorrent End-to-End Workflow](assets/bittorrent-workflow.png)

## 3. Wireless Networks (IEEE 802.11) & RF Fundamentals
* **Spectrum Trade-offs ($c = \lambda f$):**
  * **2.4 GHz:** Longest range/wall penetration, heavily congested; only **Channels 1, 6, and 11** are non-overlapping (20 MHz width). Adjacent-Channel Interference (ACI) degrades performance more severely than Co-Channel Interference (CCI).
  * **5 GHz / 6 GHz:** Wide spectrum supporting 40/80/160/320 MHz channel bonding, shorter range; 5 GHz includes radar-shared **DFS** channels.
* **Air Medium Access:** Half-duplex shared medium governed by **CSMA/CA** (with optional `RTS/CTS` to mitigate Hidden Node collisions). Signal quality is evaluated via **dBm** (ideal floor around `-65 dBm`) and **SNR**.
* **Security Standards:** WEP/WPA are broken. **WPA2-PSK** is vulnerable to offline 4-Way Handshake/PMKID cracking and unencrypted `Deauth` floods unless **802.11w (PMF)** is enforced. Enterprise deployments use **802.1X + RADIUS** (unique per-session keys) and **WPA3** (SAE Dragonfly + mandatory PMF).

![Wireless 802.11 RF Security Architecture](assets/wireless-rf-security.png)

## 4. Network Security: Firewall, DMZ & IDS/IPS
* **Stateless vs. Stateful:** Stateless firewalls evaluate headers per packet without session memory (fast, used in core ACLs/NACLs). Stateful firewalls (`pf`, `nftables`) maintain a **State Table** to auto-allow legitimate return traffic, evaluated top-down (*first-match wins*) ending in an **Implicit Deny**.
* **DMZ (Screened Subnet):** Isolates public-facing services (Web/WAF) between WAN and LAN. Enforces strict `DMZ → LAN: DENY` and **Egress Filtering** to contain blast radius and block reverse shells/C2 callbacks.
* **Suricata (IDS vs. IPS):** Multi-threaded L7 Deep Packet Inspection engine producing structured **`eve.json`** telemetry for SIEM ingestion. Runs **Inline (IPS)** at the perimeter to actively `DROP` matched signatures, or **Out-of-Band (IDS)** via switch SPAN ports for zero-latency East-West monitoring.

![Defense-in-Depth DMZ pfSense Suricata Architecture](assets/dmz-pfsense-suricata.png)

## 5. NAT, Port Forwarding & Loopback
* **PAT (NAT Overload):** Translates multiple private RFC 1918 hosts behind one public IP using unique ephemeral source ports tracked in the NAT table. **NAT is not a security boundary/firewall.**
* **Port Forwarding (DNAT):** Maps static inbound traffic on `WAN_IP:Port` to `Internal_IP:Port`.
* **Loopback (`127.0.0.0/8`, `::1`):** Kernel-internal interface used to keep sensitive services (databases, VNC backends) unreachable from external NICs. **NAT Loopback (Hairpin NAT)** allows internal LAN hosts to reach an internal service via its public IP by applying both DNAT and SNAT.

## 6. Hands-On Lab Takeaways (Skills Assessment)
* **Interface & Route Verification:** Verified Pwnbox topology separating `lo` (`127.0.0.1`, local `Xtigervnc:5901`), public `ens3`, and VPN lab tunnel `tun0` via `ifconfig -a`, `netstat -tulnp4`, and `ip route get <target>`.
* **Raw FTP (`nc`):** Interacted manually with FTP's dual-channel design (Control on TCP `21`, ephemeral Data channel via `PASV` port formula $p_1 \times 256 + p_2$) using explicit CRLF (`\r\n`) line endings to enumerate (`LIST`) and retrieve (`RETR`) target notes.
* **HTTP Header Filtering Bypass:** Bypassed IIS `User-Agent` access restriction via raw `nc` and `curl -A` — demonstrating why client-controlled HTTP headers cannot be trusted as an authentication control.

## Blue Team / SOC Takeaways
* **P2P & Botnet Triage:** Watch firewall/NetFlow logs for internal hosts opening high fan-out connections to global public IPs over ephemeral ports combined with sustained UDP DHT bursts.
* **NAT Attribution:** Correlate **Timestamp + Public IP + Ephemeral Source Port** against firewall NAT translation logs to trace external abuse alerts back to a specific internal host behind PAT.
* **Wireless & Perimeter Correlation:** Pair WIDS alerts (rogue BSSIDs, `Deauth` floods) with RADIUS auth failures (e.g., NPS `Event ID 6273`), and correlate firewall `DENY` logs with Suricata `eve.json` alerts to detect internal scanning and C2 traffic masquerading over port `443`.