# PhishGuard — URL Threat Analyzer

A cybersecurity tool that analyzes URLs for phishing indicators using rule-based logic and string algorithms. Built as a single-file HTML/CSS/JS application — no dependencies, no build step, no server required.

![PhishGuard](https://img.shields.io/badge/type-cybersecurity--tool-00d4ff?style=flat-square) ![HTML](https://img.shields.io/badge/built%20with-HTML%2FJS-00ff9d?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

## Features

- **8 detection layers** — protocol, IP usage, subdomain depth, TLD reputation, brand mimicry, typosquatting, keyword analysis, URL length
- **Risk score 0–100** with visual meter and verdict (Safe / Suspicious / High Risk)
- **Levenshtein distance** algorithm for typosquat detection
- **Domain breakdown** — protocol, domain, subdomain, TLD parsed visually
- **Zero dependencies** — pure HTML + CSS + JS, works offline

## Detection Methods

| Check | Description | Weight |
|-------|-------------|--------|
| HTTPS Check | Detects HTTP-only connections | 15 pts |
| IP Address | Flags raw IP address usage | 20 pts |
| Subdomain Depth | Detects deep nested subdomains | 15 pts |
| Suspicious TLD | Checks .xyz, .tk, .cf, .pw, etc. | 10 pts |
| Brand Mimicry | Detects brands in subdomain (PayPal, Amazon…) | 20 pts |
| Typosquatting | Levenshtein distance ≤ 2 from known brands | 15 pts |
| Keyword Analysis | Blacklist of 20+ phishing path keywords | 10 pts |
| URL Length | Flags URLs over 100 characters | 5 pts |

## Usage

### Option 1 — Direct (no setup)
Just open `index.html` in any browser.

### Option 2 — GitHub Pages
1. Fork or clone this repo
2. Go to **Settings → Pages → Source: main branch → / (root)**
3. Your site will be live at `https://yourusername.github.io/phishing-detector`

### Option 3 — Local server
```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

## Project Structure

```
phishing-detector/
└── index.html    # Complete app (HTML + CSS + JS)
└── README.md
```

## Tech Stack

- **Vanilla JavaScript** — no frameworks
- **Levenshtein distance** — custom implementation for typosquat detection
- **CSS animations** — scanline overlay, fade-up reveals, ring meter
- **Google Fonts** — Share Tech Mono + Rajdhani

## Academic Context

Built as part of B.Tech CSE (Cybersecurity) coursework. Demonstrates applied concepts from:
- String matching algorithms
- Heuristic-based classification
- Web security threat modeling
- Frontend development

## Author

**Rajit** — B.Tech CSE (Cybersecurity)

---

*This tool uses rule-based heuristics and is not a substitute for enterprise threat intelligence feeds. For production use, integrate with services like VirusTotal or Google Safe Browsing API.*
