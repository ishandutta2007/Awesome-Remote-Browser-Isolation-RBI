# 🛡️ Awesome Remote Browser Isolation (RBI)

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Remote-Browser-Isolation-RBI?style=flat-square&logo=github&color=gold" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Remote-Browser-Isolation-RBI?style=flat-square&logo=github&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Remote-Browser-Isolation-RBI?style=flat-square&logo=github&color=red" alt="Issues" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Remote-Browser-Isolation-RBI?style=flat-square&logo=github&color=green" alt="Last Commit" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Remote-Browser-Isolation-RBI?style=flat-square&color=orange" alt="License" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Remote Browser Isolation (RBI)** market is estimated at **$1.2–1.8B ARR (2026)**, growing at ~25% CAGR driven by Zero Trust mandates, generative AI web threats, and regulatory pressure for data exfiltration prevention. The sector is **moderately concentrated**: the top 4 vendors (Cloudflare, Menlo, Island/Prisma, Netskope) control ~60% of enterprise spend, but a long tail of niche players (Seraphic, LayerX, Ericom, Authentic8) and emerging open-source engines (BrowserBox, QuantumSurf) prevent winner-take-all dynamics. Cloud-delivered RBI and enterprise browsers are converging—expect M&A to accelerate as platforms absorb isolation engines.

---

## ☁️ SaaS / Hosted Platforms

