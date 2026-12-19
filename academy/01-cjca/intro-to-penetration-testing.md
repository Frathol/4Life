# Introduction to Penetration Testing

- **Track:** HTB Academy — Junior Cybersecurity Analyst (CJCA)
- **Module:** Introduction to Penetration Testing (Completed)
- **Scope:** Compliance & GRC alignment, ethical boundaries, pre-engagement legal prerequisites (`MSA`, `SoW`, `RoE`, `NDA`), core methodologies (`PTES`, `NIST`, `OWASP`, `MITRE ATT&CK`), specialized domains (Cloud, Mobile, Reverse Engineering), remediation lifecycle, and defensive/SOC takeaways.

---

## 1. Compliance-Focused Penetration Testing & GRC

Organizations frequently commission penetration tests to validate controls against legal and industry mandates, demonstrate **due diligence**, and avoid severe financial, legal, operational (license revocation), and reputational penalties.

### Global Regulatory Landscape

| Region     | Standard / Law                 | Target Sector                  | Pentest Mandate                                                        |
| :--------- | :----------------------------- | :----------------------------- | :--------------------------------------------------------------------- |
| **US**     | **PCI DSS**                    | Card payment processing        | **Explicit:** Annually and after major infrastructure/app changes.     |
| **US**     | **GLBA** _(FTC rules)_         | Financial institutions         | **Explicit:** Annual penetration testing required.                     |
| **US**     | **HIPAA**                      | Healthcare (_ePHI_)            | **Indirect:** Required via periodic risk assessments safeguarding CIA. |
| **US**     | **SOC 2**                      | SaaS / Tech providers          | **Encouraged:** Validates security control effectiveness for clients.  |
| **EU**     | **GDPR** & **NIS Directive**   | Personal data & critical infra | **Implied / Best Practice:** Regular testing of security measures.     |
| **UK**     | **DPA 2018** & **DSP Toolkit** | Personal data & healthcare     | **Suggested / Recommended** to assess data security controls.          |
| **India**  | **RBI-ISMS**                   | Banking & financial entities   | **Explicit** regulatory compliance requirement.                        |
| **Brazil** | **LGPD**                       | Personal data protection       | **Implied** necessity to guarantee personal data security.             |

### Methodology, Reporting & Operational Reality

- **Core Methodology Pillars:** **Scoping** (isolating regulated assets/segments), **Documentation** (audit-ready evidence trail), and **Risk Assessment** (weighting findings by both technical severity and regulatory impact).
- **Mandatory Compliance Report Sections:** **Executive Summary** (business/regulatory impact), **Detailed Findings** (mapped to specific compliance controls), **Remediation Guidance**, and **Attestation** (formal letter confirming standards-aligned testing).
- **Challenges vs. Best Practices:** Balance **Scope Management**, **Testing Limitations** (avoiding disruption to critical systems), and **Continuous Compliance** by engaging qualified testers, maintaining an event-driven **Testing Calendar**, and integrating pentesting into broader **GRC** programs.
- **Defender Rule:** **Compliance does not equal security.** Point-in-time audit passage must be paired with continuous SOC monitoring; forensic timelines and SIEM logs serve as legal due-diligence evidence during breaches.

---

## 2. Ethics of Penetration Testing

Ethical rigor is the sole boundary separating authorized security professionals from malicious actors.

- **Two Absolute Principles:**
  1. **"Do No Harm":** Never corrupt data, crash production systems, or leave residual impact.
  2. **Confidentiality:** Protect vulnerabilities, PII, and proprietary secrets during and after the engagement (and never disclose non-Tier 0 training content or exam/lab solutions).
- **Written Authorization & Scope Discipline:** Verbal permission is legally invalid. Discovering an out-of-scope vulnerability or asset is **not** permission to exploit it.
- **Accountability & Communication:** Report critical vulnerabilities immediately upon discovery; if accidental downtime or scope drift occurs, notify the client immediately with full transparency and assist in mitigation.
- **Data Handling & Privacy:** Extract minimal proof only when scoped, encrypt/safeguard data in transit and at rest, securely destroy all client data post-engagement, prohibit personal gain, and follow privacy laws (GDPR/HIPAA).
- **Audit Trail & Objective Reporting:** Log every test with precise timestamps, tools, and configurations. Report factually without fear-mongering.
- **Social Engineering Ethics:** Aim for constructive employee education—never psychological distress, humiliation, or workplace hostility; always provide clear employee support and escalation channels.

