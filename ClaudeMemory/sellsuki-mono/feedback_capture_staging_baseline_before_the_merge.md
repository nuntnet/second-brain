---
name: feedback_capture_staging_baseline_before_the_merge
description: "Bug-fix card with a tier-B staging AC: capture the before-fix run on staging BEFORE merging; the deploy can be played by another session within minutes of the merge and the old image is gone"
metadata:
  node_type: memory
  type: feedback
  originSessionId: a6421560-23e9-4dd9-a0d7-7aee494c4b18
  modified: 2026-12-07T11:00:41.785Z
---

For a bug-fix card whose tier-B AC is "base then head" on staging, run the card's questions on staging on the
old image **before** the MR is merged, and store that as the baseline.

**Why:** AI-538, 2026-12-07. rag-core !96 merged at 17:38; the parent session played the three manual staging
deploy jobs at 17:49, before my staging verifier had started. No before-fix run of D5 to D12 exists on staging;
the only "before" is another card's single question and local runs. Nobody did anything wrong: I planned the
baseline for after the merge, and a merged main pipeline can be deployed by any session at any time.

**How to apply (my reading, not nunt's words):** when a card's ledger has a tier-B row that compares before and
after on staging, the baseline is a step of the pre-merge checklist, next to reading the bot. If it was missed,
say plainly "no baseline on this environment" and label every later row with the image that served it; never
call a row captured after the rollout a baseline. Related: [[reference_kb_playground_is_not_an_oracle_for_live_chat]].
