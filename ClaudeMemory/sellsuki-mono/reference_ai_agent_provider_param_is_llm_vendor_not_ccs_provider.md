---
name: reference_ai_agent_provider_param_is_llm_vendor_not_ccs_provider
description: "ai-agent `?provider=` / ProviderForSource / provider-admin gate all mean the LLM vendor (LLM_PROVIDER_CODE, default openrouter), never a CCS provider like sellsuki/patona"
metadata:
  node_type: memory
  type: reference
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-12T14:36:24.092Z
---

In `backend/sellsuki-ai-agent`, "provider" in usage analytics means the **LLM vendor** (`call.provider` next to `model`,
`LLM_PROVIDER_CODE`, default `openrouter`), not a CCS tenant provider:

- `GET /internal/v1/admin/llm/usage?provider=` → `ProviderForSource` filters the data pipeline by vendor. Its only
  real caller is billing reconciliation (`s.provider = openrouter`). Sending `sellsuki`/`patona` returns an empty or
  meaningless report, not a scoped one. ai-agent !134 did exactly this and was closed (D-591, 2026-12-04).
- The provider-admin gate (`provideradmin`, `IsProviderSystemAdmin`) checks `sellsuki.provider:<LLM_PROVIDER_CODE>`.
  On staging LLM_PROVIDER_CODE is unset → `openrouter`, where only one test account holds a role; real Provider
  Owners get 403 on the provider console's AI usage page (D-592, open).
- Tenant scoping of AI usage is done in management-backend (D-591): it filters the report to the provider's
  companies read from CCS `GET /v1/provider/{code}/company`.
- dev has no ai-agent at all (mgmt dev has no `AI_AGENT_BASE_URL`); AI usage can only be exercised on staging.

**How to apply:** before reading `provider` in ai-agent as a tenant, check which namespace it is; a fake server in
tests that "honours" the param proves nothing (that is how !134's tests passed). Related: [[feedback_verify_absence_claims]].