---

## 3. Pre-Engagement Prerequisites

### Legal & Confidentiality Documents

| Document                              | Purpose                                                              | Scope & Lifespan                                | Key Contents                                                                                          |
| :------------------------------------ | :------------------------------------------------------------------- | :---------------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **MSA** _(Master Services Agreement)_ | Overarching business contract between client and security firm.      | Broad & long-term (covers multiple projects).   | Payment terms, liability limits, IP, general confidentiality, dispute resolution.                     |
| **SoW** _(Statement of Work)_         | Project-specific legal contract under an MSA.                        | Narrow, flexible & short-term (one engagement). | Explicit written permission, target scope, methodology, deliverables, exclusions, timeline.           |
| **RoE** _(Rules of Engagement)_       | **"Get Out of Jail Free" Letter** proving operational authorization. | Active testing duration.                        | Permitted/banned tactics, **testing windows**, key contacts, emergency halt/escalation procedures.    |
| **NDA** _(Non-Disclosure Agreement)_  | Mutual legal protection for confidential information.                | Engagement + post-project retention period.     | Protected data types, obligation duration, permitted usage, data destruction rules, breach penalties. |

### Operational & Technical Readiness

- **Scope & Boundaries:** Explicitly enumerate **In-Scope** (IP ranges, domains, apps, segments) vs. **Out-of-Scope** (critical infra, medical devices, production DBs, backups). Social engineering and physical testing require separate explicit approval. Align **Testing Windows** with off-hours, weekends, and maintenance/backup schedules.
- **Technical Info Gathering:** Collect network diagrams, asset inventories, tech stack versions, existing security controls (WAF/EDR/IDS), org contacts, and regulated/sensitive systems (medical, ICS/OT) via client docs (**White-Box**) or OSINT/recon (**Black/Grey-Box**).
- **Isolated Testing Environment:** Use dedicated, segregated VMs/networks to prevent cross-contamination between clients; maintain active logging and properly licensed, up-to-date tools.
- **Safety Nets:** Confirm recent, restorable **backups**, establish **Communication & Emergency Halt Procedures**, agree upfront on **Reporting Formats**, and maintain **Professional Liability Insurance** tailored to cybersecurity testing.
- **SOC Bridge:** Announced pentest IP ranges and testing windows in the RoE let SOC analysts distinguish authorized traffic from live intrusions, while emergency contacts enable safe deconfliction during unannounced Red Team exercises.

---

## 4. Methodologies & Frameworks

Professionals rarely rely on a single framework rigidly; most adopt a **Hybrid Approach** tailored to engagement type (Black/Grey/White-Box).

| Framework                      | Core Focus                     | Structure / Key Use Case                                                                                                                                   |
| :----------------------------- | :----------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PTES**                       | End-to-end pentest lifecycle   | 7 phases: _Pre-engagement, Intelligence Gathering, Threat Modeling, Vulnerability Analysis, Exploitation, Post-Exploitation, Reporting_.                   |
| **NIST (SP 800-115)**          | Formal assessment & governance | Structured planning, execution, and post-testing documentation; preferred in government/regulated sectors.                                                 |
| **OWASP Testing Guide (WSTG)** | Web application security       | Structured web testing procedures (_Info Gathering, Config/Deployment, Identity, Authentication, etc._) continuously updated by the community.             |
| **MITRE ATT&CK**               | Real-world adversary behavior  | Matrix of **Tactics** (objectives/why) and **Techniques** (methods/how); bridges Red Team emulation with Blue Team/SOC detection rules and DFIR timelines. |

### Building a Personal Methodology (Iterative Process)

