---
name: reference-review-bot-silent-on-bola-backend-and-ccs2
description: SRE review bot has posted nothing on bola-backend MRs since !323 and CCS2 (sellsuki-company-management-frontend) since !54 (both ~2026-12-11); merges there need --accept-findings plus an own independent review
metadata:
  node_type: memory
  type: reference
  originSessionId: 41e18883-006c-4805-a6b9-c81e971f2045
  modified: 2026-12-20T03:00:13.494Z
---

The SRE review bot stopped commenting on `backend/bola-backend` after MR !323 and on CCS2 after !54 (observed 2026-12-11, still silent 2026-12-18 on BOLA-442 !330 / !67).

**How to apply:** don't wait for a bot Result line on these repos. Merge via `scripts/mr-merge.sh <path> <iid> --accept-findings "<why>"` only after an independent reviewer subagent (not the author) has read the diff, and record that review in the card ledger before the branch goes to `main`. Related: [[reference_mr_merge_sh_misreads_bot_ready_lines]], [[feedback_read_review_bot_before_merging]].
