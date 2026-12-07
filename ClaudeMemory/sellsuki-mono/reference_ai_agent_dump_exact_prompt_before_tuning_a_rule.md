---
name: reference_ai_agent_dump_exact_prompt_before_tuning_a_rule
description: "ai-agent says 'no information' (escalate 0.35) with the right evidence admitted: dump the exact assembled prompt of that turn before touching any prompt rule; code can have annotated the entry (AI-489 CONDITION MISMATCH marker)"
metadata:
  node_type: memory
  type: reference
  originSessionId: a6421560-23e9-4dd9-a0d7-7aee494c4b18
  modified: 2026-12-07T16:10:04.274Z
---

When a live turn escalates `low_confidence` 0.35 with the right chunk `included_full`, the model wrote "no
information" itself. Before changing or adding a prompt rule, dump the exact prompt of that turn and read it.

**Why:** AI-538, 2026-12-07. Two range-rule prototypes were measured against a premise ("the rule misleads the
model") while the answer page was in fact prefixed by code with `[CONDITION MISMATCH: age: entry=3 customer=68. Do
not quote figures from this entry.]`: AI-489's age pattern matched "age" inside the worker's heading "## Page 3".
About 100 model runs were spent before the dump; the dump took ten minutes.

**How to apply:**
- The response of `POST /internal/v1/workspaces/<ws>/reply` (`try_chat: true`) already shows it:
  `answer_trace.condition_match.flagged`. Look there first; on staging the same field is in `decision_traces`.
- Full prompt: a scratch `_test.go` in `src/use_case/agent` that unmarshals a saved request into `agent.Request`,
  runs `GenerateReply` with the package's `fakeLLM` and writes `lastSystem` + `lastMessages`. Delete it after.
- Rule variants without a rebuild: `POST /internal/v1/llm` (headers `X-Service-Token`, `X-Caller-Service`; body
  `workspace_id, company_id, model, messages, max_tokens, call_kind:"system", tier_path:"kb_preview"`) sends an
  edited copy of the dumped prompt to the real model. Scripts: `docs/cards/evidence/AI-538/unit2/llm_probe.py`.
- Measured there (gpt-4o-mini): a stated range ("1 เดือน 1 วัน – 70 ปี") is not used reliably under the AI-339
  no-row rules, and loosening them produces "68 cannot" answers. Do not retry that wording route without a new idea.

Related: [[reference_prompt_instruction_shown_is_followed_gate_in_code]], [[reference_kb_playground_is_not_an_oracle_for_live_chat]].
