# Wiki Log

> Append-only chronological record of wiki actions. Format: `## [YYYY-MM-DD] action | subject`. Actions: ingest, update, query, lint, create, archive, delete. When this file exceeds 500 entries, rename to `log-YYYY.md` and start fresh.

## [2026-11-11] update | wiki sync after erebos push (HEAD `98a56d4` — Alloy log pipeline LIVE, Loki + Alertmanager loopback-bound, 12-rule alert set landed, pipeline-health alerts landed)

## [2026-11-11] delete | todo/log-rotation — removed: single `log.md` now holds all historical entries; no rotation needed

## [2026-11-11] delete | ideas/cloudflare-tunnel-ssh — removed: owner dropped the Cloudflare tunnel remote-access idea

## [2026-11-11] delete | ideas/cleanyourtv — removed: owner dropped the CleanYourTV debloat idea

## [2026-11-12] update | wiki sync after erebos push to main (HEAD `45d3721` — PR #4 homepage-dashboard internet-facing list squash-merged as `5cd2bf7`, trailing-comma syntax fix, `gh` added to hermes-agent)

- Synced `docs/erebos/services.md` Dashboard section: final group contents (Aurral→Streaming, Slskd→Request Utilities, ActualBudget/OpenGym→Useful, HermesDashboard→Admin Tools) + new "Internet-facing services on the dashboard" subsection.
- Synced `docs/erebos/services/hermes-dashboard.md`: HermesDashboard → homepage Admin Tools (PR #4).
- Synced `docs/erebos/index.md` Services Overview: added ActualBudget + Aurral rows.
- Bumped `updated` dates on touched pages to 2026-11-12.

## [2026-11-12] create | Automatically re-create movie libraries like Disney+ ones in Jellyfin

- Researched auto movie-library / Disney+-style collection automation in Jellyfin (TMDB Box Sets plugin, Jellyfin-Auto-Collections, SmartLists plugin, manual "Automatically add to collection" + jellyfin#16926).
- Filed new idea page `ideas/jellyfin-auto-movie-libraries.md` (proposed, not implemented).
- Added entry to index.md Ideas; bumped total pages to 36.

## [2026-11-12] update | jellyfin auto movie-library idea — added seasonal / "Watch before <movie>" collection research

## [2026-11-12] update | jellyfin auto movie-library idea — replaced Hermes-cron proposal with existing engines (TMDB Box Sets / Kometa / SmartLists / Auto Collections / Seasonal Visibility)

## [2026-11-12] delete | ideas/jellyfin-auto-movie-libraries — removed: owner decided not to pursue the auto movie-library / Disney+-style collection idea in the end

## [2026-11-12] update | remote gaming server idea — full rewrite for wiki consistency + research + implementation snippets

- Rewrote `ideas/remote-gaming-server.md` to wiki schema: frontmatter `updated` → 2026-11-12, valid taxonomy tags (`idea, active, infrastructure, homelab`), sections Status / Problem statement / Context and research findings / Proposed solution / External references / Related ideas and dependencies.
- Preserved owner prompt content (Steam Remote Play → not really feasible headless; Apollo → built on Linux, README Windows-only for now; Moonlight display need).
- Added research findings (Sunshine ports/Web UI/config, Apollo Docker, headless stack, Web UI audio/video, Moonlight LAN-only).
- Added configuration snippets (podman run + Sunshine config keys) and acceptance criteria; no deployment changes made.

## [2026-11-12] update | remote gaming server idea — owner feedback updates (Intel Arc A380, dummy HDMI, Moonlight, native NixOS)

- Corrected host GPU: Intel Arc A380 iGPU (was AMD RX 7600XT).
- Added dummy HDMI plug context: physical display via iGPU → Apollo virtual display no longer needed; prefer vanilla Sunshine + Moonlight.
- Replaced podman snippet with native NixOS systemd unit snippet.
- Updated encoder/acceptance to Intel (VAAPI).

## [2026-11-12] update | remote gaming server idea — switched to NixOS native module, removed Apollo/docker leftovers

- Switched proposed solution to NixOS native module `services.sunshine` (enable, openFirewall, capSysAdmin, settings rendered into Sunshine config).
- Removed Apollo-related context/snippets; physical dummy HDMI plug now covers the display need.
- Research findings retained (Sunshine ports/Web UI, headless stack, Moonlight LAN-only).
- Added IPv6-only binding via Sunshine `address_family = "ipv6";` in module settings.
- Confirmed headless operation: dummy HDMI plug + Intel iGPU → DRM/KMS capture; no X server / GUI required.

## [2026-11-16] create | todo/pontos-wifi-drop — added: pontos Wi-Fi dropout todo (daily-driver Framework 13 / Ryzen AI 9 HX 370 / Fedora 45)

## [2026-11-16] update | todo/pontos-wifi-drop — added web research findings (MT7925 / RZ717: kernel 7.1.x mt76 regression, rfkill, firmware pin)

## [2026-11-19] rename | HERMES.md — github-pr-governance.md → AGENTS.md

- Renamed governance file reference in `HERMES.md` from `github-pr-governance.md` to `AGENTS.md` (governance now lives in the erebos repo `AGENTS.md`; wiki idea superseded/deferred, PR #9 merged).
- Bumped `updated` date on `HERMES.md` to 2026-11-19.

## [2026-11-19] rename | HERMES.md → AGENTS.md

- Renamed wiki schema file `HERMES.md` → `AGENTS.md`; updated index references and governance reference accordingly.
- Bumped index `updated` date to 2026-11-19.

## [2026-11-19] delete | ideas/github-pr-governance — removed: governance now lives in erebos repo AGENTS.md (PR #9 merged; wiki idea superseded)

## [2026-11-19] update | todo/pontos-wifi-drop — owner discovered restarting wpa_supplicant.service resolves Wi-Fi dropouts (candidate workaround)

## [2026-11-26] create | docs/pontos/quickconf — detailed documentation for quickconf Quickshell status bar on pontos
- Ingested quickconf repository (github:TheWhale01/quickconf) and blog idea page (quickshell-notification-client) as raw sources
- Created comprehensive entity page `docs/pontos/quickconf.md` covering architecture, all 16 components, configuration files, deployment, troubleshooting, and roadmap
- Added new "Pontos (Framework 13 Laptop)" section to Documentation in index.md
- Bumped index.md total pages to 36 and updated date to 2026-11-26
- Files created: docs/pontos/quickconf.md; updated: index.md

## [2026-11-26] create | quickconf README — new repository README from scratch
- Wrote complete replacement README.md for github:TheWhale01/quickconf with feature tables, project structure, installation (Nix/local/systemd), configuration guide, requirements, troubleshooting, roadmap, and external references
- Saved as quickconf-readme.md for owner to copy to repository

## [2026-11-26] create | todo/gh-token-hermes-environment — GH_TOKEN not propagating from systemd service to interactive sessions
- Filed new todo page documenting the issue: GH_TOKEN set in Hermes systemd service Environment= but unavailable in interactive shells and tool invocations
- Blocks `gh` CLI usage for PR creation (quickconf PR feat/comprehensive-readme already pushed, needs PR creation)
- Added to todo/index.md under Medium priority
- Bumped todo/index.md updated date to 2026-11-26
- Bumped index.md total pages to 38

## [2026-11-26] update | erebos NixOS 26.11 upgrade — flake inputs updated to release-26.11
- Updated `docs/erebos/reference.md`: nixpkgs stable channel `release-26.05` → `release-26.11`, home-manager `release-26.05` → `release-26.11`
- Bumped `updated` date on `docs/erebos/reference.md` to 2026-11-26
- Bumped `updated` date on `index.md` to 2026-11-26
- Historical references in `queries/security-audit.md` and `docs/erebos/reference.md` line 92 ("since 26.05") preserved as historical fact

## [2026-11-26] lint | wiki health check — all critical checks pass
- Fixed 4 broken wikilinks (HERMES → AGENTS references in hermes-dashboard.md, todo/index.md ×2, remote-gaming-server.md pipe format)
- Removed artifact file `quickconf-readme.md` (no frontmatter, not a wiki page)
- Added 8 missing cross-references to resolve orphans and low-inbound pages:
  - `docs/erebos/reference.md` now linked from `docs/erebos/index.md`
  - `ideas/deezify.md` linked from `docs/erebos/services.md` (slskd section) and `ideas/translaitor.md`
  - `ideas/remote-gaming-server.md` linked from `docs/erebos/index.md` (Roadmap) and `docs/erebos/architecture.md`
  - `queries/drive-health.md` linked from `queries/security-audit.md` and `docs/erebos/monitoring.md`
  - `todo/terraform-workflow.md` linked from `docs/erebos/terraform.md`
  - `todo/authentik-policy-revalidation.md` linked from `docs/erebos/services.md`
  - `todo/gh-token-hermes-environment.md` linked from `docs/erebos/services/hermes-dashboard.md`
  - `ideas/cve-now-mcp.md` linked from `queries/security-audit.md`
- Added missing todo entry `todo/gh-token-hermes-environment.md` to `index.md`
- Updated tag taxonomy in `AGENTS.md` with 29 new tags (erebos, strategos, matrix, containers, podman, terraform, monitoring, secrets, age, agenix, flake, opentofu, loki, alloy, auditd, detection, hardware, smart, newsletter, fail2ban, borg, permissions, outputs, sveltejs, spotify, deezer, music, sharing, book, french, web, english)
- Added Related sections to 8 pages lacking outbound links
- Bumped `updated` dates on all touched pages
- Result: 0 broken links, 0 orphans, 0 missing from index, all pages have ≥2 inbound/outbound links, page count matches (37)
- 5 pages >200 lines remain (comprehensive docs: docs/erebos/monitoring.md 671, docs/erebos/index.md 439, docs/erebos/services.md 355, docs/pontos/quickconf.md 377, ideas/drive-health-monthly-newsletter.md 225)

## [2026-11-26] update | quickshell notification client implemented — idea moved to docs
- Owner implemented the notification daemon inside quickconf using `Quickshell.Services.Notifications`
- Deleted `ideas/quickshell-notification-client.md` (per lifecycle: implemented ideas move to docs/, idea file deleted)
- Updated `docs/pontos/quickconf.md`:
  - Added Notifications component to Component Reference (src/components/Notifications.qml)
  - Marked Notification Daemon as ✅ IMPLEMENTED in Roadmap
  - Removed Related Pages references to deleted idea page
  - Updated sources frontmatter (removed raw/articles/quickshell-notification-client.md)
- Updated `index.md`: removed idea from Ideas section; total pages 37 → 36
- Updated `todo/gh-token-hermes-environment.md`: removed reference to deleted idea page
- Bumped `updated` dates on touched pages

## [2026-12-08] create | todo/slskd-port-forwarding-issue — slskd own-user search timeout
- User reported: searching own username in slskd web UI fails with `GetUserInfoInternalAsync` timeout (5000ms)
- Researched upstream: slskd issue #365 — exact same error; root cause = port forwarding not working
- Soulseek requires round-trip through public IP for own-user browse; uploads work via relay but direct connect fails
- Current setup: ProtonVPN via gluetun-slskd with PORT_FORWARD_ONLY=on + native port forwarding integration
- Created todo page with diagnostic steps, potential fixes, and upstream issue references
- Added to todo/index.md under High priority; bumped index.md total pages to 37
- Bumped todo/index.md and index.md updated dates to 2026-12-08

## [2026-12-08] delete | todo/pontos-wifi-drop — Wi-Fi dropout resolved
- Owner discovered restarting `wpa_supplicant.service` resolves the issue (workaround noted 2026-11-19)
- Issue no longer needs tracking; deleted `todo/pontos-wifi-drop.md`
- Removed entry from `todo/index.md` and `index.md`
- Total pages: 37 → 36

## [2026-12-08] update | slskd port forwarding fixes applied
- Updated `sys/containers/slskd.nix`:
  - Changed slskd image to `docker.io/slskd/slskd:canary` (fixes timeout issues per #1631)
  - Changed gluetun image to `docker.io/qmcgaw/gluetun:latest` (fully qualified registry)
  - Added `WIREGUARD_MTU=1420` to gluetun environment (fixes MTU mismatch: host wt0=1280 vs gluetun default 1420)
  - Added `docker.io` to `virtualisation.oci-containers.registries` (resolves short-name pull errors)
- Updated `todo/slskd-port-forwarding-issue.md`: reflected applied fixes in Potential Fixes table
- Next: rebuild Erebos (`nixos-rebuild switch`) and verify own-user search works

## [2026-12-08] create | ideas/opennutrition — Self-hosted nutrition tracker (sister app of openGym)
- Researched openNutrition (DuarteSantos8/openNutrition): Next.js + PostgreSQL, 13.6k foods, barcode scanner, AI meal photos via Ollama, invite-only auth
- Sister app of openGym (already deployed on Erebos); read-only link via pairing code
- Deployment: Docker Compose (PostgreSQL 17, Next.js on 3000, optional Ollama), prebuilt images on ghcr.io
- Created idea page `ideas/opennutrition.md` with NixOS module sketch, Terraform/Authentik, secrets, deployment steps
- Added to index.md Ideas section; total pages 36 → 37
- Next: implement NixOS module `sys/containers/opennutrition.nix`, Terraform for Authentik, age secrets