| # | Platform | Category | Starting Price (USD/yr) | Free Tier / Trial | Company Size (Revenue / Valuation) | Key Differentiator |
|---|----------|----------|-------------------------|-------------------|-----------------------------------|-------------------|
| 1 | **[Cloudflare Browser Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/)** | Cloud RBI (NVR) | $7/user/mo ($84/yr) — Cloudflare One Standard | **30-day free trial**, up to 50 users; no forever-free RBI tier | **$1.3B ARR (2024)** / **$20B market cap** | Network Vector Rendering streams draw commands, not video; ~80% bandwidth savings |
| 2 | **[Menlo Security](https://www.menlosecurity.com/)** | Cloud RBI (Full Isolation) | ~$15–20/user/mo ($180–240/yr) — Secure Cloud Browser | **30-day POC trial**, full features; no forever-free tier | **~$150M ARR (2024)** / **$675M valuation (2023 Series E)** | GigaOm Leader 2 years running; full session replay forensics |
| 3 | **[Island Enterprise Browser](https://www.island.io/)** | Enterprise Browser | ~$12–18/user/mo ($144–216/yr) | **30-day trial**, 25 users max; no forever-free tier | **~$100M ARR (2024)** / **$3B valuation (2023 Series D)** | Native Chromium fork; "Enterprise Browser for Agents" governs AI browser access |
| 4 | **[Netskope Enterprise Browser](https://www.netskope.com/)** | Enterprise Browser | ~$15–25/user/mo ($180–300/yr) — Netskope One SSE | **30-day trial**; no forever-free browser tier | **~$500M ARR (2024, SSE portfolio)** / **$7.5B valuation (2021)** | Edge Proxy (port 443 multiplexing); blocks Playwright/Puppeteer uploads via CDP interception |
| 5 | **[Palo Alto Prisma Access Browser](https://docs.paloaltonetworks.com/prisma-browser/getting-started/prisma-browser-overview)** | Enterprise Browser | Bundled with Prisma Access (~$20–30/user/mo) | **30-day trial** via Prisma Access; no standalone free tier | **PANW $8.5B ARR (FY24)** / **$110B market cap** | Embeds security in Chromium; third-party/BYOD secure access without agent |
| 6 | **[Talon (Palo Alto Networks)](https://www.paloaltonetworks.com/)** | Enterprise Browser + Sandbox | Included in Prisma SASE; standalone ~$10–15/user/mo | **30-day trial**; no forever-free tier | **Part of PANW ($8.5B ARR)** | OS-level process isolation; Talon Sandbox API for headless Chromium/CDP (AI agents) |
| 7 | **[Seraphic (CrowdStrike)](https://www.crowdstrike.com/)** | Browser Runtime Security | Bundled with Falcon; est. $5–10/user/mo add-on | **30-day Falcon trial** includes Seraphic; no standalone free tier | **CrowdStrike $3.4B ARR (FY24)** / **$80B market cap** | JS engine randomization; in-browser DLP without browser replacement |
| 8 | **[LayerX](https://layerxsecurity.com/)** | Browser Extension (RBI Alternative) | ~$8–12/user/mo ($96–144/yr) | **Free tier**: 10 users, core features forever; **14-day Pro trial** | **~$20M ARR (est. 2024)** / **$150M valuation (2022 Series B)** | Real-time extension risk scoring; AI page code analysis; no isolation overhead |
| 9 | **[Authentic8 Silo](https://www.authentic8.com/)** | Cloud Isolated Browser | ~$15–25/user/mo ($180–300/yr) | **14-day trial**, 5 users; no forever-free tier | **~$50M ARR (est.)** / **Private** | "Isolation Bypass" policy for local plugin/hardware access domains |
| 10 | **[Ericom Shield](https://www.ericom.com/)** | Cloud RBI (VDI-adjacent) | ~$12–18/user/mo ($144–216/yr) | **30-day trial**, 10 users; no forever-free tier | **~$80M ARR (est., Ericom group)** / **Acquired by Cradlepoint (Ericsson)** | Electron-based engine v43.8; OOM-triggered refresh; reduced CAPTCHA |

> **Notes**: Pricing reflects 2025–2026 public listings, vendor quotes, and analyst estimates. Most vendors require annual commits; per-seat pricing drops at 500+ seats. "Company Size" uses latest public revenue/valuation—private companies are estimates. Free tiers are **forever-free** unless labeled "trial."

---

## 🐳 Open-Source GitHub Projects

| GitHub_Stars | Project | License | Description | Stars_Badge |
|-------|---------|---------|-------------|-------------|
| ~3,900 | **[BrowserBox](https://github.com/BrowserBox/BrowserBox)** | AGPL-3.0 | Self-hosted RBI: Chromium on your server, streams to any browser. Most mature OSS RBI. Actively maintained with distro packages (Umbrel, Unraid) and GitHub Actions. **Not turnkey**—you manage scaling & hardening. | [![BrowserBox Stars](https://img.shields.io/github/stars/BrowserBox/BrowserBox?style=social&color=white)](https://github.com/BrowserBox/BrowserBox/stargazers) |
| ~1,200 | **[QuantumSurf](https://github.com/giriaryan694-a11y/QuantumSurf)** | MIT | Python RBI: headed Chromium on Xvfb → VNC → noVNC stream. Full native Chromium GUI (address bar, tabs, DevTools). Auth + rate limiting + CSRF + auto-install (amd64/arm64). **Linux only**; lighter than BrowserBox. | [![QuantumSurf Stars](https://img.shields.io/github/stars/giriaryan694-a11y/QuantumSurf?style=social&color=white)](https://github.com/giriaryan694-a11y/QuantumSurf/stargazers) |
| ~800 | **[MarinaBox](https://github.com/marina-ai/MarinaBox)** | MIT | Toolkit for isolated browser/desktop sessions, oriented to **AI agent computer-use**. Python SDK, CLI, session recording, Playwright/Selenium integration. Docker images for Apple Silicon (arm64); other archs build from source. | [![MarinaBox Stars](https://img.shields.io/github/stars/marina-ai/MarinaBox?style=social&color=white)](https://github.com/marina-ai/MarinaBox/stargazers) |
| ~600 | **[TrumanBox](https://github.com/truman-ai/TrumanBox)** | MIT | Self-hosted "browser hypervisor" for AI agents: multiple signed-in Chromium desktops on one server, single MCP endpoint. noVNC viewer, RDP, sleep/wake. ⚠️ Cookies are credentials; profiles not encrypted at rest. **Not for human RBI.** | [![TrumanBox Stars](https://img.shields.io/github/stars/truman-ai/TrumanBox?style=social&color=white)](https://github.com/truman-ai/TrumanBox/stargazers) |
| ~400 | **[StreamSpace](https://github.com/streamspace-io/StreamSpace)** | Apache-2.0 | Browser-based access to containerized apps (Firefox, Chromium, Brave) via VNC proxy. Multi-tenancy, SSO, auto-hibernation. **VDI-adjacent platform** rather than RBI-focused isolation engine. | [![StreamSpace Stars](https://img.shields.io/github/stars/streamspace-io/StreamSpace?style=social&color=white)](https://github.com/streamspace-io/StreamSpace/stargazers) |

> **Framework guidance**: For **self-hosted human RBI** → **BrowserBox** (only actively maintained, clear scope, deployment tooling). For **labs/single-user** → **QuantumSurf** (simpler, Linux-only). For **AI agent sandboxing** → **MarinaBox** (Playwright-compatible) or **TrumanBox** (multi-session, MCP-native). None match cloud RBI policy depth, SIEM/DLP/IdP federation, or vendor support.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Edit** `README.md` — follow the existing table format
3. **Include**: name, link, 1–2 sentence description, category (SaaS/OSS), pricing, free tier, company size (SaaS), GitHub_Stars (OSS)
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **RBI is not a single architecture**: Cloudflare uses **Network Vector Rendering**; Menlo isolates sessions in the cloud; Island/Prisma are full enterprise browsers with built-in isolation; Seraphic enforces security within any browser without replacement. These approaches have different UX trade-offs, compatibility profiles, and security properties.
- **Open-source RBI is infrastructure-heavy**: BrowserBox requires server management, session scaling, and security hardening. QuantumSurf is Linux-only and lighter-weight. Neither provides enterprise-grade policy engines, audit trails, or vendor support.
- **AI agent sandboxes are not RBI**: MarinaBox and TrumanBox isolate browser sessions for AI agents, not for human endpoint protection. The threat models differ—agent governance vs. web exploit containment.
- **Known limitations matter**: Cloudflare RBI has documented gaps (WebGL, streaming services, file size caps, YubiKey/WebAuthN incompatibility in Clientless mode). Ericom Shield has cookie-related issues with Chrome storage partitioning. Evaluate against your specific application requirements.

---

## 💖 Support

If this list helps you evaluate browser isolation or zero trust web access options, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your security/IT network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

> **Made for security architects, IT administrators, and developers** evaluating browser isolation and zero trust web access options.  
> Let's make browser isolation more open, honestly scoped, and operationally transparent.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Remote-Browser-Isolation-RBI&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Remote-Browser-Isolation-RBI&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Remote-Browser-Isolation-RBI&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Remote-Browser-Isolation-RBI&type=date&legend=top-left)
