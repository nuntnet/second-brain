---
name: reference_mr_merge_sh_misreads_bot_ready_lines
description: "scripts/mr-merge.sh refuses \"unclear\" when the review bot's Result line says resolved/ready in free wording; read the line, then --accept-findings with the reason"
metadata:
  node_type: memory
  type: reference
  originSessionId: c0bbaaf9-c856-4741-a704-2b0a7e55e366
  modified: 2026-12-02T17:20:23.848Z
---

`scripts/mr-merge.sh <submodule> <iid>` refuses with `REFUSED: review bot is not clean — unclear:` whenever the bot's `Result:` line is worded freely, even when it says the MR is ready. Seen 2026-12-02 on chat-core !279 ("0 actionable … 1 informational nit … Ready to merge") and on ai-agent !133 round 2 ("2 actionable findings resolved … ready to merge").

**How to apply:** read the full Result line yourself (and every SHOULD/MUST finding). If it truly says ready, re-run with `--accept-findings "<quote the bot's verdict + why>"`. The reason is posted on the MR. Never use it to skip a real open SHOULD FIX — fix those first ([[feedback_read_review_bot_before_merging]]). Direct `glab api …/merge` is blocked by a PreToolUse hook that points to this script.
