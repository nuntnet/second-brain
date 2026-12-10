---
name: reference_entity_repo_no_ci_mr_merge_refuses
description: "backend/entity (GitLab 536) has no .gitlab-ci.yml and zero pipelines — scripts/mr-merge.sh refuses \"head pipeline is none\" and the merge-guard hook blocks raw merge calls, so a person merges entity MRs (then tags vX.Y.0)"
metadata:
  node_type: memory
  type: reference
  originSessionId: 3bcfa181-c6f6-43b8-b92f-b7cbc73d590a
  modified: 2026-12-10T03:20:29.994Z
---

backend/entity has never had CI (no `.gitlab-ci.yml`; `projects/536/pipelines` is empty; !60/!61 were merged by
hand by nuntawit). `scripts/mr-merge.sh` has no no-CI path and the PreToolUse merge-guard refuses a raw
`PUT .../merge`. So an entity MR is a "person merges" step: say so in the landing report, give the URL, and
remind that the tag (`v0.NN.0`) follows. Consumers that use a raw permission literal until the tag do not
block on it at deploy time.

Seen on OC-4977 entity !62, 2026-12-09. Related: [[reference_mr_merge_sh_misreads_bot_ready_lines]].
