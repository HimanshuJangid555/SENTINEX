# HJ SENTINEX (`v3.0.0`)

**One Platform. Complete Security Assessment.**  
**Made by HJ**

> **Closed-Source Release Distribution:** This repository contains **only the official installable setup packages** and documentation for **HJ SENTINEX**. Source code is proprietary and is not published here.

---

## Downloads & Installers (`v3.0.0`)

| Platform | Architecture / Format | Download File | Size | SHA-256 Checksum |
|---|---|---|---|---|
| **macOS (Apple Silicon M1–M4+)** | Native `.dmg` (`arm64`) | [HJ-SENTINEX-3.0.0-macOS-AppleSilicon.dmg](downloads/HJ-SENTINEX-3.0.0-macOS-AppleSilicon.dmg) | 821 KB | `09f61c71dddaa4a1948e256f2a927557fca841c9226fe9d228c7c7f443b597b5` |
| **macOS (Intel)** | Native `.dmg` (`x86_64`) | [HJ-SENTINEX-3.0.0-macOS-Intel.dmg](downloads/HJ-SENTINEX-3.0.0-macOS-Intel.dmg) | 826 KB | `744ae4dcb2d5f4379ae22199aac587e6f9240ca3d32a3a69e1026e6f90ed0874` |
| **Linux (Ubuntu / Debian / Kali)** | `.deb` Installer (`all`) | [HJ-SENTINEX-3.0.0-linux.deb](downloads/HJ-SENTINEX-3.0.0-linux.deb) | 162 KB | `fa3a4015f991a0e477afefb6ba8cfa1b453c548965555d84e58fa741defb7e0a` |
| **Linux (Universal / Portable)** | `.tar.gz` Archive | [HJ-SENTINEX-3.0.0-linux-portable.tar.gz](downloads/HJ-SENTINEX-3.0.0-linux-portable.tar.gz) | 147 KB | `b4412e0c49ffaf2b7fa1f650d617fee0fad8043167dc2734b44a2e9ccfaf3dd` |
| **Windows 10 / 11 (64-bit)** | Setup Bundle `.zip` (`pyzw` + `.bat`)* | [HJ-SENTINEX-3.0.0-Windows-Setup.zip](downloads/HJ-SENTINEX-3.0.0-Windows-Setup.zip) | 163 KB | `8f78691fb4a9c6cec7422ac3cb9569bd62162d16f19aeabc47fb30dfe2f4eda7` |
| **Android (Mobile)** | Signed `.apk` (Android 8.0+ / API 26–35) | [HJ-SENTINEX-3.0.0-android.apk](downloads/HJ-SENTINEX-3.0.0-android.apk) | 53 KB | `da19751f94db3e42b6b0d51d0611f4bfc0f32cb5c7d579b82b128021a4c29bd7` |

*\*Note on Windows Setup: `HJ-SENTINEX-3.0.0-Windows-Setup.zip` contains a closed-bytecode `.pyzw` launcher (`hj-sentinex.pyzw`) and `Install_HJ_SENTINEX.bat` (creates Desktop shortcut & runs via Python 3.9+ on Windows 10/11). A standalone single-file `.exe` requires compiling on a Windows host.*

---

## Core Features

