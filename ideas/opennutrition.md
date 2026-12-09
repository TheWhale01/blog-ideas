---
title: openNutrition
created: 2026-12-08
updated: 2026-12-08
type: idea
tags: [idea, active, homelab, nutrition, postgresql, nextjs, docker, llama-cpp, health, bare-metal]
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
- **Tech stack**: Next.js (port 3000), PostgreSQL 17 (bare metal systemd service), llama-cpp (bare metal systemd service on 127.0.0.1:8080), Docker Compose for Next.js only
- **Database**: PostgreSQL 17 (existing bare metal service — add `opennutrition` database)
- **AI meal photos**: Optional, via existing **llama-cpp** service on 127.0.0.1:8080 (LFM3-1.7B Q6_K, OpenAI-compatible `/v1` endpoint)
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
│  │ openNutrition │      │ PostgreSQL  │      │  llama-cpp  │     │
│  │   (Next.js)   │      │    17       │      │  (LFM3)     │     │
│  │  port 3000    │      │  port 5432  │      │  port 8080  │     │
│  │  (container)  │      │  (bare metal)│     │  (bare metal)│     │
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

Create `sys/containers/opennutrition.nix` (only the Next.js container; PostgreSQL and llama-cpp are bare metal):

```nix
{ vars, config, ... }:

{
  virtualisation.oci-containers.containers = {
    opennutrition = {
      image = "ghcr.io/duartesantos8/opennutrition:latest";
      ports = [ "3000:3000" ];
      environment = {
        # PostgreSQL (bare metal service on Erebos)
        DATABASE_URL = "postgresql://opennutrition:${builtins.readFile config.age.secrets.opennutrition-db.path}@127.0.0.1:5432/opennutrition?schema=public";
        # llama-cpp (bare metal service on Erebos) for AI meal photos
        AI_PROVIDER = "openai";
        AI_BASE_URL = "http://127.0.0.1:8080/v1";
        AI_MODEL = "LFM3-1.7B";
        # App config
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

### PostgreSQL Database Setup (bare metal)

Add the `opennutrition` database and user to the existing PostgreSQL service (`sys/services/postgresql.nix`):

```nix
# In sys/services/postgresql.nix, add to users/databases:
users = {
  # ... existing users ...
  opennutrition = {
    ensureDBOwnership = true;
    passwordFile = config.age.secrets.opennutrition-db.path;
  };
};
databases = {
  # ... existing databases ...
  opennutrition = { owner = "opennutrition"; };
};
```

### llama-cpp Integration

The existing `services.llama-cpp` service runs on `127.0.0.1:8080` with the **LFM3-1.7B Q6_K** model and exposes an OpenAI-compatible `/v1` endpoint. No additional configuration needed — just point openNutrition to it:

```bash
AI_BASE_URL=http://127.0.0.1:8080/v1
AI_MODEL=LFM3-1.7B
AI_PROVIDER=openai
```

### Secrets Required

| Secret | File | Description |
|--------|------|-------------|
| `opennutrition-db` | `secrets/{env}/opennutrition-db.age` | PostgreSQL password for `opennutrition` user |

### Terraform (Authentik)

Add to `sys/terraform/opennutrition.nix`:
- Authentik application + group + policy binding
- Outpost attachment for forwardAuth

### Deployment Steps

1. **Add secrets**: Generate `opennutrition-db.age` with `agenix -e`
2. **Add PostgreSQL user/database**: Update `sys/services/postgresql.nix` with `opennutrition` user/database
3. **Add NixOS module**: Create `sys/containers/opennutrition.nix` (Next.js container only)
4. **Add Terraform**: Create `sys/terraform/opennutrition.nix` for Authentik, run `nix run .#apply`
5. **Deploy**: `nixos-rebuild switch`
6. **Seed database**: `docker compose --profile tools run --rm tools npm run db:seed` (run from openNutrition repo checkout)
7. **Configure**: Set `REGISTRATION_OPEN=false`, create invite codes for users
8. **Link openGym**: In openNutrition Settings → Link openGym (pairing code)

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
- **Existing Erebos services**: [[docs/erebos/services]] — PostgreSQL, llama-cpp

## Related Ideas and Dependencies

- [[docs/erebos/services/opengym]] — Sister app; openNutrition links to it read-only
- [[docs/erebos/services]] — Existing PostgreSQL and llama-cpp services
- [[docs/erebos/containers]] — Container deployment pattern (Next.js only)
- [[docs/erebos/secrets]] — Age secret management
- [[docs/erebos/terraform]] — Terraform/Authentik workflow