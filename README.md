# PHISHSCAN
A futuristic CLI-based phishing detection &amp; intelligence framework with real-time URL scanning, email header analysis, and domain reputation checks.
<div align="center">

# PHISHSCAN — Phishing Intelligence & Detection Framework

A sci-fi themed, terminal-based toolkit for **phishing awareness and detection
training**. PHISHSCAN performs static, heuristic analysis of URLs, email
headers, and domains to help you and your team recognize common phishing
patterns.

> **Safety notice:** PHISHSCAN is a defensive, educational tool. It does **not**
> guarantee that a flagged item is malicious, nor that an unflagged item is
> safe. Always verify unexpected requests for credentials or payment through
> a separate, trusted channel before acting on them. It performs no
> offensive actions — it does not send phishing emails, host fake login
> pages, or exploit anything.

---

## Features

| # | Module | What it does |
|---|--------|---------------|
| 1 | **URL Phishing Scanner** | Flags IP-based URLs, `@` redirect tricks, URL shorteners, risky TLDs, punycode, typosquatting against 20+ popular brands, sensitive keywords, and matches against a local known-phishing-domain list. Produces a 0–100 risk score. |
| 2 | **Email Header Analyzer** | Parses raw headers (paste from "Show Original" / "View Source"), checks SPF/DKIM/DMARC results, compares `From` vs `Return-Path` vs `Reply-To` domains, flags display-name spoofing and urgency language. |
| 3 | **Domain Reputation Check** | WHOIS registration age, live SSL/TLS certificate inspection, and an *optional* VirusTotal lookup (bring your own API key). |
| 4 | **Interactive Mode** | Menu-driven CLI with spinners, progress bars, and a typewriter intro. Export any session's results to JSON or CSV. |

---

## Quick Start

```bash
pip install -r requirements.txt
python main.py
```

The toolkit degrades gracefully: if an optional package (`colorama`,
`pyfiglet`, `termcolor`, `prettytable`, `python-whois`) isn't installed, that
one feature's visuals or data fall back to a plain-text equivalent instead of
crashing — you'll see a one-line notice at startup listing what's missing.

### VirusTotal (optional)

The Domain Reputation Check can enrich its report with VirusTotal community
verdicts if you provide your **own** API key (never bundled with this
project):

```bash
export PHISHSCAN_VT_API_KEY="your-key-here"      # macOS/Linux
setx PHISHSCAN_VT_API_KEY "your-key-here"         # Windows
```

Or just paste it in when prompted during a scan. Without a key, this check is
skipped and everything else still works.

---

## File Structure

```
phishscan/
├── main.py                  # Interactive CLI entry point / menu loop
├── banner.py                 # ASCII art startup banner
├── url_scanner.py             # URL heuristic risk engine
├── email_analyzer.py          # Email header / SPF-DKIM-DMARC parser
├── domain_check.py            # WHOIS + SSL + VirusTotal reputation checks
├── utils.py                   # Colors, spinners, progress bars, export helpers
├── db/
│   └── phishing_domains.txt   # Local sample known-phishing-domain list
├── assets/
│   └── phishscan.ico          # App icon for the built executable
├── requirements.txt
├── phishscan.spec              # PyInstaller build spec
└── README.md
```

---

## Building a Standalone Executable

```bash
pip install pyinstaller
pyinstaller phishscan.spec
```

This produces a single-file executable in `dist/` (`phishscan.exe` on
Windows, `phishscan` on macOS/Linux) with the phishing-domain database
bundled inside and the custom icon applied. Equivalent manual command:

```bash
pyinstaller --onefile --name phishscan --icon assets/phishscan.ico \
  --add-data "db/phishing_domains.txt:db" main.py
```

(On Windows, replace the `:` in `--add-data` with `;`.)

---

## Extending PHISHSCAN

- **Threat feed:** `db/phishing_domains.txt` is a small illustrative sample.
  For real use, wire it up to a maintained feed such as OpenPhish, PhishTank,
  or URLhaus and refresh it on a schedule.
- **Brand list:** add your organization's own domains to `POPULAR_BRANDS` in
  `url_scanner.py` to catch typosquats targeting *you* specifically.
- **New checks:** each module returns a plain dict (`score`, `verdict`,
  `flags`, …), so adding a new heuristic is just appending to the `flags`
  list and adjusting `score` — no framework changes needed.

---

## Disclaimer

This project is intended for security awareness training, blue-team
tooling, and personal email/URL hygiene checks. It is not a replacement for
a maintained enterprise email-security or web-filtering product, and its
heuristics can produce both false positives and false negatives.