### 1. Unified Assessment Engine (14 Modes)
1. **Quick Assessment** — Fast target validation, DNS records, SSL/TLS check, and core HTTP security headers.
2. **Standard Assessment** — Balanced validation, DNS/DKIM/subdomain discovery, TCP ports, SSL/TLS, web security, and CVE matching.
3. **Comprehensive Assessment** — Deep authorized evaluation across DNS/RDAP/subdomains, network services, SSL/TLS, web/API, CVE correlation, and OWASP Top 10 mapping.
4. **Web & API Security Assessment** — Security headers (`HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`), cookie flags (`Secure`, `HttpOnly`, `SameSite`), CORS origin reflection, Subresource Integrity (SRI), HTML POST form CSRF & plaintext action audits, HTTP `OPTIONS`/`TRACE` checks, debug/stack-trace leak detection, and soft-404-aware exposed path checks.
5. **Network Assessment** — Rate-limited concurrent TCP port discovery, safe read-only banner grabbing, and service exposure risk checks.
6. **SSL/TLS Deep Audit** — Certificate trust & SAN coverage, expiry countdown, wildcard certificate notice, cipher strength, and deprecated TLS 1.0/1.1 detection.
7. **DNS, Email Auth & Domain Intelligence** — Native UDP DNS queries (`A`, `AAAA`, `NS`, `MX`, `TXT`, `CAA`, `SOA`, `SPF`, `DMARC`), common DKIM selector probing, subdomain resolution, reverse DNS, and RDAP registrar/DNSSEC lookup.
8. **HTTP Headers, Cookies & CORS Hardening** — Focused passive header/HSTS `max-age`, cookie attribute, and CORS baseline check.
9. **Source Code SAST & Secret Detection** *(Desktop)* — Multi-language static analysis (Python AST including SQLi string-interpolation sinks & `debug=True`, JavaScript/TypeScript, Java/Kotlin, Go), redacted secret scanning (AWS, GitHub, Slack, Stripe, Google API keys, private keys, DB URIs), and dependency hygiene.
10. **Supply Chain & SBOM Assessment** *(Desktop)* — Generates CycloneDX-compatible component inventories (`requirements.txt`, `package.json`, `go.mod`, `Cargo.toml`, `pom.xml`), SHA-256 manifest hashes, and flags unpinned dependencies.
11. **Cloud, Container & IaC Assessment** *(Desktop)* — Audits `Dockerfile`, `docker-compose.yml`, Kubernetes YAML manifests, Terraform `.tf`, and IAM JSON policies.
12. **Universal File & Artifact Analyzer** *(Desktop)* — Inspects any file type: magic bytes, SHA-256/MD5 hashes, Shannon entropy, embedded URLs/IPs/emails/secrets, archives, SQLite databases, and certificates.
13. **Local System Security Assessment** *(Desktop, Permission-Gated)* — Inspects host firewall status, FileVault/disk encryption, Gatekeeper, listening ports, and `~/.ssh` key permissions.
14. **OWASP Top 10 & Baseline Compliance** — Runs comprehensive checks and maps every finding to **OWASP Top 10:2021** controls.

### 2. Intelligence, Workflow & Reporting
- **Security Posture Score (`0–100` + Grade `A+`–`F`)** calculated deterministically on every assessment.
- **Target Baseline Drift Tracking** comparing new, resolved, unchanged findings and score deltas against prior scans of the same target.
- **Marked Evidence & Analyst Notes** allowing reviewers to pin/flag findings and attach investigation notes.
- **Report Import & Viewer** allowing previously exported HJ SENTINEX JSON reports to be imported back into the console for inspection and PDF/HTML/CSV re-export.
- **19-Section Professional Report Generator** exporting branded **PDF**, **HTML**, **JSON**, and **CSV** (with HTML escaping and CSV formula-injection neutralization).
- **Pure Black Cybersecurity UI + Light Mode**, multi-language interface (`English`, `Hindi`, `Spanish`), animated HJ splash screen, and session inactivity lock.

### 3. Security, Privacy & Zero-AI Guarantee
- **100% Deterministic Engine:** Zero external AI APIs (no OpenAI, Gemini, or Claude keys required).
- **Zero Telemetry:** Runs completely offline for local assessments and sends zero usage analytics.
- **Authorization & SSRF Protection:** Requires explicit ownership/authorization confirmation before every scan; blocks cloud metadata IPs (`169.254.169.254`) and private networks unless explicitly authorized.
- **Emergency Stop Button:** Immediately cancels running background scans.
- **Encrypted Local Storage:** Sensitive configuration is protected at rest using PBKDF2-HMAC-SHA256 + HMAC-SHA256 authenticated encryption (`0600`).

