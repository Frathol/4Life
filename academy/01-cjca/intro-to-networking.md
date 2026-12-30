# Introduction to Networking — Engineering Reference

**Track:** HTB Academy — Junior Cybersecurity Analyst (CJCA)  
**Scope:** IPv4/IPv6 Addressing & Routing, Packet Forensics, Proxy Internals, Wireless (802.11), Enterprise L2 (VLAN/VXLAN/CDP/STP), VPN/IPsec, Key Exchange, Authentication Families & Applied Cryptography.  
**Related:** [Network Foundations](network-foundations.md) | [Networking Cheatsheet](../../cheatsheets/networking.md)

---

## 1. Addressing, Subnetting & Cross-Subnet Routing

### IPv4 CIDR Quick Reference (Last Octet `/24`–`/30`)

Given `/n`, host bits $h = 32 - n$, block size (_Magic Number_) $= 2^h$ (for `/24`–`/30`), usable hosts $= 2^h - 2$ (minus Network ID and Broadcast; `/31` point-to-point and `/32` single-host excepted).

| CIDR  | Subnet Mask       | Host Bits ($h$) | Block Size | Usable Hosts |
| :---- | :---------------- | :-------------: | :--------: | :----------: |
| `/24` | `255.255.255.0`   |        8        |    256     |     254      |
| `/25` | `255.255.255.128` |        7        |    128     |     126      |
| `/26` | `255.255.255.192` |        6        |     64     |      62      |
| `/27` | `255.255.255.224` |        5        |     32     |      30      |
| `/28` | `255.255.255.240` |        4        |     16     |      14      |
| `/29` | `255.255.255.248` |        3        |     8      |      6       |
| `/30` | `255.255.255.252` |        2        |     4      |      2       |

- **Special IPv4 Ranges:**
  - **RFC 1918 Private:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
  - **Loopback:** `127.0.0.0/8`
  - **APIPA / Link-Local:** `169.254.0.0/16` (`169.254.169.254` = Cloud IMDS, prime SSRF target)
  - **CGNAT:** `100.64.0.0/10` (ISP NAT & VPN overlays such as Tailscale)

### IPv6 Essentials (128-bit, 8 Hextets)

- **Compression Rules:** (1) Strip leading zeros per hextet (`0db8` → `db8`; `0000` → `0`); (2) Collapse **one** longest consecutive run of `0` hextets into `::`.
- **Core Prefixes:** `::1/128` (Loopback), `fe80::/10` (Link-Local, non-routable), `fc00::/7` / `fd00::/8` (Unique Local / Private), `2000::/3` (Global Unicast / Public), `ff00::/8` (Multicast — replaces IPv4 broadcast).
- **NDP & SLAAC:** Neighbor Discovery Protocol (over ICMPv6) replaces ARP; hosts self-configure addresses via Router Advertisements (SLAAC).

> **SOC / Red Team Lens:** IPv6 is enabled by default on modern OSes but frequently unmonitored in IPv4-only firewall/SIEM policies. Attackers exploit this blind spot (e.g., **MITM6**) via rogue DHCPv6/RA replies to hijack internal DNS.

### Cross-Subnet Packet Law

When routing outside the local subnet, the sender performs ARP for the **Default Gateway's MAC**, never the final destination's MAC. Across hops: **Layer 3 IP stays constant** (barring NAT), **Layer 2 MAC is rewritten at every hop**, and **TTL decrements by 1** per router.

---

## 2. Packet Internals, Forensics & Spoofing

### IPv4 Header Forensic Fields

- **Fragmentation & Host Attribution (`IP ID`, `Flags`, `Fragment Offset`):** `IP ID` is a 16-bit counter (`0–65535`). On OSes using a global incrementing IP ID, continuous IDs across _different source IPs_ (e.g., `10.129.1.100` `id 1337–1339` followed by `10.129.2.200` `id 1340–1342`) indicate a **single multi-homed host**—also the basis for Nmap Idle Scans (`-sI`).
- **IP Record-Route (`ping -c 1 -R <IP>`):** Uses the IP `Options` field (max 9 hops) to record outbound and return router IPs in a single ICMP exchange, exposing asymmetric routing when not filtered.