1. Anchor on established standards (`PTES`, `OWASP`, `NIST`, `ATT&CK`).
2. Maintain structured, searchable personal technical notes.
3. Refine analytical problem-solving beyond automated tool output.
4. Document working techniques from every lab, box, and engagement.
5. Curate, rewrite, and author custom scripts/tooling.
6. Build scenario-specific checklists (Web, Network, Recon, SOC Triage).
7. Continuously update based on field lessons and emerging threats.

---

## 5. Specialized Testing Domains

### A. Cloud Security Testing

- **Service Models & Shared Responsibility Model:**
  - **IaaS** _(EC2, Compute Engine)_: Customer manages virtual networking, OS, runtimes, apps, data, and IAM; CSP manages physical network, servers, storage, and hypervisor.
  - **PaaS** _(App Engine, Heroku, Elastic Beanstalk)_: Customer manages apps, data, and IAM; CSP manages OS/runtime down.
  - **SaaS** _(M365, Google Workspace)_: Customer manages user identities/access policies and data; CSP manages the full technical stack.
- **Key Differences vs. Traditional Pentesting:** Strict adherence to CSP **Acceptable Use Policies (AUP)**, **ephemeral/dynamic** infrastructure (IaC, Docker, Kubernetes, auto-scaling), and **IAM + APIs** replacing static network perimeters.
- **6-Stage Cloud Assessment Flow:** `1. Recon & Enumeration` -> `2. Access Control (IAM)` -> `3. Configuration Assessment` -> `4. Network Security (VPC/Security Groups/NACL)` -> `5. Data Security (Encryption at rest/in transit, DLP, Key Management)` -> `6. Cloud-Native App & API Testing`.
- **Common Vulnerabilities:** Public storage buckets, overly permissive IAM roles (privilege escalation), insecure APIs, **insufficient logging/monitoring**, root/outdated containers, open security groups, unencrypted data.
- **Tooling:** Cloud-native (_AWS Inspector, Azure Security Center_), CSPM (_CloudSploit, Scout Suite, Prowler_), Containers (_Clair, Trivy, Anchore_), APIs (_Postman, Burp Suite_), Traditional (_Nmap, Metasploit_ — within CSP AUP).
- **SOC/DFIR Note:** Prioritize real-time shipping of cloud API audit logs (CloudTrail / Activity Logs / Audit Logs) to a central SIEM before ephemeral instances/containers disappear.

### B. Mobile Security Testing

- **Business Drivers & Attack Surface:** BYOD, remote work, breach costs, compliance, and mobile-targeted malware/phishing. Unique surface spans **local data storage**, **multiple backend APIs**, **hardware interaction**, and **IPC (Inter-Process Communication)**.
- **Analysis Modes:** **Static Analysis (SAST)** examines decompiled code/configs without execution (hardcoded secrets, manifest flaws); **Dynamic Analysis (DAST)** monitors runtime network traffic, filesystem I/O, and live behavior.
- **Lab & Tooling:** Mix of rooted/non-rooted (Android) and jailbroken/non-jailbroken (iOS) physical devices or emulators. Core tools: **ADB**, **JADX** (DEX-to-Java decompiler), **Ghidra** (native `.so`/Mach-O analysis), **Burp Suite**, **Frida** (runtime hooking), and **Objection**.
- **Android (`.apk`) vs. iOS (`.ipa`):**
  - **Android:** Unencrypted archive containing `AndroidManifest.xml` (permissions, exported IPC components, security flags), `Classes.dex`, `Lib` (native C/C++), `Res`/`Resources.arsc`/`Asset`, and `Meta-INF` (signatures).
  - **iOS:** Encrypted by default (requires decryption for static review); built on app sandboxing, code signing, and hardware security. Priority audit points: **Keychain & Data Protection**, **Certificate Pinning**, **Local Storage**, **URL Schemes**, and **Touch ID / Face ID** binding.
