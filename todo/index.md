---
title: Erebos Server TODO — Index
created: 2026-10-22
updated: 2026-12-08
type: todo
tags: [erebos, todo, improvement, meta]
sources: []
---

# Erebos Server TODO — Index

> Improvements, fixes, and housekeeping that change **already-implemented** configuration, code
> or services on Erebos. Anything that must be set up from scratch — new services **or new
> workflows/pipelines** — belongs in `ideas/` (see the scope rule in [[AGENTS]]).
> One file per item, ordered by impact. Statuses are mirrored here; details live in each file.

## Critical
- [[todo/monitoring-alerting]] — Core DONE ✅ (12 rules live, delivery confirmed, secret rotated); log pipeline **LIVE** (Alloy→Loki 217k+ lines, alloy+loki scrapes verified); Alertmanager + Loki now loopback-bound (AM `11a4979`, Loki `f13b255`; bridge :3004 owner-declined); open: noise soak, issues room read-only, fail2ban decisions, SMART/later rules.
- [[todo/backups]] — In progress · **Borg decided**; declarative job config ready to paste (2 PG dumps + Nextcloud-SQLite quiet hook) → strategos; git-for-archives answered NO

## High
- [[todo/age-keys-to-strategos]] — Not started · agenix identity keys have NO offline copy today; passphrase-archive onto strategos + round-trip drill
- [[todo/slskd-port-forwarding-issue]] — Not started · slskd own-user search times out (GetUserInfoInternalAsync 5000ms); port forwarding via ProtonVPN/gluetun not working; uploads work but browsing own user fails

## Medium
- [[todo/terraform-workflow]] — Partial · remote state + locking, CI drift-check plan, `nix run .#plan`
- [[todo/authentik-policy-revalidation]] — Not started · force username/password re-validation at login when policies change (username: fully feasible; password: force-rotation only — hashes can't be re-checked)
- [[todo/scheduled-security-audit]] — Not started · weekly Hermes cron job that re-inventories versions, cross-checks advisories, and refreshes [[queries/security-audit]]

- [[todo/fail2ban-tuning]] — New (2026-11-10) · aggressive-mode decision + ignoreIP preconditions, first web jail prototype, port-22-removal review
- [[todo/pontos-wifi-drop]] — Not started · Wi-Fi card on pontos (Framework 13 / AMD Ryzen AI 9 HX 370 / Fedora 45) occasionally drops the current Wi-Fi connection
- [[todo/gh-token-hermes-environment]] — Not started · GH_TOKEN in systemd service but not in interactive sessions; blocks `gh` CLI for PR creation

## Low
- [[todo/issues-room-readonly]] — Not started · issues room → send-messages level 50, @erebot PL 50; ⚠️ v12 creators can't be demoted — decide (a) creator exception vs (b) bot-created room

## History
This hub supersedes `ideas/Erebos-Server-TODO.md` (2026-10-15), which was split into the per-item files above on 2026-10-22 when the `todo/` layer was introduced. Completed & deleted items: **wiki-path** (fixed by erebos `2de8521`, verified 2026-10-26) and its follow-up **vault-source-of-truth** (decided 2026-10-26: the source of truth is the checkout at `$WIKI_PATH` — recorded in [[AGENTS]]).