### Traceroute Mechanics (TCP vs. UDP)

Both modes increment `TTL = 1, 2, 3...` and collect **`ICMP Time-Exceeded`** from intermediate routers. Only the **termination signal** at the destination differs:

| Mode                                | Probe Sent                 | Final Destination Stop Signal                       |
| :---------------------------------- | :------------------------- | :-------------------------------------------------- |
| **TCP Traceroute**                  | `TCP SYN`                  | `TCP SYN/ACK` (open) or `TCP RST` (closed)          |
| **UDP Traceroute** _(Unix default)_ | `UDP Datagram` (high port) | `ICMP Destination Unreachable` + `Port Unreachable` |

### Blind Spoofing & ISN Prediction

An attacker forges the source IP/port of a trusted host without ever seeing the target's `SYN/ACK` reply (routed to the real trusted IP). Completing the 3-way handshake requires blindly guessing **`ACK = Target ISN + 1`**. Modern kernels randomize Initial Sequence Numbers (ISN) cryptographically to defeat blind session hijacking and TCP reset injection.

---

## 3. Proxies Inside-Out vs. VPNs

![Proxy vs VPN Mechanics](assets/intro-net-proxy-vs-vpn.png)

### Dual-Socket Termination

Unlike routers or NAT (which forward/rewrite a single TCP stream), a **Proxy** is a user-space daemon that **terminates TCP Leg #1 (`FD 4`)** and **originates a new TCP Leg #2 (`FD 5`)**. The target sees the Proxy's IP as the source, and the Proxy gains full memory-level visibility into the stream.

### Protocol Wire Mechanics

- **HTTP Explicit Proxy:** Client sends **absolute-form** requests (`GET http://example.com/path HTTP/1.1`) instead of origin-form (`GET /path`).
- **HTTPS Tunneling (`HTTP CONNECT`):** Client sends `CONNECT example.com:443 HTTP/1.1` → Proxy opens Leg #2 and replies `200 Connection Established` → Proxy acts as a blind byte relay for TLS. Proxy sees only domain:port, not URL path or cookies.
- **Corporate TLS Inspection (_SSL-Bump_):** Splits `CONNECT` into two TLS sessions using a pre-installed Corporate Root CA to mint on-the-fly certificates for DLP/AV inspection (breaks apps enforcing _Certificate Pinning_).
- **SOCKS5 (Layer 5, Protocol-Agnostic — RFC 1928):** Supports `CMD`: `0x01` (CONNECT), `0x02` (BIND), `0x03` (UDP ASSOCIATE) across any TCP/UDP protocol. Critical `ATYP` distinction:
  - `0x01` (IPv4): Client resolves DNS locally (**DNS leak risk**, `curl --socks5`).
  - `0x03` (Domain): Proxy resolves DNS remotely (**safe for internal pivoting**, `curl --socks5-hostname`).
- **Transparent Proxy:** Uses kernel `REDIRECT`/`DNAT`/`TPROXY` without client config; retrieves original destination via `getsockopt(..., SO_ORIGINAL_DST, ...)` or HTTP `Host` / TLS `SNI`.
- **Reverse Proxy (`Nginx`, `HAProxy`):** Handles SNI virtual hosting, TLS termination / re-encryption / passthrough, load balancing, connection pooling, and injects `X-Forwarded-For`, `X-Real-IP`, `X-Forwarded-Proto`.

### Anonymity Tiers, `proxychains` Internals & Security Risks

- **Anonymity by Headers:** **Transparent** sends `Via` + real client IP (`XFF`); **Anonymous** sends `Via` without real IP; **Elite** strips both.
- **How `proxychains` Works:** Uses Linux **`LD_PRELOAD`** (`libproxychains4.so`) to hook `libc` `connect()` and `getaddrinfo()`. **Limitations:** Fails on statically linked binaries (e.g., Go tools invoking direct syscalls) and raw sockets/ICMP (`nmap` requires `-sT -Pn`).

