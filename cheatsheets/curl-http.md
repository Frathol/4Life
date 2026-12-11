# cURL, HTTP & Web Requests Reference

- **Track:** HTB Academy — Junior Cybersecurity Analyst (CJCA)
- **Module:** Web Requests (Completed)
- **Scope:** HTTP/HTTPS internals, DNS resolution, PKI/TLS trust chain, Headers, Auth, CRUD APIs, and CLI workflows (`curl`, `jq`, `dig`, `openssl`).

---

## 1. Core cURL Flags

| Flag | Function | Notes |
| :--- | :--- | :--- |
| `-I` | Send `HEAD` request; print Response Headers only | Some APIs reject `HEAD` (`405 Method Not Allowed`) |
| `-i` | Include Response Headers + Response Body | Safe across all HTTP methods |
| `-v` | Verbose: TCP/TLS (`*`), Request (`>`), Response (`<`) | Avoid `-iv` (prints response headers twice) |
| `-s` | Silent mode (suppress progress meter) | Essential when piping to `jq` or `grep` |
| `-k` | Skip TLS certificate validation (traffic stays encrypted) | Lab / self-signed certificates only |
| `-L` | Follow HTTP redirects (`301`/`302` via `Location`) | Commonly required after `POST` login |
| `-o file` | Save response body to a custom filename | Example: `-o output.html` |
| `-O` | Save response using the remote filename from the URL | Fails if the URL ends with `/` |
| `-A "UA"` | Set custom `User-Agent` header | Used for UA spoofing or filter bypass |
| `-H "K: V"` | Add or override a Request Header | Repeatable for multiple headers |
| `-u user:pass` | HTTP Basic Auth (auto Base64-encodes credentials) | Equivalent to `-H 'Authorization: Basic ...'` |
| `-b "k=v"` | Send `Cookie` header (or read from a cookie jar file) | Equivalent to `-H 'Cookie: k=v'` |
| `-c file` | Write server `Set-Cookie` values to a cookie jar file | Pair with `-b file` for multi-step sessions |
| `-X METHOD` | Specify HTTP Method (`POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`) | `-d` defaults to `POST` automatically |
| `-d 'data'` | Send Request Body data | Defaults to `application/x-www-form-urlencoded` |
| `-F 'k=v'` | Send `multipart/form-data` (file uploads) | Auto-generates the `boundary` delimiter |

> **Zsh Tip:** Always wrap URLs containing `?` or `&` and JSON bodies (`{`, `}`) in single quotes `'...'` to prevent shell globbing or expansion.

---

## 2. Authentication Patterns

```bash
# HTTP Basic Auth (handled at web server layer; stateless per request)
curl -u admin:admin 'http://<IP>:<PORT>/search.php?search=flag'
curl -H 'Authorization: Basic YWRtaW46YWRtaW4=' 'http://<IP>:<PORT>/'

# Form Login (POST) + Inspect Set-Cookie
curl -i -X POST -d 'username=admin&password=admin' 'http://<IP>:<PORT>/'

# Persist Session via Cookie Jar (-c save, -b load)
curl -s -L -c cookies.txt -d 'username=admin&password=admin' 'http://<IP>:<PORT>/'
curl -s -b cookies.txt 'http://<IP>:<PORT>/dashboard.php'

# Authenticated Request with Inline Session Cookie
curl -b 'PHPSESSID=<SESSION_ID>' 'http://<IP>:<PORT>/dashboard.php'

# Bearer Token (JWT / API Key)
curl -H 'Authorization: Bearer <TOKEN>' 'http://<IP>:<PORT>/api/profile'
```

---

## 3. CRUD API Operations (`curl` + `jq`)

| CRUD Operation | HTTP Method | SQL Equivalent | Target Pattern |
| :--- | :---: | :---: | :--- |
| **Create** | `POST` | `INSERT` | `/api.php/city/` + JSON body |
| **Read** | `GET` | `SELECT` | `/api.php/city/london` (or `/city/` for full dump) |
| **Update (Full)** | `PUT` | `UPDATE` | `/api.php/city/london` + full JSON object |
| **Update (Partial)** | `PATCH` | `UPDATE` | `/api.php/city/london` + changed fields only |
| **Delete** | `DELETE` | `DELETE` | `/api.php/city/london` |
| **Method Discovery** | `OPTIONS` | — | Check `Allow:` response header |

