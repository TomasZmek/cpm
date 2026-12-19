# CPM v3.8.2 - Security update

Released 2026-12-19. Docker images: `perteus/caddy-ui:3.8.2` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.8.2`; offline packages for amd64 and arm64 are attached to the GitHub release.

## 🔒 Security

- Go updated from 1.27.4 to **1.27.5** (`Dockerfile`, `Dockerfile.alpine`, CI) — fixes GO-2026-7037, GO-2026-7038, GO-2026-7039, GO-2026-7049, GO-2026-7051 and GO-2026-7052 in `net/http`, `encoding/json` and `mime/multipart`.
- `golang.org/x/net` 0.65.0 (fixes GO-2026-7051, GO-2026-7052), `golang.org/x/crypto` 0.62.0, `x/sys` 0.51.0, `x/text` 0.45.0.
- Go modules updated: Fiber 3.8.0 with `fasthttp` 1.83.0, `gofiber/template/html` 3.1.2, Docker client `moby/moby/client` 0.6.4 and `moby/api` 1.57.1, `klauspost/compress` 1.21.0, OpenTelemetry 1.48.0.

## 🔧 Under the hood

- CI pins the exact Go patch release (`1.27.5`) instead of `1.27.x`: with `1.27.x` `setup-go` used the 1.27.4 already cached on the runner, so `govulncheck` reported vulnerabilities that the Docker images no longer had.
- CI uses `actions/setup-go` v7.

---

# CPM v3.8.1 - Basic auth users & safe config changes

Released 2026-12-04. Docker images: `perteus/caddy-ui:3.8.1` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.8.1`; offline packages for amd64 and arm64 are attached to the GitHub release.

## ✨ New Features