---

## Download & Installation Guide

### macOS (Apple Silicon M1/M2/M3/M4+ & Intel)
1. Download the matching `.dmg` from the table above:
   - Apple Silicon Macs: `HJ-SENTINEX-3.0.0-macOS-AppleSilicon.dmg`
   - Intel Macs: `HJ-SENTINEX-3.0.0-macOS-Intel.dmg`
2. Double-click the `.dmg` file and drag **HJ SENTINEX.app** into **Applications** (or Desktop).
3. On first launch (ad-hoc signed), right-click **HJ SENTINEX.app** -> **Open** -> confirm **Open**.

### Linux (Ubuntu / Debian / Kali)
**Option A — `.deb` Package (Recommended):**
1. Download `HJ-SENTINEX-3.0.0-linux.deb`.
2. Install and launch:
   ```bash
   sudo dpkg -i HJ-SENTINEX-3.0.0-linux.deb
   hj-sentinex
   ```
**Option B — Portable `.tar.gz`:**
1. Download `HJ-SENTINEX-3.0.0-linux-portable.tar.gz`.
2. Extract and install to `~/.local`:
   ```bash
   tar -xzf HJ-SENTINEX-3.0.0-linux-portable.tar.gz
   cd HJ-SENTINEX-3.0.0-linux
   ./install.sh
   hj-sentinex
   ```
*(Requires Python 3.9+ installed on the system.)*

### Windows 10 / 11 (64-bit)
1. Ensure **Python 3.9+** is installed ([python.org](https://www.python.org/downloads/)).
2. Download and extract `HJ-SENTINEX-3.0.0-Windows-Setup.zip`.
3. Double-click **`Install_HJ_SENTINEX.bat`** to install to `%LOCALAPPDATA%\HJSentinexApp`, create a **HJ SENTINEX** Desktop shortcut, and launch the app.

### Android (Phone / Tablet)
1. Download `HJ-SENTINEX-3.0.0-android.apk` onto your Android device (Android 8.0+ / API 26+).
2. Open the `.apk` file and allow installation from your browser/file manager when prompted.
3. Launch **HJ SENTINEX**.  
   *Note: Due to Android OS sandboxing, full local-filesystem SAST/SBOM/Cloud IaC scanning and host firewall inspection are available in the Desktop editions only.*

---

## How to Use HJ SENTINEX (Method & Workflow)

1. **Launch & Unlock:** Open **HJ SENTINEX** to view the animated splash screen and enter the main dashboard.
2. **Enter Target:** Type a domain (`example.com`), URL (`https://example.com`), IPv4/IPv6, authorized CIDR range, or a local folder/file path (for Source Code, SBOM, Cloud IaC, or File Analyzer modes).
3. **Validate Scope:** Click **Validate** to verify syntax, DNS resolution, duplicate target status, and SSRF safety guards.
4. **Select Mode & Intensity:** Choose from the **14 Assessment Modes** and select scan intensity (`Passive`, `Standard`, or `Thorough`).
5. **Confirm Authorization:** Click **Assess Target**, review the scope summary, and check the explicit authorization confirmation box before execution begins.
6. **Monitor & Control:** Watch real-time progress and diagnostic logs; use **Emergency Stop** at any time to halt active checks immediately.
7. **Review Findings & Marked Evidence:** Filter findings by severity (`Critical` to `Informational`), mark priority evidence items, and compare **Drift** against previous assessments.
8. **Export Reports:** Open **Saved Reports** to preview the 19-section assessment report and export to **PDF**, **HTML**, **JSON**, or **CSV**.

---

## Legal & Ethical Use Notice
**HJ SENTINEX** is built strictly for **authorized security assessments, defensive auditing, and educational security validation**. Never run network or web assessments against targets you do not own or lack explicit written permission to test.

**Made by HJ** &bull; *One Platform. Complete Security Assessment.*
