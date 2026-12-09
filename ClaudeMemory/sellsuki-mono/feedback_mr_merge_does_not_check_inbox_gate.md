---
name: feedback_mr_merge_does_not_check_inbox_gate
description: "scripts/mr-merge.sh and the review bot do NOT run `inbox.py check <CARD>`; in repos with no develop (chat-core, console) every merge is a merge to main, so run the inbox check yourself before mr-merge"
metadata:
  node_type: memory
  type: feedback
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-09T04:08:02.743Z
---

On 2026-12-09 I merged chat-core !285 (AI-545) into main with D-640/642/643 still open: mr-merge.sh passed (pipeline green, bot "ready"), and nothing checked shipping.md §6's gate. chat-core and ai-chat-admin-frontend have no develop, so the MR target IS main.

**Why:** the inbox gate lives only in the rule text; the guard script checks pipeline + bot, not decisions. "Standing approval to merge after gates" does not cover the inbox gate.

**How to apply:** before `scripts/mr-merge.sh` on any MR whose target is main, run `python3 scripts/inbox.py check <CARD>`; if it lists OPEN entries, stop and ask nunt (or merge into develop only, where develop exists). Related: [[feedback_standing_approval_merge_deploy_staging_after_gates]], [[reference_mr_merge_sh_misreads_bot_ready_lines]].
