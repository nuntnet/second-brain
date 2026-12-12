---
name: reference_review_bot_skips_draft_mrs_push_to_trigger
description: The SRE review bot does not review a Draft MR and does not run again when the MR is undrafted; only a new pushed commit triggers it (seen 2026-12-04 on CCS !511)
metadata:
  node_type: memory
  type: reference
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-12T14:36:28.369Z
---

CCS !511 was opened as Draft; after undrafting, the bot posted nothing for 30+ minutes. It is not a pipeline job
(the failed `code_analyse` job is Sonar, allow_failure). A new commit pushed to the branch triggered a review
within ~10 minutes. A second push after that review did not always get a second round within 40 minutes.

**How to apply:** for an MR opened as Draft, plan to push one meaningful commit after undrafting (docs or the fix
the bot will ask for), not an empty one. If the bot's round 1 already said "nothing blocks" and only a trivial
SHOULD FIX was fixed, merge with `--accept-findings` naming the commit. Related: [[feedback_read_review_bot_before_merging]],
[[reference_mr_merge_sh_misreads_bot_ready_lines]].