```bash
# READ (GET) — single entity & full table slice
curl -s 'http://<IP>:<PORT>/api.php/city/london' | jq
curl -s 'http://<IP>:<PORT>/api.php/city/' | jq '.[0:5]'

# CREATE (POST)
curl -X POST 'http://<IP>:<PORT>/api.php/city/' \
  -H 'Content-Type: application/json' \
  -d '{"city_name":"HTB_City","country_name":"HTB"}'

# FULL UPDATE (PUT)
curl -X PUT 'http://<IP>:<PORT>/api.php/city/london' \
  -H 'Content-Type: application/json' \
  -d '{"city_name":"New_City","country_name":"(UK)"}'

# PARTIAL UPDATE (PATCH)
curl -X PATCH 'http://<IP>:<PORT>/api.php/city/london' \
  -H 'Content-Type: application/json' \
  -d '{"city_name":"New_City"}'

# DELETE
curl -X DELETE 'http://<IP>:<PORT>/api.php/city/New_City'

# Check Supported Methods
curl -i -X OPTIONS 'http://<IP>:<PORT>/api.php/city/'

# Local Raw HTTP Listener (inspect exact headers, body, and multipart boundaries)
nc -lvnp 8080
```

---

## 4. Network Stack & URL Architecture

- **URL vs. FQDN vs. `www`:** `www` (subdomain) is part of the **FQDN** (`www.example.com`, resolved by DNS to an IP), which is part of the full **URL** (`scheme://user:pass@host:port/path?query#fragment`).
- **Client-Side Only Fragments:** `#fragment` is parsed locally by the browser and is never transmitted over the wire or written to web server logs.
- **Layer Separation (L3/L4 vs. L7):**
  - **L3 (IP)** routes packets across networks; **L4 (TCP)** establishes a reliable raw byte stream to a port (`80`/`443`).
  - **L7 (HTTP)** defines application semantics (Method, Path, Headers, Status Codes, Body).
  - Standard L3/L4 firewalls only inspect IP/port; detecting web attacks (SQLi, XSS, HTTP Request Smuggling) requires L7 inspection (WAF / reverse proxy).

---

## 5. DNS Hierarchy, Records & Diagnostics

- **Inverted Tree (Right-to-Left):** Root (`.`) -> TLD (`.com`, `.id`) -> SLD (`example`) -> Subdomain (`www`).
- **Resolution Flow:** Local cache & `/etc/hosts` -> **Recursive Query** (Client <-> Local Resolver) -> **Iterative Queries** (Resolver <-> Root -> TLD -> Authoritative Name Server).
- **High-Value Records (Recon & SOC):**
  - `A` / `AAAA`: IPv4 / IPv6 mapping (watch for low-TTL Fast-Flux).
  - `CNAME`: Domain alias (check for dangling records / Subdomain Takeover).
  - `NS`: Authoritative servers (check for DNS Hijacking or misconfigured `AXFR` zone transfers).
  - `MX`: Mail servers & priorities (phishing infrastructure triage).
  - `TXT`: SPF/DKIM/DMARC policies, SaaS verification tokens, and common carrier for **DNS Tunneling C2 (`T1071.004`)**.
  - `PTR`: Reverse DNS (IP -> hostname validation).
- **SOC Note:** Using `1.1.1.1` or `8.8.8.8` over standard UDP/53 is still **cleartext**; DNS encryption requires **DoH (TCP/443)** or **DoT (TCP/853)**.

```bash
# DNS Hierarchy Trace & Record Queries
dig +trace example.com
dig example.com A +noall +answer
dig example.com MX +short
dig example.com TXT +short
dig _dmarc.example.com TXT +short
dig -x 8.8.8.8 +short
```

---

## 6. HTTPS, TLS Handshake & PKI Trust Chain

