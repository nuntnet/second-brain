---
name: reference-kratos-ui-return-to-guard-refuses-bola-hosts
description: "\"Requested original URL is not allowed\" on accounts.* is kratos-ui-go's PAT-1526 guard, not Kratos; allow = CCS provider domains + WHITELIST_DOMAIN glob; BOLA bearyweb hosts need WHITELIST_DOMAIN"
metadata:
  node_type: memory
  type: reference
  originSessionId: 41e18883-006c-4805-a6b9-c81e971f2045
  modified: 2026-12-13T10:03:37.076Z
---

The 400 "Requested original URL is not allowed" at `accounts.<env>.sellsuki.com/login?return_to=…` comes from kratos-ui-go's own return_to guard (PAT-1526, `pkg/services/returnto`), NOT from Kratos `allowed_return_urls` (share/ory-helm). Checking ory-helm first wastes time.

The guard allows a target only if it is https on a CCS domain of the deployment's `PROVIDER_CODE` (`patona` everywhere; `ListProviderDomains` on dev = root `patona.online`, staging = none, 2026-12-13), or on `CONSOLE_BASE_DOMAIN`, or it matches the legacy `WHITELIST_DOMAIN` glob in `deployment/values-*.yml`.

BOLA web (bearyweb.com) is none of those, so when the guard reached dev (develop) and staging (main image ed6af926, 2026-12-12) every BOLA login broke. The fix was kratos-ui-go !205 (develop) / !206 (main), which adds the exact BOLA hosts to `WHITELIST_DOMAIN`, including prod `bola.bearyweb.com`. Prod tag v1.7.0 predated the guard. Any other non-provider product host will hit the same wall.

Quick probe (no login needed): `curl -s -o /dev/null -w '%{http_code}' 'https://accounts.dev-th.sellsuki.com/login?return_to=<url>'`. 400 means refused, 302 means allowed.

Related: [[reference-bola-backend-develop-main-diverged-use-develop-cherry-pick]] (kratos-ui-go main↔develop also drift: same cherry-pick `-develop` branch pattern used).
