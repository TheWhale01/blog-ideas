---
title: GH_TOKEN not available in Hermes environment
created: 2026-11-26
updated: 2026-11-26
type: todo
tags: [todo, infrastructure, automation, fix]
priority: Medium
status: Not started
sources: []
---

# GH_TOKEN not available in Hermes environment

## Current State
The `GH_TOKEN` is configured in the Hermes systemd service definition (`Environment=GH_TOKEN=...`), but it is **not available** in:
- Interactive shell sessions (this session)
- Tool invocations (e.g., `gh` CLI)
- Subprocesses spawned by the agent

## Gap
Systemd service `Environment=` only applies to processes started *by that service unit*. The Hermes agent runs as a systemd service, but:
1. Interactive Matrix sessions don't inherit service environment
2. Tool calls (terminal, execute_code) run in separate shells without the service env
3. The `gh` CLI needs `GH_TOKEN` or `gh auth login` to authenticate

## Task Checklist
- [ ] Determine the correct way to propagate `GH_TOKEN` to interactive sessions
- [ ] Options to evaluate:
  - [ ] `EnvironmentFile=` in systemd service pointing to a file sourced by shell rc
  - [ ] Export in shell profile (`.bashrc` / `.zshrc`) reading from a secure location
  - [ ] Use `systemctl --user import-environment GH_TOKEN` on session start
  - [ ] Store in a file readable by the agent user (e.g., `~/.config/gh/token`)
- [ ] Implement chosen solution
- [ ] Verify `gh auth status` works in new sessions
- [ ] Test PR creation via `gh pr create` from agent

## Detailed Notes
The quickconf PR branch `feat/comprehensive-readme` is already pushed. The PR needs to be created with:
- Title: `docs: comprehensive README rewrite`
- Draft: true
- Reviewer: @TheWhale01

Currently blocked on `gh` CLI authentication.

## Related Pages

- [[docs/pontos/quickconf]] — The quickconf project this PR is for
- [[docs/erebos/services/hermes-dashboard]] — Hermes dashboard service (also uses GH_TOKEN for PR creation)

## Acceptance Test
```bash
# In a fresh Hermes session
gh auth status
# Should show: "Logged in to github.com as TheWhale01"
gh pr create --repo TheWhale01/quickconf --title "test" --body "test" --draft
# Should succeed (can be cancelled)
```