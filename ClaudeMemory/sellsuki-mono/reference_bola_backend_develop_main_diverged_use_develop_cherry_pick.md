---
name: reference_bola_backend_develop_main_diverged_use_develop_cherry_pick
description: "bola-backend main carries ~79 files develop lacks (BOLA-228/229/237/439, Plan 2); any main-cut branch conflicts with develop at src/use_case/use_case.go — use a `<branch>-develop` cherry-pick branch for the develop MR"
metadata:
  node_type: memory
  type: reference
  originSessionId: 41e18883-006c-4805-a6b9-c81e971f2045
  modified: 2026-12-13T07:36:58.727Z
---

Seen 2026-12-13 (BOLA-438). `origin/develop..origin/main` in bola-backend includes BOLA-228 capabilities + Keto
`initPermissionRepository`, BOLA-229 license, BOLA-237 QMS consumer, BOLA-439 plan_id quarantine + backfill worker,
SukiSpace Plan 2 deploy values. Develop has AI-392 `staffLineLinkRepository` in the same `UseCase` struct spot.

So a branch cut from main (git flow) is `cannot_be_merged` into develop, and merging it would push all of that
main-only work (incl. a migration and a Kafka consumer) onto dev.

**How to apply:** for the develop MR, cut `<branch>-develop` from origin/develop and cherry-pick only the card's
commits (repo convention: `feature/BOLA-336-…-develop`, `feature/OC-4514-…-develop`). Resolve `cmd/bola_server/helper.go`
by keeping develop's `permission_repository.NewDummy()`. Keep the original branch's MR targeted at main (Draft until
dev passes). Re-check with `git merge-tree --write-tree origin/develop origin/main` — it stops being true once
develop catches up. Same pattern in other repos: [[reference_rps_and_management_backend_develop_main_diverged]].
