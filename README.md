# YUNCTF

> A free CTF website — 11 Docker labs, browser-based Cloud Kali, a subdomain service, and 68 security tools. Built in public.

[Live site](https://yunctf.top/) · [Intro](https://yunctf.top/intro.html) · [Toolbox](https://yunctf.top/tools.html) · [GitHub](https://github.com/YUNCTFcode)

![YUNCTF](https://yunctf.top/assets/og-cover.png)

YUNCTF is a small, self-hosted cloud CTF range. Register with an email code, open the console, and practice in real Docker labs — no local setup, no paid plan. It is a personal project, not a commercial platform, and it is built in public.

## What's inside

- **11 Docker labs** — Web (IDOR, SSRF, Session, Role Chain), Pwn (heap overflow), Crypto (RSA Wiener), Reverse, Format String, and Obfuscation. One isolated container per lab, per-user flags.
- **Cloud Kali** — a per-user Kali terminal rendered in the browser. Commands run in a real container; files persist in a personal volume. Up to 2 instances run at once.
- **WMT subdomains** — a subdomain redirect service: pick a prefix, pick a suffix, set a target URL, visit the subdomain and get a 302. New applications are currently paused; the `.wmt.yunctf.top` and `.site.yunctf.top` suffixes are being wired up.
- **Toolbox** — 68 security and development tools: Fastboot / ADB, VPN, Python, Java, C++, reverse engineering, cryptography, and more. Official and third-party sources are labelled separately.
- **FIELDWORK** — an independent three-page site at `site.yunctf.top`, with its own dark design, sharing the same backend.
- **Demo subdomain** — `demo.yunctf.top`, a fixed verification page for wildcard DNS, TLS, and Host routing.

### Status at a glance

| Part | Status |
| --- | --- |
| Registration, login, console, 11 labs | Open |
| Cloud Kali | Open, max 2 concurrent |
| Toolbox (68 tools) | Open |
| FIELDWORK / demo subdomain | Open |
| WMT new applications | Under construction |
| `xxx.wmt.yunctf.top` / `xxx.site.yunctf.top` | Backend ready; Cloudflare zones + certs pending |

## Architecture

Two old PCs, one Cloudflare Tunnel, and no Kubernetes:

```text
Browser
  │
  ▼
Cloudflare (DNS / TLS / Tunnel)
  │
  ▼
Edge PC  ── forwarder ──▶  Backend PC
                            ├─ Python stdlib HTTP backend + SQLite
                            ├─ static frontend
                            ├─ Docker ranges (11 labs)
                            ├─ Cloud Kali (ttyd + WebSocket proxy)
                            └─ WMT / demo / FIELDWORK hosts
```

- **Backend:** Python standard library HTTP server, SQLite, no third-party web framework.
- **Frontend:** static HTML / CSS / JavaScript.
- **Labs + Kali:** Docker images built from `lab/`; Cloud Kali uses ttyd behind a WebSocket proxy.
- **Edge:** Cloudflare Tunnel for public HTTPS, plus a small TCP forwarder on the current PC.
- **Auth:** email verification code, local captcha, HMAC-hashed codes, HttpOnly sessions. UID format: `YUN-XXXXXX-CCCC`.
- **Host routing:** one backend serves the main site, the WMT portal, the demo page, FIELDWORK, and claimed subdomains based on the `Host` header.

No Kubernetes, no cloud server, no third-party web framework. It is intentionally small enough to take apart and understand.

## Run locally

Requirements: Python 3.12+, Docker Desktop (for the labs and Cloud Kali). Cloudflare Tunnel is optional for local use.

```powershell
git clone https://github.com/YUNCTFcode/yunctf-site.git
cd yunctf-site
python -m venv .venv
.\.venv\Scripts\Activate.ps1
copy backend\config.example.json backend\config.json
python server.py
```

Open `http://localhost:8000`.

Configure email in `backend/config.json`; for local development you can set `"dev_mode": true` to return the verification code in the API response. Do not commit `backend/config.json` or `data/`.

Build the Docker images:

```powershell
docker build -t yunctf-lab:latest -f lab/Dockerfile lab
docker build -t yunctf-kali:latest -f lab/kali.Dockerfile lab
```

Project layout:

```text
backend/        app.py, uid.py, config.example.json
assets/         frontend CSS/JS and images
lab/            Dockerfiles and lab server
scripts/        startup and edge helpers
*.html          landing, console, tools, WMT, demo, FIELDWORK
robots.txt      crawl rules
sitemap*.xml    public sitemaps
```

## Notes, license, author

YUNCTF is a personal project: no SLA, no enterprise support, no guarantee that every feature stays unchanged. Use it for authorized security practice only; do not attack systems you do not own or have permission to test.

The new WMT application flow is paused while the two multi-level suffixes are finished. Existing `xxx.yunctf.top` redirects keep working. WMT only performs 302 redirects; it is not a page-hosting service.

License: **MIT** — see [`LICENSE`](LICENSE). The code is free to use, modify, and redistribute with attribution.

Built in public by [YUNCTFcode](https://github.com/YUNCTFcode). Read the Chinese introduction: [YUNCTF：一个不想当小透明的云靶场](https://yunctf.top/intro.html).

> If you're building something small: put it online first. Perfect can wait.
