# Awesome-Remote-Browser-Isolation-RBI

# Top Remote Browser Isolation (RBI) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Browser Isolation, Zero Trust Web Access & Self-Hosted RBI Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Remote Browser Isolation (RBI)**. These tools execute web content in a remote or containerized browser—away from the user's endpoint—so that malicious code, zero-day exploits, and phishing payloads never reach the local device. The category spans cloud-delivered isolation (Cloudflare, Menlo), enterprise browsers with isolation built in (Island, Prisma Browser), and self-hosted RBI engines for organizations that need full control.

**Examples** include Cloudflare Browser Isolation, Island, Menlo Security, Talon, Seraphic, LayerX, Authentic8 Silo, Ericom Shield, Palo Alto Prisma Access Browser, Netskope, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where the open-source landscape is **thin and uneven**. **BrowserBox** is the most mature self-hosted RBI project (AGPL-3.0, ~3,900 stars) and streams a real Chromium session to any web browser . **QuantumSurf** offers a simpler VNC-based isolation stream . **MarinaBox** and **TrumanBox** target AI agent sandboxing rather than human RBI . No open-source project matches the cloud scale, policy depth, or enterprise integrations of Cloudflare or Menlo—self-hosting RBI is an infrastructure project, not a turnkey deployment.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Browser Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/)**  
  Network Vector Rendering (NVR) streams drawing instructions rather than video, reducing bandwidth. Supports one active window per session, requires HTTPS, and has known limitations: WebGL may not function, Netflix/Spotify Web Player unavailable, H.265/HEVC unsupported, and file downloads capped at ~512 MB per session . Clientless Web Isolation does not support YubiKey or WebAuthN .

