# PHISHSCAN
A futuristic CLI-based phishing detection &amp; intelligence framework with real-time URL scanning, email header analysis, and domain reputation checks.
# 🛡️ PHISHSCAN — Phishing Intelligence & Detection Framework

<p align="center">
  <img src="assets/phishscan.ico" width="150">
</p>
<p align="center">
  <b>FUTURISTIC PHISHING INTELLIGENCE & DETECTION</b><br>
  Detect. Analyze. Educate.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-yellow?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/OS-Linux%20%7C%20Windows%20%7C%20macOS-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/CLI-SciFi-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-MIT-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Phishing-Detection-brightgreen?style=for-the-badge">
</p>

---

## ⚡ ABOUT

**PHISHSCAN** is a futuristic command-line phishing detection toolkit with a sleek sci-fi interface. It combines multiple detection techniques to identify phishing URLs, spoofed emails, and malicious domains.

---

## 🧠 FEATURES

| Feature | Description |
|---------|-------------|
| 🎯 **URL Scanner** | Heuristic detection: IP hosts, `@` tricks, shorteners, typosquatting, punycode |
| 📧 **Email Analyzer** | SPF/DKIM/DMARC validation + header spoofing detection |
| 🌐 **Domain Reputation** | WHOIS age, SSL inspection, VirusTotal integration |
| 🎨 **Sci-Fi Interface** | Neon colors, spinners, progress bars, ASCII art |
| 📊 **Export Reports** | JSON/CSV output for documentation |
| 📦 **Standalone EXE** | No dependencies — run anywhere |

---

## ⚠️ WARNING NOTE

- **Educational use only** — for security awareness and authorized testing
- **Rate limiting** — avoid excessive requests
- **VirusTotal API** — optional, supply your own key via `PHISHSCAN_VT_API_KEY`

---

## 📦 INSTALLATION

### Option 1: One-Line Install (Linux/macOS)
```bash
curl -L "https://github.com/yourusername/phishscan/releases/download/v1.0/phishscan" -o phishscan && chmod +x phishscan && sudo mv phishscan /usr/local/bin/