> **SOC / Red Team Lens:**
>
> - **Common Proxy Bugs:** `X-Forwarded-For: 127.0.0.1` spoofing (bypassing IP allowlists), Open Proxy → SSRF (`127.0.0.1`, `169.254.169.254`), HTTP Request Smuggling (`CL.TE`/`TE.CL`), and internal Windows **WPAD** (`wpad.dat`) poisoning via LLMNR/NBNS.
> - **Detection:** Hunt Squid/Zscaler logs for periodic C2 beaconing, `CONNECT` to raw IPs without domains, and high `bytes_sent/bytes_received` ratios; watch endpoint `ss`/`Sysmon ID 3` for `ssh`/`chisel` fanning out across internal ports `445`/`3389`.

---

## 4. Enterprise Layer 2 & Wireless (802.11) Security

### Wireless (IEEE 802.11) Core Concepts

- **Association Request Fields:** Client MAC, SSID, supported data rates, channels, and security protocols.
- **WEP's 3 Fatal Flaws:** (1) Weak **RC4** cipher + tiny **24-bit IV** (IV collisions/brute-force in minutes; WEP-40/64 = 24+40 bit, WEP-104 = 24+80 bit in HTB table); (2) Challenge-response keystream leakage; (3) **CRC checksum calculated on plaintext** before encryption, allowing single-packet decryption without the key.
- **EAP Security Ladder:** **LEAP** (Cisco legacy, RC4, unencrypted MSCHAPv2 hash — _broken_) → **PEAP** (server certificate + AES/3DES TLS tunnel protecting MSCHAPv2) → **EAP-TLS** (mutual PKI certificates — _gold standard_). **TACACS+** encrypts entire AAA authentication packets for network device management.
- **Disassociation Attack:** Spoofed unencrypted management frames forcibly kick clients off a WAP for DoS or to force reconnection (capturing handshakes / luring to Evil Twin).
- **Hardening Reality:** **WPA2/WPA3 (AES)** and **EAP-TLS** are real controls; _Hidden SSID_ (leaks in probe/auth frames) and _MAC Filtering_ (trivially spoofed via `macchanger`) are cosmetic layers only.

### Cisco IOS, VLANs, VXLAN & Passive L2 Recon

- **Cisco IOS Fingerprinting & Passwords:** Telnet/SSH banner displays `User Access Verification`. Privilege hierarchy: `User` → `Enable Password` (weak) vs. **`Enable Secret`** (encrypted/hashed).
- **VLAN ID Architecture (12-bit VID = 4096 values):**
  - `0` & `4095`: Reserved.
  - `1`: Default VLAN (cannot delete).
  - `2–1001`: Normal-range (stored in `vlan.dat`).
  - `1002–1005`: Reserved (Token Ring / FDDI).
  - `1006–4094`: Extended-range (not stored in `vlan.dat`).
- **Trunking Protocols:** **ISL** (Cisco proprietary, 26B header + 4B trailer, _deprecated_) vs. **IEEE 802.1Q** (standard, inserts 4-byte tag: `TPID = 0x8100` + 16-bit `TCI` containing `PCP`, `DEI`, and 12-bit `VID` → **4094 usable VLANs**).
- **Static vs. Dynamic VLANs:** Static port binding is secure; Dynamic (VMPS MAC lookup) is vulnerable to MAC spoofing.
- **Two VLAN Hopping Attacks (Tools: `Yersinia`, `Scapy`):**
  1. **Switch Spoofing:** Abuses default-enabled **DTP** (_Dynamic Trunking Protocol_) by spoofing a switch to negotiate a trunk link.
  2. **Double-Tagging:** Requires attacker to sit on the trunk's **Native VLAN**. Switch 1 strips the outer native tag and forwards the frame with the inner target VLAN tag intact to Switch 2 (one-way injection).
