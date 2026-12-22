<div align="center">

# HJ SENTINEX (`v3.0.0`)

**Cross-Platform Cybersecurity Assessment, Vulnerability Scanner, SBOM, SAST & Digital Forensics Suite**  
*One Platform. Complete Security Assessment. — Made by HJ*

![Version](https://img.shields.io/badge/Version-3.0.0-0EA5E9?style=for-the-badge)
![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows%20%7C%20Android-2563EB?style=for-the-badge)
![Engine](https://img.shields.io/badge/Engine-100%25%20Deterministic%20%7C%20Zero%20AI%20API-10B981?style=for-the-badge)
![Distribution](https://img.shields.io/badge/Release-Official%20Binary%20Setup-F59E0B?style=for-the-badge)

</div>

> **Official Closed-Source Setup Distribution:** This repository publishes the verified binary installers and documentation for **HJ SENTINEX**. Source code is proprietary and is not included here.

---

## Direct Downloads (`v3.0.0`)

Download the setup package for your operating system below (also available under [**Releases (`v3.0.0`)**](https://github.com/HimanshuJangid555/SENTINEX/releases/latest)):

| Platform | Architecture / Package | Direct Download | Size | SHA-256 Verification |
|---|---|---|---|---|
| **macOS (Apple Silicon M1–M4+)** | Native `.dmg` (`arm64`) | [HJ-SENTINEX-3.0.0-macOS-AppleSilicon.dmg](downloads/HJ-SENTINEX-3.0.0-macOS-AppleSilicon.dmg) | 822 KB | `2f488fab53450dcfec649b1df65401c5a24176489d3f23688b9297c9da8e6353` |
| **macOS (Intel)** | Native `.dmg` (`x86_64`) | [HJ-SENTINEX-3.0.0-macOS-Intel.dmg](downloads/HJ-SENTINEX-3.0.0-macOS-Intel.dmg) | 827 KB | `cd963244d5c1e7ef69783a2ee9596e2c65bf3365f96dc2a1f5fa8e15cac5cfa3` |
| **Linux (Ubuntu / Debian / Kali)** | `.deb` Installer (`all`) | [HJ-SENTINEX-3.0.0-linux.deb](downloads/HJ-SENTINEX-3.0.0-linux.deb) | 162 KB | `c482eb493b8fb146cd78133da1e4255bdb2cc4c2fdb1c5cce465e75e3ea29347` |
| **Linux (Universal / Portable)** | `.tar.gz` Desktop Bundle | [HJ-SENTINEX-3.0.0-linux-portable.tar.gz](downloads/HJ-SENTINEX-3.0.0-linux-portable.tar.gz) | 162 KB | `3a1093d5a8b543d78bca9354734f7e272c55eba4d73eac4df8ce5a1975159ae72d` |
| **Windows 10 / 11 (64-bit)** | Setup Bundle `.zip` (`pyzw` + `Install.bat`) | [HJ-SENTINEX-3.0.0-Windows-Setup.zip](downloads/HJ-SENTINEX-3.0.0-Windows-Setup.zip) | 164 KB | `23a67d0da778ebbe23cfd34897707fe15731278a1084e3c2e982046f294eca65` |
| **Android (Mobile / Tablet)** | Signed `.apk` (Android 8.0+ / API 26–35) | [HJ-SENTINEX-3.0.0-android.apk](downloads/HJ-SENTINEX-3.0.0-android.apk) | 53 KB | `62c1c156f863d78bca9354734f7e272c55eba4d73eac4df8ce5a1975159ae72d` |

---

## Quick Installation Guide (Step-by-Step)

### macOS (Apple Silicon & Intel)
1. Download `HJ-SENTINEX-3.0.0-macOS-AppleSilicon.dmg` (M1/M2/M3/M4+) or `HJ-SENTINEX-3.0.0-macOS-Intel.dmg` (Intel).
2. Double-click the `.dmg` file.
3. **1-Click Automatic Install (Recommended):** Double-click **`Install_HJ_SENTINEX_Mac.command`** inside the mounted DMG — it copies `HJ SENTINEX.app` to `/Applications`, clears macOS quarantine attributes automatically, and launches the app.  
   *(Manual alternative: Drag `HJ SENTINEX.app` into `Applications`, then right-click -> **Open** on first run, or run `xattr -cr "/Applications/HJ SENTINEX.app"`.)*
4. **Requirement:** Python 3.9+ (included with Xcode Command Line Tools or `brew install python`).

### Linux (Ubuntu / Debian / Kali / Other Distros)
**Method A — Debian/Ubuntu/Kali `.deb` Installer (Recommended):**
```bash
wget https://github.com/HimanshuJangid555/SENTINEX/raw/main/downloads/HJ-SENTINEX-3.0.0-linux.deb
sudo dpkg -i HJ-SENTINEX-3.0.0-linux.deb
hj-sentinex
```
**Method B — Portable Desktop Installer (Any Linux with Python 3.9+):**
```bash
wget https://github.com/HimanshuJangid555/SENTINEX/raw/main/downloads/HJ-SENTINEX-3.0.0-linux-portable.tar.gz
tar -xzf HJ-SENTINEX-3.0.0-linux-portable.tar.gz
cd HJ-SENTINEX-3.0.0-linux
./install.sh
~/.local/bin/hj-sentinex
```

### Windows 10 / 11 (64-bit)
1. Download and extract `HJ-SENTINEX-3.0.0-Windows-Setup.zip`.
2. Double-click **`Install_HJ_SENTINEX.bat`**.
   - Automatically detects Python 3.9+ (and automatically installs Python 3.12 via `winget` if missing).
   - Installs to `%LOCALAPPDATA%\HJSentinexApp`, creates **Desktop** and **Start Menu** shortcuts, includes `Uninstall_HJ_SENTINEX.bat`, and launches **HJ SENTINEX**.

### Android (Phone & Tablet)
1. Download `HJ-SENTINEX-3.0.0-android.apk` on your Android device (Android 8.0+ / API 26+).
2. Tap the `.apk` file and allow installation from your browser or file manager.
3. Open **HJ SENTINEX**.  
   *(Note: Android runs network, web/API, SSL/TLS, and local Android device posture audits. Full filesystem SAST/SBOM/Cloud IaC auditing and host firewall checks are Desktop-only due to Android OS sandboxing.)*

---

## Complete Feature Overview

### 14 Unified Security Assessment Modes
1. **Quick Assessment** — Rapid target validation, DNS records, SSL/TLS certificate check, and core HTTP security headers.
2. **Standard Assessment** — Balanced validation, DNS/DKIM/subdomain discovery, TCP port scan, SSL/TLS, web security, and CVE matching.
3. **Comprehensive Assessment** — Full authorized audit across DNS/RDAP/subdomains, network services, SSL/TLS, web/API, CVE correlation, and OWASP Top 10:2021 mapping.
4. **Web & API Security Assessment** — Security headers (`HSTS` + `max-age`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`), cookie flags (`Secure`, `HttpOnly`, `SameSite`), CORS origin reflection, Subresource Integrity (SRI), HTML `POST` form CSRF & plaintext action checks, HTTP `OPTIONS`/`TRACE` audit, debug/stack-trace detection, technology fingerprinting, and soft-404-aware exposed path checks.
5. **Network Assessment** — Rate-limited concurrent TCP port discovery, safe read-only banner inspection, and exposed database/cleartext service checks.
6. **SSL/TLS Deep Audit** — Certificate trust & SAN coverage, expiry tracking, wildcard notice, weak cipher detection, and deprecated TLS 1.0/1.1 detection.
7. **DNS, Email Auth & Domain Intelligence** — Native UDP DNS wire queries (`A`, `AAAA`, `NS`, `MX`, `TXT`, `CAA`, `SOA`, `SPF`, `DMARC`), DKIM selector checks, subdomain resolution, reverse DNS, and native RDAP registrar/DNSSEC lookup.
8. **HTTP Headers, Cookies & CORS Hardening** — Focused passive baseline audit of web hardening controls.
9. **Source Code SAST & Secret Detection** *(Desktop)* — Multi-language static analysis (Python AST including SQLi string-interpolation sinks & `debug=True`, JavaScript/TypeScript, Java/Kotlin, Go), redacted secret scanning (AWS, GitHub, Slack, Stripe, Google API keys, private keys, DB URIs), and dependency hygiene.
10. **Supply Chain & SBOM Assessment** *(Desktop)* — CycloneDX-compatible component inventory across `requirements.txt`, `package.json`, `go.mod`, `Cargo.toml`, and `pom.xml`, SHA-256 manifest hashing, and unpinned dependency audits.
11. **Cloud, Container & IaC Assessment** *(Desktop)* — Static security review of `Dockerfile`, `docker-compose.yml`, Kubernetes YAML manifests, Terraform `.tf`, and IAM JSON policies.
12. **Universal File & Artifact Analyzer** *(Desktop)* — Inspects any file type: magic byte identification, SHA-256/MD5 hashes, Shannon entropy, embedded URLs/IPs/emails/secrets, archives, SQLite databases, and certificates.
13. **Local System Security Assessment** *(Desktop, Permission-Gated)* — Audits host firewall status, FileVault/disk encryption, Gatekeeper, listening sockets, and `~/.ssh` private key permissions.
14. **OWASP Top 10 & Baseline Compliance** — Maps every discovered finding directly to **OWASP Top 10:2021** categories.

### Reporting, Intelligence & Security Controls
- **Security Posture Score (`0–100` + Grade `A+`–`F`)** computed deterministically on every assessment.
- **Target Baseline Drift Tracking** showing new, resolved, unchanged findings and score changes compared to prior scans.
- **Marked Evidence & Analyst Notes** to bookmark findings and record remediation notes.
- **Report Import & Viewer** to re-open exported SENTINEX JSON reports and convert them to PDF/HTML/CSV.
- **19-Section Branded Reports** exported in **PDF**, **HTML**, **JSON**, and **CSV** (with XSS HTML escaping & CSV formula-injection neutralization).
- **Pure Black Cybersecurity UI & Light Mode**, multi-language UI (`English`, `Hindi`, `Spanish`), animated splash screen, and inactivity auto-lock.
- **Zero AI APIs & Zero Telemetry:** Works offline for local scans with no external API keys required.
- **Strict Safety & Scope Gates:** Explicit authorization confirmation required before every scan, SSRF protection blocking cloud metadata IPs (`169.254.169.254`) and unauthorized private ranges, PBKDF2-HMAC-SHA256 + HMAC-SHA256 encrypted configuration store, and an instant **Emergency Stop** button.

---

## How to Use (Workflow & Method)

1. **Launch HJ SENTINEX** and wait for the animated startup splash screen to transition into the dashboard.
2. **Enter Your Target:**
   - Web / Network target: `https://example.com`, `example.com`, `203.0.113.10`, or an authorized CIDR range.
   - Local Code / Cloud / SBOM / File target: browse or paste a local folder or file path.
3. **Click `Validate`:** Confirms syntax, DNS resolution, duplicate target status, and SSRF scope safety.
4. **Choose Mode & Intensity:** Select any of the **14 Assessment Modes** and choose `Passive`, `Standard`, or `Thorough`.
5. **Confirm Authorization:** Click `Assess Target`, review the scope summary, and check the authorization confirmation box.
6. **Inspect Findings & Export:** Filter findings by severity, mark key evidence, review Posture Score & Drift, and export **PDF / HTML / JSON / CSV** reports under **Saved Reports**.

### Headless CLI Usage (macOS & Linux)
```bash
# Run an authorized quick web assessment and export a PDF report
python3 -m hj_engine --scan https://example.com --mode quick --authorized --export-pdf report.pdf
```

---

## Legal & Responsible Use Policy
**HJ SENTINEX** is built strictly for **authorized security assessments, defensive auditing, DevSecOps verification, and educational labs**. Do not scan targets without explicit ownership or written permission.

**Made by HJ** &bull; *One Platform. Complete Security Assessment.*
