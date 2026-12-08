---
name: reference_qms_two_active_plans_flap_ai_quota_block
description: "AI-534 root cause (2026-12-08) — a company with two active QMS plans of one quota code (exhausted trial + internal-test) gets its AI blocked/unblocked at random; shows up as rag-core 503 + \"ระบบขัดข้องชั่วคราว\" + ai_stop \"kb\""
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-08T14:18:04.514Z
---

Symptom chain on production: customer gets the outage text, room `ai_stop code "kb"`, playground 502/503 — fast, no load.
Real chain: ai-agent `/internal/v1/embeddings` 429 `QUOTA_EXHAUSTED` (4 ms, its own gate) → rag-core retries 2× → 503 →
chat-core maps to "kb unavailable".

Why: QMS `gorm_assign_plans` had two non-revoked `ai-messages` plans for company 612b5454 (trial rev 1 at balance 0,
internal-test rev 2 at 99,899, assigned by hand for AI-530 on 2026-12-03 without revoking the trial). QMS matches with
`Order("priority").First()`, no tie-break → random plan; a write on the empty one is refused → ai-agent `observeExhausted`
sets the company blocked flag; a write on the full one clears it. ai-agent audit `AI_DISABLED_BY_QUOTA` / `AI_RESUMED_AFTER_QUOTA`
flipping with `ceiling=100000 used=101` is the tell.

`InternalRevokeAssignPlan` revokes ALL plans of the code (no revision filter) — revoke + re-assign, or one-row SQL.

How to look fast next time: `kubectl logs sellsuki-ai-agent-0 | grep -E "AI_DISABLED_BY_QUOTA|LLM_ROUTE_CALLED"` (outcome
field), QMS log "quota flow refused this usage", read-only psql pod on `quota-management-secret/DATABASE_QUOTA_POSTGRESQL_URI`
(`gorm_assign_plans`, `gorm_quota`). See [[reference_prod_rds_one_shot_psql_pod]]. Ledger: docs/cards/AI-534.md.

Related facts from the same read: production rag-core reads its own DB `rag_core_python` (DSN in
`sellsuki-rag-core-python-secret/POSTGRES_DSN`, SQLAlchemy `+asyncpg` form — strip it for psql).
