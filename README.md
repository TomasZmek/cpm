# CPM - Caddy Proxy Manager

<p align="center">
  <img src="web/static/img/logo.svg" alt="CPM Logo" width="200">
</p>

<p align="center">
  <strong>🚀 Lightweight web UI for managing Caddy reverse proxy</strong><br>
  Wildcard SSL • Auto-detection • One-click migration
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.8.2-blue" alt="Version">
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?logo=go" alt="Go">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?logo=docker" alt="Docker">
  <img src="https://img.shields.io/badge/platforms-amd64%20%7C%20arm64-lightgrey" alt="Platforms">
  <img src="https://img.shields.io/badge/image_size-~6MB-green" alt="Image Size">
</p>

---

## 📸 Screenshots

<p align="center">
  <img src="img/modern/dashboard.png" alt="CPM Dashboard" width="800">
  <br><em>Dashboard — backend status, alerts, certificates, quick actions</em>
</p>

<p align="center">
  <img src="img/modern/proxy-rules.png" alt="CPM Proxy Rules" width="800">
  <br><em>Proxy Rules — backend status, tags, wildcard certificates</em>
</p>

<p align="center">
  <img src="img/modern/dashboard-dark.png" alt="CPM Dashboard (dark mode)" width="800">
  <br><em>Modern theme in dark mode</em>
</p>

<p align="center">
  📷 <a href="img/README.md"><strong>More screenshots</strong></a> — rule editor, certificates, Docker discovery, logs, settings; Modern and Classic themes
</p>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📊 **Dashboard** | System overview, stats, alerts, backend status (running / stopped / reachable), quick actions |
| 🔀 **Proxy Rules** | Visual editor for reverse proxy rules, container picker; changes Caddy rejects are rolled back automatically |
| 📥 **Caddyfile Import** | Import existing site blocks (lossless, with backup and rollback) |
| 🔐 **Wildcard SSL** | Manage wildcard certificates with DNS challenge |
| ⚙️ **Snippets** | Cloudflare DNS, security headers, rate limiting, basic auth with user management |
| 📜 **Certificates** | SSL overview with expiration warnings, bulk renewal |
| 📄 **Logs** | Access log of requests per rule (status, latency, client) with 24 h stats, plus parsed Caddy logs with level filter and search |
| 👥 **Multi-User** | Role-based access (Admin, Editor, Viewer) |
| 💾 **Backup** | Full config backup & restore |
| 🏠 **Internal-only** | Restrict sites to internal network only |
| 🎨 **Themes** | Classic or Modern (light/dark, accent colours); works on phones and tablets |
| 🌐 **i18n** | English, Czech & Korean |
| 📋 **Templates** | 17+ pre-configured service templates |
| 🐳 **Docker Auto-Discovery** | Containers per Docker host, paired with rules by host IP + published port, one-click rule creation |
| 🧩 **Modules** | Extend CPM from the admin UI: Docker (local) and **Dockhand** (containers on all your Docker hosts) |

---

## 🚀 Quick Start

### Docker Hub / GitHub

```bash
# Multi-arch image also on GitHub Container Registry: ghcr.io/tomaszmek/cpm:3.8.2
# Offline packages (docker load -i …): https://github.com/TomasZmek/cpm/releases
docker pull perteus/caddy-ui:3.8.2
docker pull perteus/caddy-ui:latest
```

