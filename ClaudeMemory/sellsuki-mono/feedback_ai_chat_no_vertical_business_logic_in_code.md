---
name: feedback_ai_chat_no_vertical_business_logic_in_code
description: "AI chat serves every business — vertical rules (insurance claim words, regex, \"is insurance\") must be per-workspace data/presets, never Go code; only a generic engine lives in code"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9cb19269-41f5-4776-b0bc-bce8abadf0ff
  modified: 2026-12-12T02:15:42.680Z
---

2026-12-12 on AI-557 (insurance claim-decision guard): the build put a Go regex list (`claim_decision.go` DetectClaimDecision), an `IsInsurance()` vertical, a `workspaces.vertical` column and an insurance env list into chat-core + ai-agent code. nunt: "ถ้าอยู่ใน code ผมจะตกใจมาก ว่าทำไมคุณ hard code business logic แบบนี้ลงไป" — the AI chat system is designed to support every business.

**Why:** every new vertical (or new phrasing) would need a code change + deploy across repos; the platform stops being generic. main already had the right direction (514598b0: floor vertical-neutral, insurance = opt-in preset stored in Workspace.HardRefusalKeywords) and AI-557 regressed it.

**How to apply:** in chat-core / ai-agent, code holds only a generic engine (keyword / proximity / rule evaluator, action = route_to_human). The words, patterns and which workspace gets them are data: per-workspace rules editable in console, presets as seeded data applied at setup. When a brief or card says "for insurance…", design the rule as data first and say so in the brief; flag any business word list or vertical check appearing in Go as a finding. Related: [[feedback_central_service_no_caller_domain]], [[feedback_quality_behaviour_is_default_not_a_flag]].
