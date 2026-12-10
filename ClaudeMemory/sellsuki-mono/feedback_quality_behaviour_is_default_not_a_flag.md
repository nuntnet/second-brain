---
name: feedback_quality_behaviour_is_default_not_a_flag
description: "nunt 2026-12-10 — a quality/safety behaviour (e.g. empty-reply gate) must be the plain default, not behind a per-workspace flag nobody can see or toggle"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ccfb255b-0fea-477f-99bd-b3126c270359
  modified: 2026-12-10T11:33:30.363Z
---

nunt, 2026-12-10, on discovering that AI-312's empty-reply gate only runs when `ff.chat-core.answer-quality` is on
(and production has no `ai-chat-flags` schema at all, so it is off everywhere): "ทำไมต้องมี flag แบบนี้ เราต้องทำ feature
ให้ดีถูกใจทุกคนอยู่แล้ว ให้ Logic การทำงานเป็นตรงไปตรงมา ไม่ใช่ว่า ต้องมาเปิดปิด flag".

**Why:** a per-workspace flag that no user can toggle (no console control) and that only engineering can write in
central-config makes behaviour differ per workspace invisibly; a guard written for everyone (blank reply → handoff)
silently protects no one in production.

**How to apply:**
- When refining a card, do not propose `ff.chat-core.<x>` "default off" as the safe rollout for a correctness or quality
  behaviour. Ship it as the default; the release gate is staging verification, not a hidden switch.
- A flag is justified only if a user-facing setting exists (console toggle with audit) or a time-boxed kill switch
  with a named removal date. Say which in the card.
- When an existing guard turns out to be flag-gated, raise it as a finding (the guard does not run in prod), not as
  "turn the flag on".
- Related: [[feedback_fix_must_reach_everyone]].