Test builds of the development branch (not for production): `perteus/caddy-ui:develop`, or a specific build `perteus/caddy-ui:develop-<commit>` — see the [develop pre-release](https://github.com/TomasZmek/cpm/releases/tag/develop).

### Docker Compose (Recommended)

```yaml
version: '3.8'

services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy_proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy-config:/etc/caddy
      - ./caddy-data:/data

  cpm:
    image: perteus/caddy-ui:3.8.2
    container_name: cpm
    ports:
      - "8501:8501"
    environment:
      - CONTAINER_NAME=caddy_proxy
      - DEFAULT_IP=192.168.1.100
    volumes:
      - ./caddy-config:/caddy-config
      - ./caddy-data:/caddy-data
      - /var/run/docker.sock:/var/run/docker.sock
```

### With Cloudflare DNS Challenge (Wildcard SSL)

```yaml
services:
  caddy:
    image: serfriz/caddy-cloudflare:latest
    container_name: caddy_proxy
    environment:
      - CF_API_TOKEN=${CF_API_TOKEN}
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy-config:/etc/caddy
      - ./caddy-data:/data

  cpm:
    image: perteus/caddy-ui:3.8.2
    container_name: cpm
    privileged: true  # Required for Synology
    ports:
      - "8501:8501"
    environment:
      - CONTAINER_NAME=caddy_proxy
      - DEFAULT_IP=192.168.1.100
    volumes:
      - ./caddy-config:/caddy-config
      - ./caddy-data:/caddy-data
      - /var/run/docker.sock:/var/run/docker.sock
```

---

## 🧩 Modules

Modules extend CPM without code changes. Open **Settings → Modules** (admin) to enable, configure or disable them — the settings are stored in `caddy-config/modules.json` and removed again when a module is disabled. No restart needed.

| Module | What it does |
|--------|--------------|
| 🐳 **Docker (local)** | Reads containers from the mounted Docker socket. Set **Docker host IP** to the LAN address of the machine Docker runs on (e.g. your NAS) so rules like `192.168.1.10:8080` are matched to the container publishing that port. |
| ⚓ **Dockhand** | Reads containers of all [Dockhand](https://dockhand.pro) environments — the local host and remote hosts via Hawser — through Dockhand's API (URL + API token). Each environment's host IP comes from its *Public IP* in Dockhand. |

**Dockhand setup:** URL of Dockhand (e.g. `http://192.168.1.10:3866`) and an API token from Dockhand → Profile → API tokens (only needed when Dockhand authentication is on — recommended, otherwise Dockhand's API is open to the whole network). Set a *Public IP* for each environment in Dockhand → Settings → Environments, or enter `ID=IP` pairs in the module.

With a container source enabled, CPM shows for every proxy rule whether its backend is **running / stopped** (with container name and host) or, for targets no module knows, **reachable / unreachable** (TCP check). Containers are refreshed in the background every 30 s.

Writing your own module or building CPM with extra modules (`--build-arg CPM_MODULES=…`): see [docs/modules.md](docs/modules.md).

---

## 🔐 Wildcard SSL Setup

1. **Navigate to Settings → Wildcard SSL**
2. **Add your domain** (e.g., `zrnek.cz` for `*.zrnek.cz`)
3. **Select provider** (Cloudflare) and configure API token
4. **Migrate existing sites** - CPM will offer to update all matching sites

When creating new proxy rules, CPM automatically detects if a wildcard certificate is available and pre-selects it.

### How it works

CPM generates TLS snippets in `snippets.caddy`:

```
(wildcard-tls-zrnek-cz) {
    tls {
        dns cloudflare {env.CF_API_TOKEN}
    }
}
```

Sites using wildcard import this snippet:
```
adguard.zrnek.cz {
    import wildcard-tls-zrnek-cz
    import cloudflare_dns
    reverse_proxy 192.168.1.100:3000
}
```

---

## ⚙️ Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | HTTP port | `8501` |
| `CONTAINER_NAME` | Caddy container name | `caddy` |
| `CADDY_CONFIG_PATH` | Path to Caddy config | `/caddy-config` |
| `CADDY_DATA_PATH` | Path to Caddy data | `/caddy-data` |
| `DEFAULT_IP` | Default target IP for new rules | `192.168.1.1` |
| `THEME` | Default UI theme (`classic` or `modern`); users can switch in Settings | `classic` |
| `TRUSTED_PROXIES` | Reverse proxies (e.g. Caddy) whose `X-Forwarded-*` headers are trusted: `private`, `loopback`, IPs/CIDRs (comma-separated), or `none` | `private,loopback` |
| `TRUSTED_ORIGINS` | Extra origins allowed to submit forms, e.g. `https://cpm.example.com` (when the proxy cannot be trusted) | – |
| `CF_API_TOKEN` | Cloudflare API token (for wildcard SSL) | - |
| `CPM_DEV` | Development: reload templates from disk on every request (`true`/`false`) | `false` |

---

## 📁 Folder Structure

```
caddy-config/
├── Caddyfile              # Main config (managed by CPM)
├── snippets.caddy         # Shared snippets + wildcard TLS (auto-generated)
├── sites/
│   ├── wildcard/          # Wildcard site handle blocks
│   │   └── *.domain.caddy
│   └── standard/          # Standard domain {} blocks
│       └── domain.caddy
└── pages/                 # Custom error pages (optional)
    ├── 403.html
    └── 404.html

caddy-data/
└── caddy/
    └── certificates/      # SSL certificates (auto-managed)
```

---

## 🔧 Synology NAS Setup

For Synology Docker, use `privileged: true` to allow Docker socket access:

```yaml
cpm:
  image: perteus/caddy-ui:3.8.2
  privileged: true
  volumes:
    - /volume1/docker/caddy-config:/caddy-config
    - /volume1/docker/caddy-data:/caddy-data
    - /var/run/docker.sock:/var/run/docker.sock
```

Then set the NAS address (e.g. `192.168.1.10`) as **Docker host IP** in Settings → Modules → Docker (local). Inside a container CPM cannot see the host's LAN IP itself; it suggests the address you opened CPM on.

---

## 📚 API

The API uses the same login session as the UI; POST requests also need the CSRF token (`X-CSRF-Token` header).

```bash
GET  /api/v1/sites    # List all proxy rules
GET  /api/v1/status   # Caddy status
POST /api/v1/reload   # Reload Caddy configuration
```

---

## 🏗️ Building from Source

```bash
# Prerequisites: Go 1.27

git clone https://github.com/TomasZmek/cpm.git
cd cpm

# Build
go build -o cpm ./cmd/cpm

# Run
./cpm
```

### Docker Build

```bash
docker build -t perteus/caddy-ui:3.8.2 --no-cache .
docker push perteus/caddy-ui:3.8.2
docker push perteus/caddy-ui:latest
```

---

## 📝 Version History

| Version | Date | Notes |
|---------|------|-------|
| **3.8.2** | 2026-12-19 | 🔒 Security update — Go 1.27.5, x/net, x/crypto, Fiber 3.8.0 and other module updates |
| **3.8.1** | 2026-12-04 | 🔐 Basic auth users in the UI, rejected config changes rolled back; Go 1.27.4 |
| **3.8.0** | 2026-11-17 | 🗒️ Notes for rules, change your own password, plural forms, CI; OpenTelemetry security update |
| **3.7.1** | 2026-11-11 | 🐛 Bug fixes — saving a rule no longer changes its imports, form errors shown in the form, delete on rule detail |
| **3.7.0** | 2026-11-10 | 📝 Access log per rule — requests, status and response times for each rule; Fiber v3 |
| **3.6.0** | 2026-11-10 | ⚓ Dockhand module — backend status and discovery for containers on all Docker hosts |
| **3.5.1** | 2026-11-10 | 🔒 Security patch — Go 1.26.10, fasthttp, compress, x/crypto (31 known vulnerabilities fixed) |
| **3.5.0** | 2026-11-09 | 🧩 Modules, backend status for IP rules, discovery per host, host IP detection fix |
| **3.4.1** | 2026-11-09 | 🔐 Certificate backups & restore, renewal that really renews, Restart Caddy button |
| **3.4.0** | 2026-10-08 | 🎨 Modern theme, Caddyfile import, logs viewer, mobile layout, role enforcement & security hardening |
| **3.3.1** | 2026-06-17 | 🔒 Security patch — Go 1.26.4 (CVE-2026-42504, CVE-2026-27145, CVE-2026-42507) |
| **3.3.0** | 2026-06-13 | 🌐 i18n refactor — PO/MO format, Korean language, plural support infrastructure |
| **3.2.0** | 2026-05-31 | 🐳 Docker Auto-Discovery — automatic container detection, multi-host support |
| **3.1.3** | 2026-05-30 | 🔒 Security patch — x/crypto CVE fixes, moby/moby/client |
| **3.1.2** | 2026-05-16 | 🔒 Security fixes, refactoring |
| **3.1.1** | 2026-05-16 | 🔒 Security update, Go 1.26, multi-platform (amd64/arm64) |
| **3.1.0** | 2026-01 | 🔐 Wildcard refactor, new architecture |
| **3.0.2** | 2026-01 | 🐛 Wildcard TLS fix, parser fix, 405 fix |
| **3.0.1** | 2026-01 | 🔐 Wildcard SSL, migration tools, UI improvements |
| **3.0.0** | 2026-01 | 🎉 Complete Go rewrite (794MB → 6MB) |
| 2.2.1 | 2025-12 | Python version (deprecated) |

### v3.8.2 - Security update
- 🔒 Go 1.27.5 (6 vulnerabilities in `net/http`, `encoding/json`, `mime/multipart`), `x/net` 0.65.0, `x/crypto` 0.62.0
- 🔧 Fiber 3.8.0, Docker client 0.6.4, OpenTelemetry 1.48.0 and other module updates
- 🔧 CI pins the exact Go patch release

### v3.8.1 - Basic auth users & safe config changes
- ✅ **Basic auth users in the UI** — add users, set a new password and remove users in Snippets → Basic Authentication (#41)
- 🐛 **Changes Caddy rejects are rolled back** — rules, snippets, wildcard domains, fallback and imports restore the previous configuration instead of leaving an invalid file (#23)
- 🔧 Config files written atomically (temp file + rename)
- 🔒 Go 1.27.4, x/crypto 0.59.0, Docker client and other module updates

### v3.8.0 - Rule notes
- ✅ **Notes for rules** — optional multi-line note in the rule form, shown in the rules list and on the detail, found by the search
- ✅ **Change your own password** in Settings → General (every role); your other sessions are signed out
- 🌐 Counts are grammatically correct (*1 pravidlo / 3 pravidla / 5 pravidel*)
- 🔒 OpenTelemetry 1.47.0 (GHSA-q7gw-24fr-5p69), GitHub Actions pinned to commits
- 🔧 CI on every pull request (gofmt, vet, tests, govulncheck, Docker build), Dependabot

### v3.7.1 - Bug fixes
- 🐛 **Saving a rule from the form** no longer adds `import cloudflare_dns` or removes custom imports (e.g. `import logging`)
- 🐛 **Rule form errors** (domain already used, missing port, …) are shown in the form, the input stays
- 🐛 **Delete** on the rule detail page works; errors of certificate/rule actions and of backup restore without a file are shown as messages
- 🐛 Wildcard domains with a hyphen on migrated rules; Modern theme opens IP targets in *IP address* mode
- 📸 New screenshots of both themes

### v3.7.0 - Access log per rule
- ✅ **Access log** — turn it on in Settings → Logs; Caddy writes every request to `/data/cpm-logs/access.log` (Caddy data volume, no compose change), rotated by size, optional IP masking
- ✅ **Logs → Requests** — requests per rule with status, response time, size and client, filters and 24 h stats; 📝 on each rule opens its requests
- ✅ **Do not log** a rule or selected paths (e.g. `/health*`), works for wildcard rules too
- 🔧 **Fiber v3**, CSRF that works behind Caddy (`TRUSTED_PROXIES` / `TRUSTED_ORIGINS`), flash messages in any language
- 🐛 Rules search and tag filter, "Download backup", password-change message, return to the previous page on a non-standard port

### v3.6.0 - Dockhand module
- ✅ **Dockhand module** — reads containers of all environments managed by [Dockhand](https://dockhand.pro) (local host and remote hosts via Hawser), so backend status and Docker discovery cover every machine
- ✅ Host IP per environment from Dockhand's *Public IP* (or `ID=IP` in the module settings)
- ✅ Containers reported by several modules are shown once
- 🧪 Test builds of the develop branch: `perteus/caddy-ui:develop` (never `latest`)

### v3.5.0 - Modules & backend status
- ✅ **Modules** — enable, configure and disable extensions in Settings → Modules; settings live in `caddy-config/modules.json` ([docs/modules.md](https://github.com/TomasZmek/cpm/blob/main/docs/modules.md))
- ✅ **Backend status that works with IP rules** — `192.168.1.10:8080` is matched to the container publishing port 8080 on that host; other targets are checked by connecting to the port
- ✅ **Docker discovery per host** — containers are listed under the host they run on, rules are created with host IP + published port
- 🐛 **Host IP detection** no longer returns the container's own address (172.x)
- ⚠️ After upgrading, set the **Docker host IP** in Settings → Modules → Docker (local)

### v3.4.1 - Certificate backups & Restart Caddy
- ✅ **Certificate backups** — Renew/Delete move certificates to a backup instead of deleting them; restore from the Certificates page
- ✅ **Renewal that really renews** — Caddy is restarted (a reload kept serving the old certificate from memory)
- ✅ **Restart Caddy** button on the dashboard, with config validation first
- 📦 Offline packages (amd64/arm64) and `ghcr.io/tomaszmek/cpm` multi-arch image on [GitHub Releases](https://github.com/TomasZmek/cpm/releases)

### v3.4.0 - Modern theme, Caddyfile import & security hardening
- ✅ **Modern theme** — optional redesign with light/dark mode and accent colours (Classic stays default)
- ✅ **Caddyfile import** — lossless import of existing site blocks with backup and rollback
- ✅ **Logs viewer, bulk certificate renewal, backend status, container picker**
- ✅ **Phones & tablets** — off-canvas menu, list–detail settings
- ✅ **Security** — roles enforced, API requires login + CSRF, import/restore path checks, Caddyfile injection checks
- ⚠️ **Upgrade notes** — API scripts must log in; new passwords need 8+ characters; see [RELEASE_NOTES.md](RELEASE_NOTES.md)
- 🙏 Thanks to [@redstar-programmer](https://github.com/redstar-programmer) for PR #19

### v3.2.0 - Docker Auto-Discovery
- ✅ **Auto-Discovery** — automatic detection of running containers
- ✅ **Multi-host support** — monitor multiple Docker hosts
- ✅ **Smart pairing** — match existing proxy rules with containers
- ✅ **One-click rule creation** — pre-filled from discovered containers
- ✅ **Local IP autodetection** — detects host IP automatically

### v3.1.2 - Security Fixes & Code Quality
- ✅ **Race condition fix** - ValidateSession no longer writes to map under read lock
- ✅ **Path traversal fix** - ZIP restore is now protected against zip-slip attacks
- ✅ **CSRF protection** - all forms now protected with CSRF tokens
- ✅ **Brute-force protection** - login endpoint rate limited (5 attempts / 15 min)
- ✅ **Dashboard fix** - certificate days remaining now displays correctly
- ✅ **Code deduplication** - shared utils package, consistent logging

### v3.1.1 - Security Update & Multi-platform
- ✅ **Go 1.26** - updated runtime with security fixes
- ✅ **Multi-platform** - native amd64 and arm64 support (Apple Silicon, Raspberry Pi, Synology)
- ✅ **Fiber v2.52.13** - security fixes (CVE-2025-66630, CVE-2026-25882)
- ✅ **Docker SDK v28.5.2** - updated Docker client library
- ✅ **Internal-only restrictions** - restrict site access to internal network only

### v3.1.0 - Wildcard Refactor
- ✅ **New architecture** - Wildcard blocks in Caddyfile, handle blocks for sites
- ✅ **Correct TLS handling** - No more individual certificate requests
- ✅ **Better error reporting** - Detailed Caddy output in UI
- ✅ **Internal-only fix** - Handled at wildcard block level

---

## 🤝 Contributing

Contributions welcome! Feel free to submit issues and pull requests.

- 🐛 **Report bugs**: [GitHub Issues](https://github.com/TomasZmek/cpm/issues)
- 💡 **Feature requests**: [GitHub Discussions](https://github.com/TomasZmek/cpm/discussions)
- 📦 **Source code**: [GitHub Repository](https://github.com/TomasZmek/cpm)

---

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- Built with [Go](https://golang.org/) & [Fiber](https://gofiber.io/)
- Interactivity: [HTMX](https://htmx.org/)
- Dialogs: [SweetAlert2](https://sweetalert2.github.io/)
- Developed with assistance from [Claude AI](https://claude.ai)
- 🇰🇷 Korean translation, Modern theme and Caddyfile import: [@redstar-programmer](https://github.com/redstar-programmer)

---

<p align="center">
  <strong>CPM - Caddy Proxy Manager</strong><br>
  Made with ❤️ for home labs<br>
  <a href="https://hub.docker.com/r/perteus/caddy-ui">Docker Hub</a> •
  <a href="https://github.com/TomasZmek/cpm">GitHub</a>
</p>