- **Basic auth users in the UI** ([#41](https://github.com/TomasZmek/cpm/issues/41)) — **Snippets → Basic Authentication** now lists the users of the `basic_auth` snippet and lets Editors add a user (or set a new password by adding an existing name) and remove one. Passwords are stored only as bcrypt hashes; usernames are limited to letters, digits, `. _ @ -` so they cannot inject directives into `snippets.caddy`. The last user cannot be removed while the snippet is enabled, and rules are offered the snippet only once it has a user. Both themes.

## 🐛 Bug Fixes

- **Rejected changes are rolled back** ([#23](https://github.com/TomasZmek/cpm/issues/23)) — saving, editing or deleting a rule, changing a snippet or its users, adding / deleting / migrating a wildcard domain, the fallback rule and the JSON rules import now validate the result with Caddy and, when Caddy rejects it, restore all configuration files to their previous state. Before, the invalid file stayed on disk, so every later reload failed too. The rule form is shown again with what was entered and Caddy's error. If Docker is unreachable, the change is kept unvalidated as before.
- Wildcard migration deletes the old certificates only after Caddy accepted the migrated rules.

## 🔒 Security

- Go updated from 1.26.11 to **1.27.4** (`Dockerfile`, `Dockerfile.alpine`, CI) — required by the updated dependencies below.
- Go modules updated: `golang.org/x/crypto` 0.59.0 (a tagged release instead of a pseudo-version), Docker client `github.com/moby/moby/client` 0.6.3 and `moby/api` 1.57.0, `gofiber/template/html` 3.1.1, `gotext` 1.8.0.
- GitHub Actions updated to their current major versions (checkout v7, setup-go v6, Docker actions v4/v7, dockerhub-description v5), still pinned to commit SHAs where they were before.

## 🔧 Under the hood

- Configuration files are written via a temp file + rename, so a crash or full disk never leaves a half-written file. `Caddyfile` and `snippets.caddy` are still written in place, because the example `docker-compose.yml` bind-mounts them into the Caddy container as single files.
- CI installs Go 1.27: `govulncheck` reads the Go version of the installed toolchain, so with Go 1.26 installed it could not check the Go 1.27 standard library that `go.mod` now requires.

---

# CPM v3.8.0 - Rule notes

Released 2026-11-17. Docker images: `perteus/caddy-ui:3.8.0` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.8.0`; offline packages for amd64 and arm64 are attached to the GitHub release.

## ✨ New Features

- **Notes for proxy rules** ([#16](https://github.com/TomasZmek/cpm/issues/16)) — optional multi-line note in the rule form (e.g. what the service is, whom to ask). Stored as `# @note:` comment lines at the top of the rule's file (Caddy ignores them), shown in the rules list (🗒️ with the note as a tooltip and its first lines on the card) and on the rule detail, found by the rules search and kept in JSON export/import. Both themes.
- **Change your own password** — every signed-in user (Viewer, Editor, Admin) can change their password in **Settings → General** after entering the current one. The user's other sessions are signed out, the current one stays.
- **Plural forms** ([#13](https://github.com/TomasZmek/cpm/issues/13)) — counts are now grammatically correct (e.g. *1 pravidlo / 3 pravidla / 5 pravidel*) in the rules list, certificates, wildcard migration, access log and import / bulk delete messages.

## 🔒 Security

- OpenTelemetry (an indirect dependency of the Docker client) updated from 1.35.0 to 1.47.0, fixing [GHSA-q7gw-24fr-5p69](https://github.com/advisories/GHSA-q7gw-24fr-5p69) (moderate; CPM does not use the affected attribute limits, but the module is in the binary).
- GitHub Actions of third parties are pinned to commit SHAs.

## 🔧 Under the hood

- **CI** ([#27](https://github.com/TomasZmek/cpm/issues/27)) — every pull request and push to `develop` / `main` runs `gofmt`, `go vet`, `go test -race` and `govulncheck` (main module, `sdk/` and `modules/dockhand/`) and a Docker build. Dependabot watches Go modules, GitHub Actions and the Docker base image (PRs to `develop`).
- Templates are reloaded from disk on every request only with the new env `CPM_DEV=true` (`make dev` sets it); before it was always on.
- Removed unused code ([#26](https://github.com/TomasZmek/cpm/issues/26)).

---

# CPM v3.7.1 - Bug fixes

Released 2026-11-11. Docker images: `perteus/caddy-ui:3.7.1` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.7.1`; offline packages for amd64 and arm64 are attached to the GitHub release.

## 🐛 Fixes

- **Saving a rule from the form changed its file**: a rule without a known snippet got `import cloudflare_dns` added (switching it to the DNS challenge), and custom imports such as `import logging` were removed. Custom imports now stay in *Extra config* and nothing is added.
- **Rule form errors** (domain already used, invalid value, missing domain or port) showed a bare English text page and the input was lost. The form is shown again with the values and a translated message.
- **Delete on the rule detail page** did nothing (both themes).
- Restoring a backup or importing rules **without choosing a file** showed a bare text page; now a message on Settings → Backup.
- Errors when deleting or renewing a certificate or deleting a rule were not shown at all; now they are shown as a message.
- Rules migrated to a **wildcard domain with a hyphen** (e.g. `my-home.cz`) showed a wrong wildcard domain (`my.home.cz`) and could turn back into standard rules when edited.
- The wildcard migration result is translated.
- Modern theme: editing a rule whose target is an IP address opened the form in *Service name* mode; it now selects *IP address*.

## 🔧 Under the hood

- Removed unused endpoints that answered 500 (`/htmx/certificates/list`, `/htmx/sites/:id/card`, `/htmx/snippets/:name/form`) and the unused `/sites/:id/duplicate`.

## 📝 Docs

- **Develop test builds** are now named after the version being prepared (pre-release `v3.7.1-dev`, image `:3.7.1-dev`) instead of `develop`.
- New reference screenshots (English) in `img/modern/` (incl. dark mode) and `img/classic/`, with a gallery in `img/README.md`; README and Docker Hub show three Modern screenshots and link to the gallery.

---

# CPM v3.7.0 - Access log per rule

Released 2026-11-10. Docker images: `perteus/caddy-ui:3.7.0` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.7.0`; offline packages for amd64 and arm64 are attached to the GitHub release.

## ⚠️ Upgrade notes

- The access log is **off** after the upgrade; turn it on in **Settings → Logs**. It needs Caddy's data directory mounted at `/data` in the Caddy container (as in the official image and our `docker-compose.yml`) and the same directory as `/caddy-data` in CPM.
- CPM behind a reverse proxy outside private networks (or opened through an origin it cannot see): set `TRUSTED_PROXIES` or `TRUSTED_ORIGINS`, otherwise forms are rejected (see *Under the hood*).
- Forms open during the upgrade have to be submitted again.

## ✨ New Features

- **Access log per rule** ([#37](https://github.com/TomasZmek/cpm/issues/37)) — new **Settings → Logs** (admin, off by default). When enabled, Caddy writes every request as JSON to `/data/cpm-logs/access.log` (the Caddy data volume CPM already has mounted — no docker-compose change), rotated by size (default 10 MB, 5 old files kept), optionally with client IPs masked (IPv4 /24, IPv6 /48). CPM defines a `cpm_access_log` snippet in the generated Caddyfile and imports it into every standard rule and every wildcard `*.domain` block; turning it off removes the imports again. If Caddy rejects the configuration, the previous state is restored.
- **Logs → Requests** — table of requests (time, status, method + path, host, duration, size, client IP; user agent on hover), filter by rule, status class (2xx–5xx, errors), text and count, and 24-hour stats (requests, 2xx/4xx/5xx, error rate, median and p95 response time). Rotated (gzipped) files are read too. **Logs → Caddy** is the previous view of the Caddy container output.
- 📝 on each rule (rules list and detail) opens its requests.
- Rule form → Advanced: **Do not log this rule** and **Paths not to log** (e.g. `/health* /metrics`), generated as `log_skip` — works for wildcard rules too.

## 🔧 Under the hood

- **Fiber v3** — CPM moved from the deprecated Fiber v2 to Fiber v3 (3.7). Binary +1.5 MB, image still ~7 MB.
- **Flash messages** use Fiber's built-in flash (hex-encoded cookie), so Czech, Korean and other non-ASCII messages can no longer be dropped by stricter cookie handling.
- **CSRF behind a reverse proxy** — Fiber v3 also checks that forms are submitted from the page's own origin. Behind Caddy (TLS at Caddy, plain HTTP to CPM) CPM now reads the original scheme/host from `X-Forwarded-*` of trusted proxies: new env `TRUSTED_PROXIES` (default `private,loopback`, i.e. Caddy on the same host or Docker network) and `TRUSTED_ORIGINS` (e.g. `https://cpm.example.com`) for proxies that cannot be trusted. Tested with Caddy 2.10 in front of CPM. A side effect: the login rate limit and logs now see the real client IP instead of Caddy's, and the session cookie gets `Secure` when CPM is opened over HTTPS through the proxy.
- **Expired forms** (CSRF tokens live in memory and are lost on restart/upgrade) no longer end in a bare 403: CPM returns to the page with a message to submit again. The CSRF cookie was renamed (`cpm_csrf_v3`), so tokens of older versions are simply ignored.
- Uploads (backup restore, rule import) are accepted up to 64 MB.

## 🐛 Bug Fixes

- **Rules search and tag filter** on the Proxy Rules page did nothing (the server answered with an error) — fixed.
- **"Download backup"** did nothing (the link was a GET, the endpoint has required POST with a CSRF token since 3.1.2) — now a proper form.
- After **changing a user's password** the success message was not shown.
- Returning to the previous page (e.g. after reload/validate) went to the dashboard when CPM was opened with a port (`:8501`).

---

# CPM v3.6.0 - Dockhand module

Released 2026-11-10. Docker images: `perteus/caddy-ui:3.6.0` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.6.0`; offline packages for amd64 and arm64 are attached to the GitHub release.

## ⚙️ Setup

In **Settings → Modules → Dockhand** enter the Dockhand URL (e.g. `http://192.168.1.10:3866`) and an API token (Dockhand → Profile → API tokens; not needed while Dockhand authentication is off — but without it Dockhand's API is open to the whole network). Set a **Public IP** for each environment in Dockhand (Settings → Environments), or enter `ID=IP` pairs in the module, so rules targeting `IP:port` can be matched.

## ✨ New Features

- **Dockhand module** — reads containers of all environments managed by [Dockhand](https://dockhand.pro) (local socket and remote hosts via Hawser, including Edge mode) through its REST API, so backend status and Docker discovery work for containers on other machines too. Settings: Dockhand URL, API token (`dh_…`), optional host IP per environment and environment filter; the host IP defaults to the environment's *Public IP* in Dockhand. After a rejected token CPM pauses for 5 minutes (Dockhand blocks an IP after 10 failed attempts). Lives in `modules/dockhand/` as a separate Go module.
- Containers reported by more than one module (e.g. Docker (local) and Dockhand's local environment) are listed once.
- **Test builds of the develop branch** — every push to `develop` publishes `perteus/caddy-ui:develop` and `:develop-<commit>` (never `latest`) and a GitHub pre-release with offline packages.

---

# CPM v3.5.1 - Security Patch

Released 2026-11-10. Docker images: `perteus/caddy-ui:3.5.1` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.5.1`; offline packages for amd64 and arm64 are attached to the GitHub release.

## 🔒 Security Fixes

`govulncheck` on the 3.5.0 image reported 31 known vulnerabilities; this release has none.

- **Go 1.26.10** (was 1.26.4) — 24 standard library vulnerabilities in `net/http`, `crypto/tls`, `crypto/x509`, `html/template`, `net/url`, `encoding/asn1`, `encoding/xml`, `mime/multipart`, `os` and others
- **fasthttp 1.78.0** (via Fiber 2.52.16) — authorization bypass via double-encoded paths (GO-2026-4950)
- **klauspost/compress 1.20.4** — out-of-bounds read (GO-2026-5841, GO-2026-6865)
- **brotli** — vulnerable `andybalholm/brotli` replaced by fasthttp's new brotli implementation (GO-2026-6888)
- **golang.org/x/crypto** — updated to the commit that removes the unmaintained `openpgp` package (GO-2026-5932; CPM never used it, but scanners flag the module)

No functional changes.

---

# CPM v3.5.0 - Modules & backend status

Released 2026-11-09. Docker images: `perteus/caddy-ui:3.5.0` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.5.0`; offline packages for amd64 and arm64 are attached to the GitHub release.

## ⚠️ Upgrade notes

- After the upgrade open **Settings → Modules** and set the **Docker host IP** of the *Docker (local)* module to the LAN address of the machine Docker runs on (e.g. your NAS, as used in proxy rules). Without it, rules targeting `IP:port` cannot be matched to containers.
- If an earlier version auto-registered a container address (`172.x`) as the local Docker host in Settings → Docker, delete that entry.

## ✨ New Features

- **Modules** — new Settings → Modules (admin): modules are enabled, configured and disabled in the UI; their settings are written to `caddy-config/modules.json` and removed again when disabled, no restart needed. Modules are separate Go modules built against the dependency-free `sdk` package and compiled in via `--build-arg CPM_MODULES=...` without code changes (see `docs/modules.md`). Built-in module: **Docker (local)**.
- **Backend status that works with IP rules** — rules are matched to containers by container name *or* by Docker host IP + published port (e.g. `192.168.1.10:8080` → `anki-sync`), the rest is checked with a TCP connect. States: running / stopped (with container name and host), reachable / unreachable, unknown. Containers are refreshed in the background every 30 s, so pages never wait for Docker.

## 🐛 Bug Fixes

- **Docker discovery mixed up hosts** — every configured host showed the containers of the local Docker daemon. Discovery now lists containers under the host they really run on, pairs rules by published port (not the container's inner port) and offers "Create rule" with host IP + published port. The rule form's container picker groups containers by host and fills host IP + published port (or name + inner port in service-name mode).
- Classic theme: coloured badges (success/warning/…) were rendered grey.
- **"Detect local IP" returned the container's address** (e.g. 172.23.0.2) instead of the host's: the Docker-network filter compared the 16-byte form of the address and never matched. Inside a container the host's LAN IP is not visible, so CPM now suggests the address the browser opened CPM on, and no longer auto-registers a container address as the local Docker host.
- With no container source enabled, **Docker** disappears from the menu and Settings → Docker redirects to Settings → Modules.

---

# CPM v3.4.1 - Certificate backups & Restart Caddy

Released 2026-11-09. Docker images: `perteus/caddy-ui:3.4.1` (Docker Hub), `ghcr.io/tomaszmek/cpm:3.4.1`; offline packages for amd64 and arm64 are attached to the GitHub release.

## ✨ New Features

- **Restart Caddy** button on the dashboard (next to Reload). A restart clears Caddy's memory (e.g. it obtains missing certificates again); the configuration is validated first and an invalid one is never restarted into, since Caddy would not start again. Websites are unavailable for a few seconds.

## 🐛 Bug Fixes

- **Certificate "Renew" did not renew anything and the old certificate was lost** — renewing deleted the certificate files and only reloaded Caddy, but Caddy keeps certificates in memory across reloads, so it kept serving the old one and obtained no new certificate until its next restart. The deleted files could not be recovered.
  - Renew, Delete and bulk renewal now **move** certificates to `caddy-data/cpm-cert-backups/` instead of deleting them
  - Renew and bulk renewal **restart the Caddy container**, so a new certificate is really obtained
  - New **Certificate backups** section on the Certificates page: see backed-up certificates (expiry, when and why they were backed up), **restore** one (Caddy is restarted; the certificate it replaces is backed up too) or delete it
  - Clearer confirmations and help text (Caddy renews certificates on its own about 30 days before expiry)

---

# CPM v3.4.0 - Modern theme, Caddyfile import & security hardening

Released 2026-10-08. Includes PR #19 by [@redstar-programmer](https://github.com/redstar-programmer) together with a security review and follow-up fixes.

## ⚠️ Upgrade notes

- **Roles are now enforced.** Viewer can only browse, Editor manages rules, snippets, certificates and reloads, and only Admin can manage users, backups, import/export, Wildcard SSL and Docker settings.
- **The API `/api/v1/*` requires login** (session cookie) and a CSRF token for POST requests. Scripts that called the API without logging in will stop working.
- **New passwords need at least 8 characters.** Existing passwords keep working.
- **Cloudflare snippet:** with "Use CF_API_TOKEN environment variable" enabled, the Caddy container must define `CF_API_TOKEN`; CPM now warns when it does not. A token typed into the form always takes precedence.
- **Caddyfile import** saves a backup to `caddy-config/backups/` first and removes the imported blocks from the main Caddyfile.

## ✨ New Features

- **Modern theme** (optional, PR #19) — redesigned UI with automatic light/dark mode and selectable accent colour. Classic stays the default; switch in Settings → General (or `THEME=modern`). Every feature works in both themes.
- **Caddyfile import** — import site blocks from the main Caddyfile or an uploaded file; blocks are stored verbatim (no directive is lost), custom snippets are carried over, duplicates are skipped, and the change is rolled back if Caddy rejects it
- **Logs viewer** — parsed Caddy JSON logs with level colours, level filter, search and line wrapping
- **Bulk certificate renewal** — expiring / expired / all, wildcard certificates excluded, warning about Let's Encrypt rate limits
- **Backend status** — reachability of each rule's backend on the rules list and dashboard
- **Container picker** in the rule form — fills service name and port from running containers
- **Docker Auto-Discovery** — local Docker host registered automatically; rules targeting a service/container name are paired correctly
- **Fallback rule** and custom 403/404 error pages are now actually loaded by Caddy (the fallback file was written but never imported)
- **Docker resilience** — automatic reconnect with one retry; "Docker unreachable — change saved" instead of a misleading validation error

## 📱 Phones & tablets

- Sidebar becomes an off-canvas menu with a top bar (Modern below 1024 px, Classic below 768 px)
- Settings on phones use list–detail navigation: a list of sections, each opening full-width with a back button
- Settings show only the sections the user's role may open
- Tables scroll inside their card; pages no longer scroll sideways

## 🔒 Security Fixes

- **Arbitrary file read** (#29) — Caddyfile import accepted a file path and could read any file readable by CPM; only the main Caddyfile or an uploaded file can be imported now, preview is POST-only
- **Data race in Docker reconnect** (#33) — the Docker client is swapped atomically and the old client is closed
- **Unauthenticated API** (cmd/cpm/main.go) — `/api/v1/*` now requires a session (previously anyone could list all rules and trigger a reload); CSRF protection now applies to the API too
- **Role enforcement** (internal/middleware/auth.go, cmd/cpm/main.go) — `RequirePermission` is implemented and applied to routes: Viewer is read-only, Editor manages rules/snippets/certificates/reload, Admin manages users, auth, backups, import/export and wildcard SSL
- **Path traversal in rules import** (internal/services/backup.go, caddy.go) — site filenames are validated (`ValidateSiteFilename`) before any file is read, written or deleted
- **Backup restore hardening** (internal/services/backup.go) — only files that a backup produces may be restored (no more overwriting `.auth_config.json`), `pages/../` traversal fixed, 10 MB per-file limit against zip bombs
- **Caddyfile injection** (internal/models/site.go, services/wildcard.go, handlers/snippets.go) — site fields, wildcard domains, DNS API tokens, allowed networks and security header values are validated so they cannot inject directives
- **XSS in HTMX error responses** (internal/handlers/handlers.go) — error messages are HTML-escaped
- **Open redirect** (internal/handlers/api.go) — reload/validate redirect only back to a same-host path
- **Initial admin setup** (internal/services/auth.go) — atomic `CreateInitialAdmin`, username/password validation (min. 8 characters)
- **User management** — role values validated, last admin cannot be deleted or demoted, password change/user deletion invalidates sessions, constant-time-ish login for unknown users
- **Cookies & files** — session cookie gets `Secure` when served over HTTPS and its lifetime matches the server session; `wildcard.json` and `.snippets_config.json` (API tokens) written with `0600`
- **Security headers** — UI sends `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`

## 🐛 Bug Fixes

- Random logouts right after saving (the session username aliased Fiber's request buffer); no "saved" message was shown
- Tags were lost when editing a rule
- Cloudflare snippet used an empty `{env.CF_API_TOKEN}` instead of the entered token (#21)
- Fresh install: generated Caddyfile imported a missing `snippets.caddy`
- Wildcard migration discarded its backup; wildcard settings did not show flash messages
- Modern theme: missing notifications after reload/validate and role change, broken domain names on rule cards
- Only the first checked snippet was saved when creating/editing a rule
- Backups did not include `sites/wildcard/`, `sites/standard/` and `wildcard.json`
- Raw edit wrote the file to `sites/` instead of the rule's actual directory (duplicate, change not applied)
- Uploaded backup/import files could be read only partially (`io.ReadAll`)
- Docker exec/log output corrupted by stripping 8 bytes per line; now properly demultiplexed with `stdcopy`
- Log viewer `lines` parameter capped (1–5000); log SSE stream stops when the client disconnects
- 429 login page was missing the CSRF token
- Tags and snippets are trimmed; validation errors return 400 instead of 500

## 🌐 i18n

- New UI texts translated in English, Czech and Korean
- Japanese, Chinese, Spanish, German and French added by PR #19 are included but hidden until they translate at least 95 % of the texts
- Fixed plural-form headers

## ✅ Tests

- Added tests for Caddyfile import and rollback, fallback import, Docker reconnect (race detector), token source priority, translation coverage, theme rendering, session buffer aliasing, site validation, filename/domain validation, backup restore/import traversal, backup contents, auth (last admin, sessions), Docker stream demux and safe redirects

## 🙏 Credits

UI redesign, Caddyfile import, logs viewer, Docker discovery improvements and new locales by [@redstar-programmer](https://github.com/redstar-programmer) (PR #19).

---

# CPM v3.3.1 - Security Patch

## 🔒 Security Fixes
- **Go 1.26.4** — fixes CVE-2026-42504 (High), CVE-2026-27145 (Medium), CVE-2026-42507 (Medium)

---

# CPM v3.3.0 - i18n Refactor & Korean Language

## 🌐 i18n System Refactor
- **PO/MO format** — translations migrated from monolithic Go maps to standard gettext PO files
- **Per-language files** — locales/en, locales/cs, locales/ko (easy to add new languages)
- **Korean language** — 한국어 added as third supported language
- **Plural support infrastructure** — ngettext/TN() ready for future use
- **Flash messages translated** — 35 UI messages now translated in all languages
- **Login page translated** — previously hardcoded English strings now localized

## 🙏 Credits
Korean translation by [@redstar-programmer](https://github.com/redstar-programmer)

---

# CPM v3.2.0 - Docker Auto-Discovery

## ✨ New Features

### Docker Auto-Discovery
- **Auto-Discovery** — automatic detection of running Docker containers on the host
- **Multi-host support** — configure multiple Docker hosts (Settings → Docker)
- **Local host flag** — mark one host as "Local Docker" for discovery; auto-detect its IP with one click
- **Smart pairing** — existing proxy rules are automatically matched to running containers (by IP + port)
- **One-click rule creation** — create proxy rules pre-filled with container name, IP and port
- **Quick host selector** — new/edit site form includes a host dropdown to fill target IP instantly

## 🐛 Bug Fixes

- **Duplicate containers** — Docker API returns one entry per network interface; deduplication added
- **Pairing detection** — pairing now checks both private port and host-mapped (public) port

---

# CPM v3.1.3 - Security patch

## 🔒 Security Fixes

- chore: bump golang.org/x/crypto 0.45.0 → 0.52.0 (CVE-2026-39831..39834, CVE-2026-42508, CVE-2026-39829, CVE-2026-46597, CVE-2026-46595)
- chore: migrate github.com/docker/docker → github.com/moby/moby/client v0.4.1 (CVE-2026-34040)

---

# CPM v3.1.2 - Security Fixes & Code Quality

## 🔒 Security Fixes

- **Race condition** (internal/services/auth.go) — ValidateSession was deleting from session map under RLock; fixed with double-checked locking
- **Path traversal / zip-slip** (internal/services/backup.go) — ZIP restore now validates all extracted paths stay within target directory using filepath.Abs + prefix check
- **CSRF protection** — Fiber CSRF middleware added, all HTML forms include _csrf hidden field, HTMX requests inject token via configRequest header
- **Brute-force login protection** — in-memory rate limiter, max 5 failed attempts per IP per 15-minute sliding window, returns HTTP 429

## 🐛 Bug Fixes

- **Dashboard certificate expiry** (internal/handlers/dashboard.go) — formatDaysLeft() was returning a Unicode control character instead of a number; fixed with fmt.Sprintf

## ♻️ Refactoring

- **Deduplicated contains()** — 3 identical copies replaced with generic utils.Contains[T comparable] in new internal/utils package
- **Centralized session cookie name** — "cpm_session" literal centralized as utils.SessionCookieName
- **Consistent logging** — 7 fmt.Printf calls in services replaced with log.Printf
- **JSON unmarshal errors** — 5 ignored json.Unmarshal errors in snippets.go now propagate properly
- **Wildcard domain matching** — strings.Contains replaced with per-token strings.HasSuffix to eliminate false positives

---

# CPM v3.1.1 - Security Update & Multi-platform

## 🔒 Security Updates

- **Go 1.26** - builder upgraded from Go 1.25, includes security fixes in net/http, html/template, crypto/tls and other packages
- **Fiber v2.52.13** - fixes CVE-2025-66630 (9.2 critical) and CVE-2026-25882
- **Docker SDK v28.5.2** - updated from v27.4.1

## 🏗️ Multi-platform Support

Docker image is now built for both amd64 and arm64:
- Intel/AMD servers and NAS devices (Synology DS220+, etc.)
- Apple Silicon (M1/M2/M3/M4)
- Raspberry Pi and other ARM devices

```bash
docker pull perteus/caddy-ui:3.1.1
```

## ✨ New Features

### Internal-only Restrictions
Sites can now be restricted to internal network access only.
For wildcard sites, the restriction is applied at the wildcard block level.

## 📝 Version History

| Version | Date | Notes |
|---------|------|-------|
| **3.1.1** | 2026-05-16 | 🔒 Security update, Go 1.26, multi-platform |
| **3.1.0** | 2026-01-15 | 🔐 Wildcard refactor, new architecture |
| 3.0.2 | 2026-01-11 | 🐛 Wildcard TLS fix, parser fix |
| 3.0.1 | 2026-01-09 | 🔐 Wildcard SSL, migration tools |
| 3.0.0 | 2026-01-07 | 🎉 Complete Go rewrite |

---

# CPM v3.1.0 - Wildcard Refactor

## 🚀 Major Changes

### Wildcard Architecture Refactor
The wildcard certificate handling has been completely rewritten to work correctly with Caddy.

**Previous (broken) approach:**
```
# Each site file - caused individual certificate requests
home.perteus.cz {
    import wildcard-tls-perteus-cz
    reverse_proxy ...
}
```

**New (correct) approach:**
```
# Caddyfile - single wildcard block
*.perteus.cz {
    import wildcard-tls-perteus-cz
    import /etc/caddy/sites/wildcard/*.perteus.cz.caddy
    handle_errors { ... }
    handle { abort }
}

# Site file - handle block only
@home_perteus_cz host home.perteus.cz
handle @home_perteus_cz {
    reverse_proxy http://192.168.50.159:8123
}
```

### New Directory Structure
```
sites/
├── wildcard/           # Handle blocks for wildcard sites
│   └── *.domain.caddy
├── standard/           # Classic domain {} blocks
│   └── domain.caddy
└── *.caddy             # Legacy (still supported)
```

### Automatic Caddyfile Management
CPM now generates and manages the main Caddyfile with:
- Wildcard blocks for each configured wildcard domain
- Internal network restrictions at wildcard level
- Error pages (403, 404) at wildcard level
- Proper snippet imports

## 🔧 Improvements

### Better Error Reporting
- Reload and validate operations now return detailed output
- `ReloadResult` includes `ValidationLog` and `ReloadLog` fields
- Error messages from Caddy are properly captured and displayed

### Internal-Only Handling
- For wildcard sites: Handled at wildcard block level (not per-site)
- For standard sites: Still uses `internal_only` snippet
- Prevents nested handle block issues

### Site File Format Detection
- Parser automatically detects wildcard vs standard format
- Supports both `@matcher host domain.com` and `domain.com { }` formats
- Backward compatible with existing site files

## ⚠️ Migration Notes

### Automatic Migration
When adding a wildcard domain, CPM will:
1. Create the wildcard block in Caddyfile
2. Offer to migrate existing sites to new format
3. Move site files to `sites/wildcard/` directory

### Manual Migration
For existing installations:
1. Go to Settings → Wildcard SSL
2. Remove and re-add your wildcard domains
3. Use "Migrate" button for each domain

### Backup First!
Always create a backup before migrating:
- Settings → Backup → Create Backup
- Or manually: `cp -r caddy-config caddy-config.backup`

## 🐛 Bug Fixes

- Fixed: Wildcard sites were requesting individual certificates
- Fixed: Internal-only caused nested handle block errors
- Fixed: handle_errors not working in wildcard sites
- Fixed: Parser corruption when editing wildcard sites
- Fixed: Reload not returning detailed error information

## 📝 Version History

| Version | Date | Notes |
|---------|------|-------|
| **3.1.0** | 2026-01-15 | 🔐 Wildcard refactor, new architecture |
| 3.0.2 | 2026-01-11 | 🐛 Wildcard TLS fix, parser fix |
| 3.0.1 | 2026-01-09 | 🔐 Wildcard SSL, migration tools |
| 3.0.0 | 2026-01-07 | 🎉 Complete Go rewrite |