- **VXLAN (RFC 7348):** Solves the 4094-VLAN ceiling and STP link-blocking bottleneck in cloud data centers by running an **L2 overlay over L3** using a **24-bit VNI** (**~16 million segments**).
- **Passive L2 Reconnaissance:**
  - **CDP (Cisco Discovery Protocol):** Broadcasts hostname (`Device-ID`), IPv4, `Port-ID`, platform, and exact Cisco IOS version—disable on edge access ports.
  - **STP (802.1D / 802.1w RSTP):** Prevents switching loops; reveals `root-id`, `bridge-id`, MACs, and timers (protect with BPDU Guard / Root Guard).

---

## 5. VPNs, IPsec & Key Exchange Mechanisms

### IPsec Architecture (Layer 3)

| Component                                  | Wire Identifier      | Function & Notes                                                                               |
| :----------------------------------------- | :------------------- | :--------------------------------------------------------------------------------------------- |
| **IKE** (v1 / v2)                          | `UDP/500`            | Negotiates shared keys (DH/ECDH) and security parameters before tunnel data flows.             |
| **AH** (_Authentication Header_)           | **IP Protocol `51`** | Integrity & authenticity **only (NO encryption)**. Breaks across NAT.                          |
| **ESP** (_Encapsulating Security Payload_) | **IP Protocol `50`** | **Encryption** + optional authentication.                                                      |
| **ESP NAT-T** (_NAT Traversal_)            | `UDP/4500`           | Wraps ESP inside UDP so PAT/NAT routers have L4 ports to map sessions.                         |
| **PPTP** _(Deprecated 2012)_               | `TCP/1723`           | Broken due to **MS-CHAPv2** relying on crackable **DES**; replace with IPsec/IKEv2 or OpenVPN. |

- **Transport Mode vs. Tunnel Mode:**
  - **Transport Mode (Host-to-Host):** Encrypts payload only; original IP header stays visible.
  - **Tunnel Mode (VPN Gateway / Site-to-Site):** Encrypts the **entire original IP packet (including internal IP header)** and wraps it inside a new outer IP header.

```text
Transport: [ Orig IP ] [ ESP ] [ === ENCRYPTED: TCP/UDP + Payload === ]
Tunnel:    [ New IP  ] [ ESP ] [ === ENCRYPTED: Orig IP + TCP/UDP + Payload === ]
```

### Key Exchange & Digital Signatures

| Algorithm | Primary Role                       | Math Basis                | Security & Operational Notes                                                                 |
| :-------- | :--------------------------------- | :------------------------ | :------------------------------------------------------------------------------------------- |
| **DH**    | Key Exchange                       | Discrete Logarithm        | Vulnerable to **MITM** without authentication; heavier than ECDH.                            |
| **ECDH**  | Key Exchange                       | Elliptic Curve (ECC)      | Faster, smaller keys; provides **Forward Secrecy** (past traffic safe if private key leaks). |
| **RSA**   | Encryption, Key Exchange & Signing | Large Prime Factorization | Broadly used (TLS, Kerberos **PKINIT**, docs); heavier CPU cost than ECC.                    |
| **ECDSA** | Digital Signatures (Auth only)     | Elliptic Curve (ECC)      | Fast, compact signatures verifying peer identity during key exchange.                        |

- **IKE Main Mode vs. Aggressive Mode:**
  - **Main Mode (Default):** 3 phases, provides **identity protection**.
  - **Aggressive Mode:** 2 phases (faster), **no identity protection**.
  - > **SOC / Red Team Lens:** **IKE Aggressive Mode + Pre-Shared Key (PSK)** exposes the PSK authentication hash to unauthenticated probes (`ike-scan -A` on `UDP/500`), enabling offline brute-force cracking. Always share PSKs _out-of-band_ and enforce Main Mode / IKEv2 with certificates.

---

## 6. Authentication Families & Applied Cryptography

### Authentication Protocols Grouped by Domain

