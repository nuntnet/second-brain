---
name: project_ai_chat_reply_path_redesign_decisions_2026_12_14
description: "nunt approved 6 reply-path decisions 2026-12-14 (bot stays on no-evidence, auto-return on, chat moves on, follow-up on) — design doc PROPOSAL, no cards yet"
metadata:
  node_type: memory
  type: project
  originSessionId: 78b38b6c-036d-45a5-a343-b52cb993e6dd
  modified: 2026-12-14T15:22:44.738Z
---

On 2026-12-14 nunt asked for a redesign of the AI chat reply path and answered its six PO decisions with "ตามที่เสนอ" (all as proposed). Doc: `docs/design/ai-chat-reply-path-redesign-2026-12-14.md` (Status PROPOSAL, uncommitted when written, no cards yet).

The six answers:
- ก: KB has no answer → the bot stays in the room (`answer_flagged`: model's own reply + staff notified), no whole-room handover.
- ข: figure from a wrong table row → one repair call, then send without the figure + flag staff (not a handover).
- ค: a room waiting for a human times out back to the bot at 15 min by default (changes AI-167's default; the customer-asked-for-a-human veto stays).
- ง: `chat_moves_enabled` on by default (existing workspaces: decide when cards are written).
- จ: follow-up to a silent customer on by default, once, inside Messenger's 24h window (conflicts with AI-357 "off by default").
- ฉ: per-workspace no-data text not needed; D-119 then applies only to `handover` text.

**Why:** the trace found 49 points per turn that replace/cut the model's reply (43 enforcing); six causes share one no-data text and flip human_mode with no return. This extends D-060 ("ไม่ควรเอาข้อความตัดหาย") to all quality gates.

**How to apply:** do not re-ask these six. Cards that conflict and need a note when cards are written: AI-446 (contact given → handover), AI-357, AI-167/AI-164, AI-428. Keep the checkpoint "position derived from facts, never from a snapshot" rule — the redesign adds conversation memory (asked slots, open questions, promises), not a stored step. Related: [[feedback_never_cut_ai_reply_gates_observe_only]], [[feedback_quality_behaviour_is_default_not_a_flag]], [[feedback_ai_chat_no_vertical_business_logic_in_code]].
