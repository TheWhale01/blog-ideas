---
title: openNutrition
created: 2026-12-08
updated: 2026-12-08
type: idea
tags: [idea, active, homelab, nutrition, postgresql, nextjs, docker, health]
sources: [https://github.com/DuarteSantos8/openNutrition, https://github.com/DuarteSantos8/openNutrition/blob/main/docs/SELF_HOSTING.md]
confidence: high
---

# openNutrition — Self-hosted Nutrition Tracker

**Status**: Proposed — researched 2026-12-08; implementation not started.

## Problem Statement

Deploy **openNutrition** on Erebos as a self-hosted food, supplement, and body-weight tracker. It is the sister app of **openGym** (already deployed on Erebos) and integrates with it for linked strength/diet tracking.

## Context & Research Findings (2026-12-08)

- **Repository**: https://github.com/DuarteSantos8/openNutrition
- **License**: AGPL-3.0
- **Tech stack**: Next.js (port 3000), PostgreSQL 17, Docker Compose
- **Prebuilt images**: `ghcr.io/duartesantos8/opennutrition` (app) + `ghcr.io/duartesantos8/opennutrition-tools` (seeding/imports) — amd64 & arm64
- **Database**: PostgreSQL 17 (bundled in docker-compose)
- **AI meal photos**: Optional, via local Ollama (`gemma3:4b` runs on CPU) or OpenAI-compatible endpoint
- **Barcode scanner**: Local catalogue + Open Food Facts (requires `OFF_USER_AGENT` for identification)
- **Authentication modes**: Open / Invite-only (`REGISTRATION_OPEN=false`) / No sign-in (`LOGIN_REQUIRED=false`)
- **HTTPS required**: For barcode camera, push notifications, passkeys
- **openGym integration**: Read-only link via pairing code; openGym already deployed on Erebos

## Proposed Solution / Implementation Notes

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Erebos Host                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Traefik (HTTPS)                          │  │
│  │  nutrition.thewhale.fr → forwardAuth (Authentik)            │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                  │
│         ┌────────────────────┼────────────────────┐             │
│         ▼                    ▼                    ▼             │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐     │
│  │ openNutrition │      │ PostgreSQL  │      │   Ollama    │     │
│  │   (Next.js)   │      │    17       │      │  (optional) │     │
│  │  port 3000    │      │  port 5432  │      │  port 11434 │     │
│  └─────────────┘      └─────────────┘      └─────────────┘     │
│         │                    │                    │             │
│         └────────────────────┴────────────────────┘             │
│                              │                                  │
│                    ┌─────────────┐                              │
│                    │ openGym     │  (existing, read-only link) │
│                    └─────────────┘                              │
└─────────────────────────────────────────────────────────────────┘
```

### NixOS Module Structure

Create `sys/containers/opennutrition.nix`:

```nix
{ vars, config, ... }:

{
  virtualisation.oci-containers.containers = {
    opennutrition = {
      image = "ghcr.io/duartesantos8/opennutrition:latest";
      ports = [ "3000:3000" ];
      environment = {
        POSTGRES_PASSWORD_FILE = config.age.secrets.opennutrition-db.path;
        APP_URL = "https://nutrition.${vars.traefik.domain}";
        TRUST_PROXY = "true";
        REGISTRATION_OPEN = "false";  # invite-only
        OFF_USER_AGENT = "openNutrition on Erebos (contact@thewhale.fr)";
        OFF_ENABLED = "true";
      };
      environmentFiles = [
        config.age.secrets.opennutrition.path
      ];
      volumes = [
        "opennutrition-data:/data"
        "opennutrition-imports:/imports"
      ];
      dependsOn = [ "opennutrition-db" ];
    };
    opennutrition-db = {
      image = "postgres:17";
      environment = {
        POSTGRES_PASSWORD_FILE = config.age.secrets.opennutrition-db.path;
        POSTGRES_DB = "opennutrition";
      };
      volumes = [ "opennutrition-db:/var/lib/postgresql/data" ];
    };
    # Optional: Ollama for AI meal photos
    ollama = {
      image = "ollama/ollama:latest";
      ports = [ "11434:11434" ];
      volumes = [ "ollama:/root/.ollama" ];
      extraOptions = [ "--gpus=all" ];  # if GPU available
    };
  };

  # Traefik routing
  services.traefik.dynamicConfigOptions.http = {
    services.opennutrition.loadBalancer.servers = [{
      url = "http://127.0.0.1:3000";
    }];
    routers.opennutrition = {
      rule = "Host(`nutrition.${vars.traefik.domain}`)";
      tls = true;
      service = "opennutrition";
      entrypoints = "websecure";
      middlewares = [ "opennutrition-auth" ];
    };
    middlewares.opennutrition-auth = {
      forwardAuth = {
        address = "http://127.0.0.1:${toString vars.authentik.proxy.port}/outpost.goauthentik.io/auth/traefik";
        trustForwardHeader = true;
      };
    };
  };
}
```

### Secrets Required

| Secret | File | Description |
|--------|------|-------------|
| `opennutrition-db` | `secrets/{env}/opennutrition-db.age` | PostgreSQL password |
| `opennutrition` | `secrets/{env}/opennutrition.age` | App secrets (if any) |

### Terraform (Authentik)

Add to `sys/terraform/opennutrition.nix`:
- Authentik application + group + policy binding
- Outpost attachment for forwardAuth

### Deployment Steps

1. **Add secrets**: Generate `opennutrition-db.age` with `agenix -e`
2. **Add NixOS module**: Include `sys/containers/opennutrition.nix` in configuration
3. **Add Terraform**: Include `sys/terraform/opennutrition.nix`, run `nix run .#apply`
4. **Deploy**: `nixos-rebuild switch`
5. **Seed database**: `docker compose --profile tools run --rm tools npm run db:seed`
6. **Configure**: Set `REGISTRATION_OPEN=false`, create invite codes for users
7. **Link openGym**: In openNutrition Settings → Link openGym (pairing code)

## Tasks

- [ ] Create `sys/containers/opennutrition.nix` module
- [ ] Generate age secrets for database
- [ ] Create `sys/terraform/opennutrition.nix` for Authentik
- [ ] Add module to Erebos configuration
- [ ] Run `nixos-rebuild switch`
- [ ] Seed database with USDA foods
- [ ] Configure invite-only registration
- [ ] Link with openGym (read-only)
- [ ] (Optional) Deploy Ollama for AI meal photos
- [ ] Document in wiki as implemented service

## External References

- **Repository**: https://github.com/DuarteSantos8/openNutrition
- **Self-hosting guide**: https://github.com/DuarteSantos8/openNutrition/blob/main/docs/SELF_HOSTING.md
- **Configuration reference**: https://github.com/DuarteSantos8/openNutrition/blob/main/CONFIGURATION.md
- **Docker images**: `ghcr.io/duartesantos8/opennutrition`, `ghcr.io/duartesantos8/opennutrition-tools`
- **openGym (sister app, already deployed)**: [[docs/erebos/services/opengym]]

## Related Ideas and Dependencies

- [[docs/erebos/services/opengym]] — Sister app; openNutrition links to it read-only
- [[docs/erebos/containers]] — Container deployment pattern
- [[docs/erebos/secrets]] — Age secret management
- [[docs/erebos/terraform]] — Terraform/Authentik workflow