- **[Island (Enterprise Browser)](https://www.island.io/)**  
  Chromium-based enterprise browser with native isolation and governance, including a dedicated **Enterprise Browser for Agents** that governs AI agent browser access with per-agent policies, read-only mode on sensitive systems, credential isolation, and user/agent event attribution . Named a Customers' Choice in the 2026 Gartner Peer Insights for Secure Enterprise Browsers .

- **[Menlo Security](https://www.menlosecurity.com/)**  
  Cloud-delivered Secure Enterprise Browser with fully off-device session isolation. Recognized as a Leader and Fast Mover in the GigaOm Radar for Secure Enterprise Browsing for the second consecutive year, with strengths in Zero Trust policy enforcement, cloud-native processing, and full session replay for forensics . Alliance Bank case study cites real-time protection without endpoint agents or browser changes .

- **[Talon (Palo Alto Networks)](https://www.paloaltonetworks.com/)**  
  Enterprise browser security with local isolation using OS-level process isolation, containerization (Docker, Windows Containers), and a wrapping mechanism that intercepts application I/O . Acquired by Palo Alto Networks; the Talon Sandbox API also provides headless Chromium control via CDP for AI agents, but this is a separate sandbox product rather than the RBI browser itself .

- **[Seraphic (CrowdStrike)](https://www.crowdstrike.com/)**  
  Browser runtime security that enforces Zero Trust **within any browser** without forcing a browser replacement. Randomizes the JavaScript engine to stop session hijacking and man-in-the-browser attacks, with in-session data loss prevention. CrowdStrike announced intent to acquire Seraphic in January 2026 to integrate browser-native protection into Falcon .

- **[LayerX](https://layerxsecurity.com/)**  
  Browser extension-based security that positions itself as an **RBI alternative**, arguing RBI disrupts user experience while LayerX protects against web and identity threats without isolation overhead. Provides real-time risk classification for browser extensions, AI-based page code analysis, and BYOD/contractor access control .

- **[Authentic8 Silo](https://www.authentic8.com/)**  
  Cloud-based isolated browser (Silo for Safe Access) with an **Isolation Bypass** policy that lets administrators designate specific domains to launch in the user's local browser rather than the isolated environment—useful for sites requiring local plugins or hardware access, but with the security trade-off of bypassing isolation for those domains .

- **[Ericom Shield](https://www.ericom.com/)**  
  Remote browser isolation with a cloud release (26.100.2004) that includes OOM-triggered refresh to prevent client freezes, an updated Electron-based RBI engine (v43.8.4), reduced CAPTCHA frequency, and fixes for copy/paste in protected mode and WhatsApp Web disconnections. Known issues include cookie-related errors on Outlook Web App due to Chrome storage partitioning changes .

- **[Palo Alto Prisma Access Browser](https://docs.paloaltonetworks.com/prisma-browser/getting-started/prisma-browser-overview)**  
  Enterprise browser (Chromium-based) that embeds security directly in the browser for managed and unmanaged devices. Use cases include third-party/BYOD access, temporary secure access during transitions, and sensitive data handling. Mitigates phishing, malware, eavesdropping, and data exfiltration while retaining Chrome's familiar interface .

- **[Netskope Enterprise Browser](https://www.netskope.com/)**  
  Enterprise browser with native Edge Proxy support (HTTPS port 443 multiplexing) for restricted networks, strict SSL interception protection, and **file upload controls** that intercept standard file pickers, drag-and-drop, and CDP-initiated downloads (blocking Playwright/Puppeteer uploads). Policy decisions are evaluated per user, application, and URL context .

## Open-Source GitHub Projects

- **[BrowserBox](https://github.com/BrowserBox/BrowserBox)**  
  Self-hosted remote browser isolation (AGPL-3.0, ~3,900 stars): Chromium runs on your server and streams sessions to any web browser. The most mature open-source RBI project, actively maintained with distribution packages, demo apps, and integrations for Umbrel, Unraid, and GitHub Actions . **Not a turnkey enterprise product**—you manage the server infrastructure, session scaling, and security hardening.

- **[QuantumSurf](https://github.com/giriaryan694-a11y/QuantumSurf)**  
  Python-based RBI that runs a headed Chromium on Xvfb, mirrors it via VNC, and streams to the browser using noVNC. Provides the full native Chromium GUI (address bar, tabs, DevTools) rather than CDP screenshots. Includes authentication with rate limiting, CSRF protection, auto-install of Chromium for amd64/arm64, and stack monitoring . **Linux only**; lighter than BrowserBox but less hardened for multi-tenant enterprise use.

### Additional Strong Open-Source Options

- **MarinaBox** — MIT-licensed toolkit for isolated browser and desktop sessions, oriented toward **AI agent computer-use tasks** rather than human RBI. Provides Python SDK, CLI, session recording, and Playwright/Selenium integration. Docker images are built for Apple Silicon (arm64); other architectures require building from source .
- **TrumanBox** — Self-hosted "browser hypervisor" for AI agents: multiple isolated, signed-in Chromium desktops on one server with a single MCP endpoint. Includes noVNC viewer, RDP access, sleep/wake, and a warning that cookies are credentials and profiles are not encrypted at rest . Not an RBI product for human web browsing.
- **StreamSpace** — Browser-based access to containerized applications (including Firefox, Chromium, Brave) via VNC proxy, with multi-tenancy, SSO, and auto-hibernation. A VDI-adjacent platform rather than an RBI-focused isolation engine .

**Frameworks for building custom systems**: For a **self-hosted RBI for human users**, **BrowserBox** is the primary choice—it is the only open-source project with active maintenance, a clear RBI scope, and deployment tooling . **QuantumSurf** is a simpler alternative for single-user or lab scenarios but lacks BrowserBox's maturity and distribution ecosystem . For **AI agent browser isolation**, **MarinaBox** (Docker-based, Playwright-compatible) and **TrumanBox** (multi-session, MCP-native) address a different threat model—governing agent actions rather than protecting human endpoints from web exploits . None of these provide the cloud scale, policy engine depth, or enterprise integrations (SIEM, DLP, IdP federation) of Cloudflare, Menlo, or Island.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **RBI is not a single architecture**: Cloudflare uses Network Vector Rendering ; Menlo isolates sessions in the cloud ; Island and Prisma Browser are full enterprise browsers with built-in isolation ; Seraphic enforces security within any browser without replacement . These approaches have different UX trade-offs, compatibility profiles, and security properties.
- **Open-source RBI is infrastructure-heavy**: BrowserBox requires server management, session scaling, and security hardening . QuantumSurf is Linux-only and lighter-weight . Neither provides enterprise-grade policy engines, audit trails, or vendor support.
- **AI agent sandboxes are not RBI**: MarinaBox and TrumanBox isolate browser sessions for AI agents, not for human endpoint protection . The threat models differ—agent governance vs. web exploit containment.
- **Known limitations matter**: Cloudflare RBI has documented gaps (WebGL, streaming services, file size caps, YubiKey/WebAuthN incompatibility in Clientless mode) . Ericom Shield has cookie-related issues with Chrome storage partitioning . Evaluate against your specific application requirements.

---

**Made for security architects, IT administrators, and developers evaluating browser isolation and zero trust web access options.**  
Let's make browser isolation more open, honestly scoped, and operationally transparent.