- **Connection Order:** TCP 3-Way Handshake -> TLS Handshake -> Encrypted HTTP.
- **TLS Handshake Stages:** `ClientHello` (Cipher Suites + SNI) -> `ServerHello` + X.509 Certificate -> Asymmetric Key Exchange (ECDHE) -> `CertificateVerify` (proves possession of server's Private Key) -> `Finished` -> Symmetric Encrypted Tunnel (AES-GCM / ChaCha20).
- **PKI Chain of Trust:**
  - The local OS Trust Store (Arch Linux: `/etc/ssl/certs/ca-certificates.crt`) holds **Root CA Public Keys only** — never Private Keys.
  - X.509 certificates bind identity + Public Key using a **SHA-256** hash signed by the issuing CA's Private Key.
  - Clients validate `Leaf -> Intermediate -> Root CA`, validity dates, hostname match (`SAN`/`CN`), and revocation status (`OCSP`/`CRL`).
- **SOC Note:** Even over HTTPS, the **SNI** field in `ClientHello` and server certificate metadata remain visible in cleartext to Wireshark/IDS (unless Encrypted Client Hello / ECH is active).

```bash
# Inspect Live Certificate Chain & Validity Dates
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# Count Trusted Root CAs in Arch Linux Trust Store
grep -c "BEGIN CERTIFICATE" /etc/ssl/certs/ca-certificates.crt
```

---

## 7. Encoding vs. Compression vs. Encryption vs. Hashing

| Operation | Reversible? | Key Required? | Primary Goal | Web / Security Examples |
| :--- | :---: | :---: | :--- | :--- |
| **Encoding** | Yes | No | Format compatibility | Base64 (`Basic Auth`), URL Encoding (`%20`) |
| **Compression** | Yes | No | Bandwidth / size reduction | `Content-Encoding: gzip`, `br` |
| **Encryption** | Yes | **Yes** | Confidentiality | TLS (`AES-GCM`, `ChaCha20`) |
| **Hashing** | **No** | Optional (HMAC) | Integrity / fingerprinting | `SHA-256` (TLS Signatures, JWT HMAC) |

> **Auth Security Reminder:** `Authorization: Basic` is plain Base64 encoding, and standard **JWT (`Bearer` / JWS)** only Base64URL-encodes its header and payload while signing them for integrity. Both rely on **HTTPS/TLS** for confidentiality in transit.

---

## 8. HTTP Headers & Security Controls

- **GET vs. POST Logging Trade-off:**
  - `GET` places parameters in the URL -> captured verbatim in default web server `access.log`, proxies, browser history, and `Referer` headers (max ~2,000 chars).
  - `POST` moves data into the **Request Body** below the blank separator line (`\r\n\r\n`) -> keeps credentials out of default `access.log`, but also hides attack payloads unless body logging, WAF, or PCAP inspection is enabled.
- **Core Security Headers:**
  - `Content-Security-Policy` (CSP): Restricts script/resource origins (mitigates **XSS**).
  - `Strict-Transport-Security` (HSTS): Forces HTTPS (mitigates **SSL Strip / Downgrade**).
  - `X-Content-Type-Options: nosniff`: Blocks browser MIME sniffing (mitigates **Upload-to-XSS**).
  - `X-Frame-Options: DENY` (or CSP `frame-ancestors`): Blocks framing (mitigates **Clickjacking**).
  - `Access-Control-Allow-Origin`: Governs cross-origin reads (**CORS**).
  - `Set-Cookie` flags: `Secure` (HTTPS only), `HttpOnly` (blocks JS `document.cookie` theft), `SameSite=Strict|Lax` (mitigates **CSRF**).

---

## 9. Lab Field Lessons

- **User-Agent Filtering & Spoofing:** DevTools *Copy as cURL* carries the browser's `User-Agent`, which can trigger server-side UA filters. Conversely, SOC analysts should never blindly trust `User-Agent` strings in `access.log`.
- **SQL Error Disclosure:** Sending an empty `PUT` body triggered raw database output (`Unknown column '' in 'field list'`), exposing the backend DBMS (**MySQL/MariaDB**) and signaling unsanitized dynamic query construction.
- **API Behavior Quirks:** Database entity paths may be case-insensitive due to default MySQL `_ci` collations, and unsupported methods (`PATCH`, `OPTIONS`) frequently return `404 Not Found` rather than `405 Method Not Allowed` depending on custom router logic.