- **Common Vulnerabilities & Advanced Checks:** Insecure local storage (plaintext tokens/PII), weak TLS/certificate pinning enabling MitM, client-side injection (local SQLite SQLi, WebView JS/XSS), native code/custom crypto review, and Frida runtime bypasses (root detection, IAP validation, anti-debugging).
- **SOC/DFIR Triage:** For suspicious sideloaded `.apk` files, decompile with **JADX**, inspect high-risk permissions in `AndroidManifest.xml` (`READ_SMS`, `BIND_ACCESSIBILITY_SERVICE`), and extract C2 URLs/IPs for blocking and SIEM hunting.

### C. Reverse Engineering (RE)

- **Concept:** Working backward from compiled binaries/products to understand logic, vulnerabilities, or protections when source code is absent. Relies on programming languages (C/C++, Java, Swift, Kotlin), Assembly/architecture, OS internals, design patterns, and network protocols.
- **Process Memory Layout (High -> Low Address):**
  - **`Stack`** (grows down): Function frames, local variables, return addresses.
  - **`Heap`** (grows up): Dynamic runtime allocation (`malloc`/`new`); common staging area for unpacked malware payloads.
  - **`.data` / `.bss`:** Initialized vs. uninitialized global/static variables.
  - **`.text`:** Compiled machine code instructions (typically Read + Execute).
  - **`Reserved`:** OS-protected low address range.
- **Tool Categories:** **Disassemblers** (_IDA Pro, Ghidra, Radare2_ -> Assembly), **Debuggers** (_GDB, WinDbg, x64dbg_ -> live breakpoints, stepping, memory/register inspection), **Decompilers** (_dnSpy, ILSpy, JADX_ -> high-level code/pseudocode).
- **Scenarios & Anti-RE:** Used for **malware analysis**, **authentication bypass** (weak checks, hardcoded creds), and **custom protocol analysis**. Defenses encountered include **code obfuscation**, **packed executables**, and **anti-debugging** across desktop, mobile, and embedded (ARM/MIPS) platforms.
- **SOC/DFIR Note:** Combine lightweight static triage (hashes, strings, imports) with isolated sandbox dynamic analysis to capture unpacked payloads in memory and extract IOCs (C2, mutexes, persistence) for **YARA/Sigma** rules.

---

## 6. Utilization of Results, Remediation & Career Perspective

### Reporting & Remediation Lifecycle

- **Tailor to Client Constraints:** Factor in team size, budget, legacy infrastructure, and business priorities before issuing recommendations.
- **Three Pillars per Finding:**
  1. **Clear Technical Details:** Root cause, CWE, affected assets, screenshots, and reproducible step-by-step PoC.
  2. **Business Impact Analysis:** Translate technical flaws into concrete business/regulatory risk for leadership.
  3. **Risk Rating & Prioritization:** Objective severity via **CVSS** combined with **Likelihood × Impact**.
- **Actionable Remediation Tiers:**
  - **Short-Term (Workaround):** Immediate risk reduction (WAF rules, port restrictions, disabling unused services).
  - **Long-Term (Root Cause Fix):** Permanent code/architecture remediation (Prepared Statements, GPO hardening against LLMNR/NBT-NS).
  - **Compensating Controls:** Alternative protections (strict VLAN segmentation, MFA, dedicated SOC SIEM rules) when legacy/budget constraints block primary fixes.
- **Follow-Up & Strategic Maturity:** Provide remediation consulting, execute **Phased Verification / Retesting** (ideal opportunity for SOC detection calibration), and promote long-term programs (**Security Awareness**, **Policies**, **SSDLC**, **Continuous Monitoring**, **Incident Response Plans**).

### Career & Industry Reality

- **Core Triad:** Sustainable growth requires **Technical Expertise + Analytical Thinking + Soft Skills** (especially clear executive and technical writing).
- **Navigating Entry-Level Roles:** Starting in IT/network operations or SOC roles builds strong defensive/offensive foundations. Treat "entry-level" postings demanding 5+ years of experience as organizational red flags; build verifiable proof through structured documentation, labs, and community engagement.
- **Evolution:** High-growth niches include **Cloud, IoT, and AI Security**. Automation and AI act as **force multipliers** handling repetitive scans—amplifying, not replacing, human creative and contextual security analysis.
