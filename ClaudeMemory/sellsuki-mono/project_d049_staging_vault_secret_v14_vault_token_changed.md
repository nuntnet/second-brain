---
name: d049-staging-vault-secret-v14-vault-token
description: "D-049/AI-216 finding 2026-12-09 — staging messaging Vault secret v13→v15 key diff; only VAULT_TOKEN changed in v14, no key removed"
metadata:
  node_type: memory
  type: project
  originSessionId: 0c8374ae-1d21-4979-a23d-54475cb23f8e
  modified: 2026-12-09T13:52:04.235Z
---

Staging secret `kubernetes-secret/sellsuki/sellsuki-messaging-common-secret` (compared by nunt with `docs/release/scripts/ai216-staging-vault-key-names-by-version-read-only.sh`, 2026-12-09): v13→v14 (2026-10-24) changed only the VALUE of `VAULT_TOKEN`; v14→v15 (2026-11-05) added `SECRET_STORE_ACTIVE_KEY_ID` and `SECRET_STORE_KEYS`. No key was removed, so the "v14 dropped a key" hypothesis for the 2026-10-27 staging break is dead.

**Why:** leading suspect is a short-TTL `VAULT_TOKEN` expiring ~3 days after 10-24; unproven (no value/TTL seen). Also odd: VAULT_TOKEN/VAULT_ADDR/TEST_KEY live in messaging's secret.
**How to apply:** to close D-049, ask who created v14 for the token TTL or look for 403/permission-denied in messaging pod logs 10-27 09:00–16:00 ICT. Answer not yet written to the inbox (waiting for nunt's OK).
