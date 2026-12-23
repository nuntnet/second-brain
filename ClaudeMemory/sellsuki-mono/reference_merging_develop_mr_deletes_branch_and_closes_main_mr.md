---
name: merging-develop-mr-deletes-branch-and-closes-main-mr
description: "Two MRs from one branch (develop + main); merging the develop one with force_remove_source_branch deletes the branch and GitLab closes the main MR silently 2s later (knowledge-connector !89/!90, 2026-12-23)"
metadata:
  node_type: memory
  type: reference
  originSessionId: ce728c58-5ecc-44e7-9e4f-9ab68d5393d4
  modified: 2026-12-23T04:49:21.847Z
---

When the same source branch has an MR into develop and one into main, merging the develop MR while its `force_remove_source_branch` is true deletes the branch, and GitLab closes the main MR (`closed`, `closed_by` = the merging user, `detailed_merge_status: not_open`). `scripts/mr-merge.sh` does not warn about it.

**Why:** knowledge-connector !89 (develop) merged at 04:39:27 on 2026-12-23, and !90 (main) was closed at 04:39:29. The card looked finished on develop while nothing was going to main.

**How to apply:** before merging the develop MR, check `force_remove_source_branch`; open such MRs with it off, delete the branch only after main. After a develop merge, GET the main MR's state. To recover: push the same commit back to the same branch name, then PUT `state_event=reopen`; the green pipeline of that SHA still counts. Related: [[feedback_git_flow_main_develop_main]], [[feedback_never_chain_mr_merges_through_a_pipe]].
