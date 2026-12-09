---
title: slskd port forwarding issue - own user search timeout
created: 2026-12-08
updated: 2026-12-08
type: todo
tags: [todo, erebos, fix, infrastructure, networking]
priority: High
status: Not started
sources: [https://github.com/slskd/slskd/issues/365, https://github.com/slskd/slskd/issues/1631, https://github.com/slskd/slskd/issues/1870]
---

# slskd Port Forwarding Issue — Own User Search Timeout

## Problem
When searching for own username in slskd web UI, the request fails with:
```
[ERR] An unhandled exception has occurred while executing the request.
System.TimeoutException: The wait timed out after 5000 milliseconds
   at Soulseek.SoulseekClient.GetUserInfoInternalAsync(String username, CancellationToken cancellationToken)
```

No results returned in web UI for own user search.

## Root Cause (from upstream issues)
**This is a port forwarding problem.** Per slskd maintainer jpdillingham:
> "An inability to browse yourself indicates that port forwarding isn't set up properly, as it requires a round trip through your public IP."

When you browse your own user, slskd tries to connect to **YOUR public IP:port** to retrieve your user info. This requires working port forwarding — the Soulseek network routes the request back to you. If port forwarding fails, the connection times out (5000ms default).

**Uploads/downloads initiated by others can still work** (via relay or them connecting to you), but browsing YOUR OWN user fails because it requires a direct inbound connection to your public endpoint.

## Current Setup (Erebos)
- **Container:** `docker.io/slskd/slskd:canary` (Podman)
- **VPN:** `docker.io/qmcgaw/gluetun:latest` (ProtonVPN, Netherlands, `PORT_FORWARD_ONLY=on`)
- **WireGuard MTU:** `1420` (via `WIREGUARD_MTU` env var in gluetun)
- **Port forwarding:** Native gluetun integration via `SLSKD_VPN_PORT_FORWARDING=true` + `SLSKD_VPN_GLUETUN_URL=http://127.0.0.1:8000`
- **Registries:** `docker.io` configured in `virtualisation.oci-containers.registries`
- **Traefik:** `slskd.thewhale.fr` → port 5030 (Authentik forwardAuth)
- **No Auth:** `SLSKD_NO_AUTH=true` (edge auth via Authentik)

## Diagnostic Steps
1. **Check slskd logs for advertised IP/port:**
   - Look for "Listening on" or "External IP" messages at startup
   - Verify the reported IP matches your ProtonVPN exit IP
   - Verify the reported port matches the ProtonVPN forwarded port

2. **Verify ProtonVPN port forwarding:**
   - Check gluetun logs: `journalctl -u gluetun-slskd -f`
   - Look for "Port forwarded" or "Forwarded port" messages
   - Confirm `PORT_FORWARD_ONLY=on` is working (only connects to PF-capable gateways)

3. **Test port reachability from external:**
   ```bash
   # From another machine / VPS
   nc -zv <protonvpn-exit-ip> <forwarded-port>
   ```

4. **Check gluetun control server (port 8000):**
   ```bash
   curl http://127.0.0.1:8000/v1/openvpn/portforwarded
   # Should return the forwarded port
   ```

5. **Enable debug logging in slskd:**
   - Add env: `SLSKD_DEBUG=true`, `SLSKD_SLSK_DIAG_LEVEL=Debug`
   - Restart container: `podman restart slskd`
   - Check logs for connection attempts

## Potential Fixes
| Issue | Fix | Status |
|-------|-----|--------|
| ProtonVPN not forwarding port | Check ProtonVPN account has port forwarding enabled; try different gateway | Pending |
| gluetun not syncing port to slskd | Verify `SLSKD_VPN_GLUETUN_URL` reachable; check gluetun logs for errors | Pending |
| Port mismatch (slskd advertises wrong port) | Ensure `SLSKD_SLSK_LISTEN_PORT` matches forwarded port; or let gluetun auto-set | Pending |
| MTU/jumbo frames causing drops | Set `WIREGUARD_MTU=1420` in gluetun (host MTU 1280 → gluetun default 1420 mismatch) | **Applied** |
| Outdated slskd version | Use `docker.io/slskd/slskd:canary` (issue #1631 fixed in canary) | **Applied** |

## Related Upstream Issues
- **#365** — Exact same error; root cause: port forwarding not working
- **#1631** — General timeout issues; fixed in `canary` version
- **#1870** — Jumbo frames (MTU 9000) cause post-login timeouts
- **#1429** — Cannot view/browse own slsk user (closed, same root cause)

## Acceptance Test
```bash
# 1. Search for own username in web UI — should return results (not timeout)
# 2. Browse own user files — should work
# 3. External connectivity test:
nc -zv <protonvpn-exit-ip> <forwarded-port>
# Should succeed
```

## Related Pages
- [[docs/erebos/containers]] — slskd container config (VPN tunnels + slskd sections)
- [[docs/erebos/services]] — slskd service overview (Request Utilities group)
- [[docs/erebos/secrets]] — slskd.age secret mapping