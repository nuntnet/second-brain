---
name: reference_ccs_env_facts_invite_host_chat_allowlist_agent_pod
description: "Measured env facts 2026-12-04 — invitation SPA host is join.* (invitation.* does not resolve); dev chat allow-list 'insurance' provider does not exist; ai-agent pod listens on 127.0.0.1:80 (localhost→IPv6 refused)"
metadata:
  node_type: memory
  type: reference
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-12T14:36:39.303Z
---

- **Invitation SPA host** = `join.dev-th.sellsuki.com` / `join.staging-th.sellsuki.com` / `join.sellsuki.com`
  (CCS `INVITATION_FRONTEND_URL`). `invitation.staging-th.sellsuki.com` and `invitation.sellsuki.com` do not resolve.
  CCS2's `.env.*` had them wrong (dev unset → link on the CCS2 host); fixed by CCS2 !50 (PAT-2910).
- **Dev chat**: CCS `CHAT_CORE_ENABLED_PROVIDER_CODES` unset on dev → envDefault `insurance`, and provider `insurance`
  does not exist on dev (`/v1/provider/insurance/apps` → 404). Every chat-workspace create on dev is refused by the
  allow-list; PAT-2739's catalog gate is a no-op there. Chat ACs need staging (`insurance,patona`).
- **ai-agent on staging** is StatefulSet `sellsuki/sellsuki-ai-agent`; main auto-deploys there. Inside the pod use
  `http://127.0.0.1:80` — `localhost` resolves to `::1` and is refused; 8101 is only the local-stack port. Spool at
  `/var/lib/sellsuki-ai-agent/usage-spool` (`parked/` subdir). Service-token calls: exec in the pod with its
  `$SERVICE_TOKEN` env so the token never leaves it (`docs/release/scripts/ai450-staging-requeue.sh`).

Related: [[reference_ai_agent_provider_param_is_llm_vendor_not_ccs_provider]].
