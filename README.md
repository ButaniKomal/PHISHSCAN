# PHISHSCAN
A futuristic CLI-based phishing detection &amp; intelligence framework with real-time URL scanning, email header analysis, and domain reputation checks.
<div align="center">

```
 ______  __  __  __  ______  __  __  ______  ______  __   __
/\  == \/\ \_\ \/\ \/\  ___\/\ \_\ \/\  ___\/\  ___\/\ "-.\ \
\ \  _-/\ \  __ \ \ \ \___ \ \  __ \ \___  \ \ \____\ \ \-.  \
 \ \_\   \ \_\ \_\ \_\/\_____\ \_\ \_\/\_____\ \_____\ \_\\"\_\
  \/_/    \/_/\/_/\/_/\/_____/\/_/\/_/\/_____/\/_____/\/_/ \/_/
```

### Phishing Intelligence & Detection Framework

**A neon-terminal toolkit for phishing awareness — now shippable as a single `.exe`**

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4c1d95?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3.8%2B-00e5ff?style=for-the-badge&logo=python&logoColor=white)
![Build](https://img.shields.io/badge/build-PyInstaller%20%E2%80%94%20onefile-39ff14?style=for-the-badge)
![License](https://img.shields.io/badge/use-defensive%20%2F%20educational-ff2079?style=for-the-badge)

`URL Scanner`  ·  `Email Header Analyzer`  ·  `Domain Reputation`  ·  `JSON / CSV Export`

</div>

<br>

> ⚠️ **Purpose:** PHISHSCAN performs static, heuristic analysis to help people
> *recognize* phishing patterns in URLs, emails, and domains. It is a
> defensive, educational tool — it does not send phishing content, host
> credential-harvesting pages, or perform any offensive action. A result of
> `LOW RISK` is never a guarantee of safety; a result of `HIGH RISK` is never
> proof of malice. Always verify unexpected requests through a separate,
> trusted channel.

<br>

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Preview](#preview)
- [Installation (run from source)](#installation-run-from-source)
- [Building the Standalone `.exe`](#building-the-standalone-exe)
- [Custom Icon](#custom-icon)
- [Usage](#usage)
- [VirusTotal Integration (optional)](#virustotal-integration-optional)
- [Project Structure](#project-structure)
- [Extending PHISHSCAN](#extending-phishscan)
- [Troubleshooting](#troubleshooting)
- [Disclaimer](#disclaimer)

<br>

## Overview

PHISHSCAN is a dark-themed, color-coded command-line framework built for
security-awareness training, blue-team workflows, and quick personal
sanity-checks on suspicious links and emails. It runs as a Python script
**or** as a single portable `.exe` — no Python installation required on the
end user's machine once it's built.

| | |
|---|---|
| 🧠 **Engine** | Static heuristics — no live browsing of scanned URLs |
| 🎨 **Interface** | Sci-fi terminal UI — neon cyan / green / magenta, spinners, progress bars, typewriter intro |
| 📦 **Distribution** | One `.exe` file via PyInstaller, custom icon included |
| 🧩 **Dependencies** | Degrade gracefully — missing packages reduce visuals, never crash the app |

<br>

## Features

### 🔗 URL Phishing Scanner
Flags IP-based hosts, `@`-symbol redirect tricks, URL shorteners, high-risk
TLDs, punycode/homograph domains, excessive hyphens or subdomains, and
typosquats against 20+ major brands (via edit-distance matching) — plus a
local, swappable known-phishing-domain database. Outputs a **0–100 risk
score** with a color-coded verdict.

### 📧 Email Header Analyzer
Paste raw headers straight from "Show Original" / "View Source." PHISHSCAN
checks SPF / DKIM / DMARC results, flags `From` ↔ `Return-Path` ↔ `Reply-To`
mismatches, catches display-name spoofing (e.g. *"PayPal Support"* from a
random domain), and detects urgency-driven social-engineering language.

### 🌐 Domain Reputation Check
Live WHOIS registration age, real-time SSL/TLS certificate inspection
(issuer, expiry), and an optional VirusTotal community-reputation lookup
using **your own** API key.

### 🖥️ Interactive Terminal Experience
Animated ASCII banner, threaded spinners during scans, determinate progress
bars for multi-step lookups, and a typewriter-style intro — all built on
graceful fallbacks so the tool never breaks if an optional package is
missing.

### 📤 Session Export
Every scan in a session is tracked in memory and can be exported on demand
to a clean **JSON** or **CSV** file for reporting or record-keeping.

<br>

## Preview

```
┌──────────────────────────────────────────────┐
│  PHISHSCAN MAIN MENU                         │
├──────────────────────────────────────────────┤
│ [1] URL Phishing Scanner                     │
│ [2] Email Header Analyzer                    │
│ [3] Domain Reputation Check                  │
│ [4] Export Session Results (JSON/CSV)        │
│ [5] About / Safety Notice                    │
│ [0] Exit                                     │
└──────────────────────────────────────────────┘

RISK SCORE: █████████████████████████░░░░░ 85/100  [HIGH RISK]

Verdict: HIGH RISK — likely phishing

Indicators:
  ▸ Domain 'paypa1-secure-login.com' matches a known phishing entry
  ▸ Domain contains multiple hyphens — common in lookalike domains
  ▸ Contains credential/urgency-related keywords: login, secure, verify
```

<br>

## Installation (run from source)

Requires **Python 3.8+**.

```bash
git clone <your-repo-url> phishscan
cd phishscan
pip install -r requirements.txt
python main.py
```

If an optional visual package isn't installed, PHISHSCAN still runs — it
prints a one-line notice at startup listing what's missing and falls back to
plain-text equivalents.

<br>

## Building the Standalone `.exe`

PHISHSCAN ships with a ready-made **`phishscan.spec`** file, pre-configured
to bundle the local phishing-domain database and apply a custom icon.

### 1 — Install the build tool

```bash
pip install pyinstaller
```

### 2 — Build using the spec file *(recommended)*

```bash
pyinstaller phishscan.spec
```

### 3 — Or build manually with the same flags

```bash
# Windows
pyinstaller --onefile --console --name phishscan ^
  --icon assets\phishscan.ico ^
  --add-data "db\phishing_domains.txt;db" ^
  main.py

# macOS / Linux
pyinstaller --onefile --console --name phishscan \
  --icon assets/phishscan.ico \
  --add-data "db/phishing_domains.txt:db" \
  main.py
```

### 4 — Locate your build

```
dist/
└── phishscan.exe      ← Windows
└── phishscan          ← macOS / Linux
```

That single file is fully portable — copy it anywhere, no Python required.

> 💡 **Tip:** run the build from a clean virtual environment
> (`python -m venv build_env`) so PyInstaller doesn't bundle unrelated
> packages and bloat the executable.

### Reducing file size (optional)

```bash
pip install upx  # or install UPX separately and point PyInstaller to it
pyinstaller phishscan.spec --upx-dir /path/to/upx
```

<br>

## Custom Icon

A neon shield/radar `.ico` is included at `assets/phishscan.ico` (multi-size:
16–256px, Windows-ready). To swap in your own branding:

1. Design or export a square image (512×512 recommended).
2. Convert it to `.ico` (e.g. with Pillow):
   ```python
   from PIL import Image
   Image.open("your_logo.png").save(
       "assets/phishscan.ico",
       sizes=[(16, 16), (32, 32), (48, 48), (64, 64), (128, 128), (256, 256)]
   )
   ```
3. Rebuild — `phishscan.spec` already points at `assets/phishscan.ico`.

<br>

## Usage

Launch the built executable (or `python main.py`) and drive everything from
the menu:

| Key | Action |
|-----|--------|
| `1` | Scan a URL for phishing indicators |
| `2` | Paste and analyze raw email headers |
| `3` | Run a domain reputation check (WHOIS / SSL / VirusTotal) |
| `4` | Export all scans run this session to JSON or CSV |
| `5` | View the safety notice and dependency status |
| `0` | Exit |

<br>

## VirusTotal Integration (optional)

Domain checks can include VirusTotal community verdicts if you supply your
**own** API key — it is never bundled or hardcoded.

```bash
# macOS / Linux
export PHISHSCAN_VT_API_KEY="your-key-here"

# Windows (persist across sessions)
setx PHISHSCAN_VT_API_KEY "your-key-here"
```

No key? You'll be prompted to paste one in at scan time, or you can skip it —
WHOIS and SSL checks still run normally.

<br>

## Project Structure

```
phishscan/
├── main.py                    # Interactive CLI entry point / menu loop
├── banner.py                  # ASCII art startup banner
├── url_scanner.py              # URL heuristic risk engine
├── email_analyzer.py           # Header parser + SPF/DKIM/DMARC checks
├── domain_check.py             # WHOIS + SSL + VirusTotal reputation checks
├── utils.py                    # Colors, spinners, progress bars, export
├── db/
│   └── phishing_domains.txt    # Local known-phishing-domain sample list
├── assets/
│   └── phishscan.ico           # Executable icon
├── requirements.txt
├── phishscan.spec               # PyInstaller build configuration
└── README.md
```

<br>

## Extending PHISHSCAN

- **Live threat feed** — `db/phishing_domains.txt` is a small illustrative
  sample. Point it at a maintained feed (OpenPhish, PhishTank, URLhaus) and
  refresh on a schedule for production use.
- **Brand watchlist** — add your organization's own domains to
  `POPULAR_BRANDS` in `url_scanner.py` to catch typosquats aimed at *you*.
- **New checks** — every module returns a plain dict (`score`, `verdict`,
  `flags`, …). Add a heuristic by appending to `flags` and adjusting
  `score` — no framework changes required.
- **Rebranding** — update `banner.py` for new ASCII art and `utils.py`
  (`NEON_CYAN`, `NEON_GREEN`, `NEON_MAGENTA`, …) for a different color
  palette.

<br>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Executable opens and closes instantly | Run it from a terminal (`cmd`/PowerShell/Terminal) instead of double-clicking, so you can see the error output |
| `ModuleNotFoundError` at build time | Run `pip install -r requirements.txt` in the **same** environment you run PyInstaller from |
| Icon doesn't show on Windows | Windows caches icons — rename the `.exe` once, or clear the icon cache |
| Antivirus flags the `.exe` | Common false-positive for PyInstaller onefile builds; code-sign the binary or submit it to your AV vendor as a false positive |
| Colors show as raw escape codes on Windows | Ensure `colorama` was installed in the build environment before packaging |

<br>

## Disclaimer

PHISHSCAN is intended for security-awareness training, blue-team tooling,
and personal email/URL hygiene checks. It is **not** a replacement for a
maintained enterprise email-security or web-filtering product, and its
heuristics can produce both false positives and false negatives. Use
responsibly and only against content you're authorized to analyze.

<div align="center">

**Stay vigilant. Verify before you trust.**

</div>
