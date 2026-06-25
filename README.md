<div align="center">

<img src="./assets/social-preview.png" alt="ProxyForge — working proxies, verified on your own machine" width="820">

# ProxyForge

### Scrape public proxy lists, live-test every proxy on **your own IP**, score each 0–100, and export what's actually alive.

A fast desktop **proxy scraper + checker** for Windows & macOS. No account, no card, nothing uploaded — the scan engine runs entirely on your machine.

[![Download](https://img.shields.io/badge/⬇_Download_free-38d6ff?style=for-the-badge&labelColor=0a0b0d)](https://proxyforge.dev/gh)
&nbsp;
[![Website](https://img.shields.io/badge/proxyforge.dev-0a0b0d?style=for-the-badge)](https://proxyforge.dev/gh)

![Windows & macOS](https://img.shields.io/badge/Windows%20%26%20macOS-0a0b0d?style=flat-square&logo=windows11&logoColor=38d6ff)
[![Latest release](https://img.shields.io/github/v/release/ForeverTools/proxyforge-app?style=flat-square&color=38d6ff&label=download)](https://github.com/ForeverTools/proxyforge-app/releases/latest)
![Price](https://img.shields.io/badge/free%20demo%20·%20%2429%20once-no%20subscription-38d6ff?style=flat-square)
![No account](https://img.shields.io/badge/no%20account%20·%20no%20card-2b6f7a?style=flat-square)

<img src="./assets/demo.gif" alt="ProxyForge mid-scan: alive and dead proxy rows stream in while the world map lights up and the checks-per-minute counter climbs" width="760">

</div>

---

## What it is

Free proxy lists are stale on arrival, and legacy harvesters dump thousands of mostly-dead IPs. **ProxyForge** starts from a curated, server-ranked source pool that refreshes every 6 hours, then **tests every candidate live from your own machine** against neutral endpoints — so what you export is what's actually working *right now*, scored and sorted.

- 🌍 **Live world-map scan** with a real checks-per-minute counter and alive / dead / remaining tiles — you watch the pool's true health, not a marketing number.
- 🛡️ **One 0–100 Confidence score per proxy** — fuses uptime, anonymity, latency, speed, fraud signal and your own target verdict. Sort by it, grab the best first.
- 🎯 **Test against *your* target** — one-click presets (Google, Cloudflare, Instagram…) or your own URL + success keyword give a per-proxy **PASS / FAIL** for the exact site you work.
- 🔌 **Protocols & detail** — HTTP / HTTPS / SOCKS4 / SOCKS5 (incl. IPv6), elite / anonymous / transparent tiers, GeoIP country/ASN/ISP/city, datacenter-vs-residential and blacklist flags.
- ♻️ **Local rotating endpoint** — run a loopback proxy on `127.0.0.1` with random, round-robin, rotate-every-N or sticky sessions. Point any browser, bot or scraper at it.
- 📤 **Export & push anywhere** — `ip:port`, `ip:port:user:pass`, CSV or JSON; auto-push to FTP or a webhook on a timer; one-click into Dolphin Anty, AdsPower & GoLogin.
- 🔐 **Your own private proxies too** — import paid `ip:port:user:pass` lists and ProxyForge tests, manages and runs them with full auth. One tool for free-scraped *and* paid.
- 💾 **A pool that compounds** — every working proxy is saved to a local database across sessions, so your pool grows instead of starting from zero.

> **Private by design.** Scraping and testing run 100% locally — test traffic goes from *your* IP to neutral public endpoints. Your source lists and target URLs are never uploaded. The server only publishes the shared curated source ranking.

---

## Screenshots

<div align="center">

**Live scan — world map, target testing, geo distribution**
<img src="./assets/screenshot-scan.png" alt="ProxyForge live scan view" width="760">

**Every working proxy, scored 0–100 and sorted by Trust**
<img src="./assets/screenshot-trust.png" alt="ProxyForge proxies table sorted by trust score" width="760">

</div>

---

## How it works — three steps, everything local

| | |
|---|---|
| **01 · Pull the curated pool** | Hit **Start scan** and ProxyForge pulls from a server-ranked source list that self-refreshes every 6 hours. Or add your own lists / paste a raw dump to test directly. |
| **02 · Test live on your IP** | Every candidate is checked on your machine against neutral endpoints — the map lights up, the CPM counter climbs, ALIVE rows stream in green. Nothing is faked server-side. |
| **03 · Filter, export, automate** | Filter by protocol, anonymity, geo and latency. Export to `ip:port`, CSV, JSON, push to FTP / webhook / antidetect browser, or run the local rotating endpoint. |

---

## Download

<div align="center">

### [⬇ Download ProxyForge — free](https://proxyforge.dev/gh)

</div>

| Platform | File | Notes |
|---|---|---|
| **Windows** | `.exe` · 64-bit · ~26 MB single binary | First launch may show *"Windows protected your PC"* → **More info → Run anyway**. Not code-signed yet; scan it on [VirusTotal](https://www.virustotal.com/) if you like. |
| **macOS** | `.zip` · universal (Apple Silicon + Intel) · manual install | One quick first-launch step (Gatekeeper), then you're scanning. See the [macOS install guide](https://proxyforge.dev/mac.html). |

**Prefer GitHub?** The exact same production builds are mirrored on **[Releases](https://github.com/ForeverTools/proxyforge-app/releases/latest)** — download `ProxyForge.exe` or `ProxyForge-mac.zip` directly.

No account. No card. No telemetry.

---

## Free vs Pro

The demo isn't crippled — **it's the real engine.** The free tier reveals the **first 30 working proxies** and lets you test live against your target, so you prove the tool works before paying a cent.

| | Free | **Pro** |
|---|:---:|:---:|
| Real scan engine + live testing | ✓ | ✓ |
| Working proxies revealed | first 30 | **unlimited** |
| 0–100 Confidence score | ✓ | ✓ |
| Filters, sorting, grouped exports | basic | **full** |
| SOCKS5 export | — | ✓ |
| Scheduled automation (re-test + push) | — | ✓ |
| Local rotating endpoint (`127.0.0.1`) | — | ✓ |
| Antidetect export (Dolphin / AdsPower / GoLogin) | — | ✓ |
| Multi-target testing | — | ✓ |

**Pro is a one-off `$29`** — pay once with crypto (BTC / ETH / SOL / USDT) or take the free offer path. **No subscription.** The unlock is device-bound and movable between your machines.

---

## FAQ

<details>
<summary><b>Is ProxyForge a virus? My AV / SmartScreen flagged it.</b></summary>

No. It's an unobfuscated Go binary you can scan on [VirusTotal](https://www.virustotal.com/) before running. It isn't code-signed yet, so SmartScreen may show *"Windows protected your PC"* on first launch — click **More info → Run anyway**. An AV quarantine is a generic heuristic false-positive on a new unsigned binary; restore or whitelist it. Signed builds will follow.
</details>

<details>
<summary><b>Do you see my proxies, my targets, or my IP?</b></summary>

No. Scraping and testing run 100% locally — test traffic goes from your IP to neutral public endpoints. Your source lists and target URLs are never uploaded. The server only publishes the shared curated source ranking.
</details>

<details>
<summary><b>Where does the curated pool come from?</b></summary>

A separate server continuously scrapes, tests and ranks public proxy sources, then republishes the ranked list every 6 hours. ProxyForge starts every scan from that triaged list, which is why the alive rate beats grabbing raw lists yourself.
</details>

<details>
<summary><b>Why crypto (or an offer)? Can I pay with a card?</b></summary>

No cards by design — they bring chargebacks, fraud fees and stored payment data. BTC / ETH / SOL / USDT is confirmed on-chain and the unlock issues automatically. Or take the free offer path instead.
</details>

<details>
<summary><b>Can I use my own paid proxies?</b></summary>

Yes. Import `ip:port:user:pass` lists and ProxyForge tests, scores, manages and runs them with full HTTP & SOCKS5 authentication — alongside the free-scraped pool.
</details>

---

## Who it's for

Multi-accounting · media buying · sneaker/ticket cops · web scraping & data extraction · QA & geo-testing · OSINT. If you've ever burned an afternoon babysitting a dead proxy list, this is the tool.

## Links

- 🌐 **Website:** [proxyforge.dev](https://proxyforge.dev/gh)
- 📖 **Guide:** [proxyforge.dev/guide.html](https://proxyforge.dev/guide.html)
- 🗒️ **Changelog:** [proxyforge.dev/changelog.html](https://proxyforge.dev/changelog.html)
- 💬 **Support:** [support@proxyforge.dev](mailto:support@proxyforge.dev)

---

<sub>ProxyForge is proprietary freeware (closed-source). This repository hosts the public listing, documentation and release links; the application binary is distributed from [proxyforge.dev](https://proxyforge.dev/gh). © ProxyForge. Use proxies responsibly and in line with the terms of the sites you access.</sub>