- **Network Access:** `PAP` (_cleartext password_ — never use), `CHAP` (3-way challenge-response handshake), `EAP` (extensible framework: `LEAP` < `PEAP` < `EAP-TLS`).
- **Web & Enterprise Identity:** `SSO` (single login across apps), `SAML` (**XML**-based Enterprise SSO standard), `OpenID` (**Authentication** — _who you are_), `OAuth` (**Authorization** — delegated access _without sharing passwords_).
- **Domain & Zero-Knowledge:** `Kerberos` (Active Directory **KDC + cryptographic tickets**), `SRP` (password auth resilient to eavesdropping & MITM).
- **Encrypted Transport & Trust:** `PKI` (public/private keys + CAs), `SSL` → `TLS` (modern successor), `HTTPS`, `SSH`.
- **Strong Verification:** `MFA` / `2FA` (combining distinct factors: _know / have / are_), `FIDO` (phishing-resistant public-key passkeys/hardware tokens).

### Symmetric vs. Asymmetric & Block Cipher Evolution

Modern protocols use **Hybrid Cryptography**: **Asymmetric** (RSA, ECC, PGP — public key encrypts, private key decrypts) solves key distribution & authentication, then hands off bulk data encryption to fast **Symmetric** ciphers (shared secret key).

- **DES:** 64-bit blocks; 64-bit key minus 8-bit checksum = **56-bit effective key** (_broken_).
- **3DES:** Three rounds (**Encrypt → Decrypt → Encrypt**); legacy transition, slow, still bounded by 64-bit blocks.
- **AES (Current Standard):** **128 / 192 / 256-bit** keys on 128-bit blocks; parallelizable & fast (used in 802.11i, IPsec, SSH, VoIP, PGP, OpenSSL).

### Block Cipher Modes

| Mode                              | Mechanics                                               | Primary Use Cases                               | Security Verdict                                                            |
| :-------------------------------- | :------------------------------------------------------ | :---------------------------------------------- | :-------------------------------------------------------------------------- |
| **ECB** (_Electronic Code Book_)  | Encrypts identical blocks identically in isolation.     | None (legacy/buggy web apps).                   | **Insecure** — leaks plaintext statistical patterns (block-shuffling risk). |
| **CBC** (_Cipher Block Chaining_) | XORs each block with previous ciphertext block (+ IV).  | Disk encryption (VeraCrypt), email, legacy TLS. | **Legacy** — lacks built-in integrity (padding oracle risk in web/TLS).     |
| **CFB** (_Cipher Feedback_)       | Converts block cipher into real-time stream.            | PKCS, BitLocker, data in transit.               | Acceptable where stream feedback is needed.                                 |
| **OFB** (_Output Feedback_)       | Independent keystream generation for real-time streams. | PKCS, SSH.                                      | Cleaner stream generation than CFB.                                         |
| **CTR** (_Counter_)               | Encrypts incrementing counter into parallel keystream.  | IPsec, BitLocker, high-speed streams.           | Fast & parallel; requires separate MAC for integrity.                       |
| **GCM** (_Galois/Counter_)        | CTR + built-in cryptographic authentication (**AEAD**). | WiFi, VPNs, TLS 1.3.                            | **Gold Standard** — guarantees **Confidentiality + Integrity** together.    |

## NetExec (`nxc`), Hydra, Metasploit & RDP

```bash
# SMB dialect, signing check, & share enumeration (Guest / NULL)
nxc smb <TARGET_IP> -u guest -p '' --shares
nxc smb <TARGET_IP> -u '' -p '' --shares

# Authenticated SMB spider & non-interactive file download
nxc smb <TARGET_IP> -u <USER> -p '<PASS>' --spider <SHARE> --pattern .
nxc smb <TARGET_IP> -u <USER> -p '<PASS>' --share <SHARE> --get-file <REMOTE> <LOCAL>

# Targeted credential validation on RDP (avoid high concurrency)
nxc rdp <TARGET_IP> -u <USER> -p '<PASS>'
hydra -l <USER> -p '<PASS>' -t 1 rdp://<TARGET_IP>

# FreeRDP v3 session (Arch Linux)
xfreerdp3 /u:<USER> /p:'<PASS>' /v:<TARGET_IP> /cert:ignore /w:1366 /h:768

# Metasploit quick workflow & callback verification
msfconsole -q
# inside msf6: search <service> -> info <id> -> use <id> -> options -> set RHOSTS / LHOST tun0 -> set WfsDelay 20 -> run
sudo tcpdump -i tun0 -n port 4444

