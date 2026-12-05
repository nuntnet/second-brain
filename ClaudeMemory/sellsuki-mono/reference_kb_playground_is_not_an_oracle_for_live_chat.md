---
name: reference-kb-playground-is-not-an-oracle-for-live-chat
description: "POST /kb/playground skips ai-agent's escalation gates and retrieves differently from a live chat turn, so \"playground answers, chat hands off\" proves nothing about the KB"
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-05T14:28:44.893Z
---

The KB playground (`POST /v1/workspaces/{ws}/kb/playground`) cannot stand in for a live chat turn. Found while triaging AI-537 on 2026-12-05, at origin/main.

What differs:
- **Gates.** The playground calls ai-agent with `KBPreview=true`, which uses `applyKBPreviewGates` instead of the two gates that escalate a live turn:
  - the no-grounding gate: a figure in the reply while `usedRAG` is empty, at `generate_reply.go` ~961;
  - the hedge-phrase gate: "ไม่มีข้อมูล" / "ไม่สามารถ" / "ไม่ทราบ" score 0.35, below the threshold, at ~1099.
- **Retrieval.**
  - Live: `mode=auto`, top_k 10, query = up to 5 customer bubbles joined, plus 20 history turns, 3 s timeout.
  - Playground: `mode=rag`, top_k 15, the question alone, no history.
- **Escalate.** The playground maps an escalate decision to `status=unavailable` and never shows a handoff.

Either gate makes chat-core send the canned "ยังไม่มีข้อมูลนี้ในระบบ" message (`handover.go:160`) and flip the room to human mode.

**How to apply:** when a tester compares playground output with live chat, do not read the difference as a KB-content gap. Read the turn's `decision_traces` row instead:
- `Score=0.35` → the hedge-phrase gate;
- no score with `reason=low_confidence` → the no-grounding gate;
- `rag_snippet_count` is on the same row.

Related: [[feedback-verify-as-the-user-sees-it]]
