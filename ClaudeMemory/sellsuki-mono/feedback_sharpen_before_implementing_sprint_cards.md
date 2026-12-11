---
name: feedback_sharpen_before_implementing_sprint_cards
description: "nunt 2026-12-11 — when told to implement cards picked from a sprint list, run /sharpen on each first and re-check the card text against code before any build"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 35a5fa54-b54c-4a31-ab66-a04dc3672d6a
  modified: 2026-12-11T16:11:04.620Z
---

When asked to "implement the To Do / In Progress cards of sprint N", nunt interrupted the start of the build with: "แต่ให้ /sharpen ก่อนเริ่มทำ แล้วเช็คเนื้อหาอีกรอบดีๆ" (sharpen first, re-check the content carefully).

**Why:** the sharpen of AI-321/AI-328 that day found the card text wrong in ways that would have wasted the build: a repo missing from the card (chat-core rejected the new mapping kind), an AC impossible as written (lookup only answers approved tables), stale blockers and stale ACs (ranges already shipped by AI-495/500), a second editable home for a binding, and a real-file trap (the same column in two blocks → `conflict`). The cards were written in October and the code had moved.

**How to apply:** for any card pulled from a sprint list (not only ones the user names), run `/sharpen <CARDS>` (docs/workflow/sharpen.md) before the first line of code: ground every AC with `scripts/code-state.py`, re-read real data files if the card cites them, file product forks as inbox entries with defaults, report, and wait for the go-ahead. Then post the rewritten AC as a Jira comment (not a description rewrite) and start building. Related: [[feedback_search_before_declaring_gap]], [[feedback_handoff_claims_check_ledger_and_mr]].
