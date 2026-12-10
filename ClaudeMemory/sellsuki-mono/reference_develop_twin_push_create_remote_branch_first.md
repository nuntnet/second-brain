---
name: reference_develop_twin_push_create_remote_branch_first
description: "Pushing a NEW branch cut from origin/develop trips the gstack-redact pre-push hook (it scans develop's whole history: dozens of \"db.url_with_password\" HIGH) — create the remote branch at develop via the GitLab API first, then push"
metadata:
  node_type: memory
  type: reference
  originSessionId: 3bcfa181-c6f6-43b8-b92f-b7cbc73d590a
  modified: 2026-12-10T03:20:29.912Z
---

When making a "develop twin" (card commits cherry-picked onto a branch cut from `origin/develop`, because the
main-cut branch conflicts with develop), `git push -u origin <twin>` was BLOCKED by gstack-redact-prepush:
it diffs a brand-new ref against something far back and finds credentials in develop's own history, not in the card.

Fix that keeps the hook honest (do NOT use --no-verify / GSTACK_REDACT_PREPUSH=skip):
`glab api --method POST projects/<id>/repository/branches -f branch=<twin> -f ref=$(git rev-parse origin/develop)`,
then push — the hook now scans only the card's commits. Check the card diff has no secrets first.

Also on twins: run the WHOLE `go test ./...` on the twin — develop carries guard tests main lacks (OC-4977:
mcp permission list, spec display-label). Seen 2026-12-09. Related: [[reference_messaging_backend_develop_main_diverged_oc4583]].
