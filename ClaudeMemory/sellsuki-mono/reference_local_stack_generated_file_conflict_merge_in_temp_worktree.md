---
name: local-stack-generated-file-conflict-merge-in-temp-worktree
description: When local-stack.sh add refuses on a generated file (spec.gen.go), merge in a temp worktree from local/stack, regenerate, then ff-only the main checkout
metadata:
  type: reference
---
`scripts/local-stack.sh add` refuses any conflict. When the only conflict is a generated file (backoffice-api `spec/v1/spec.gen.go`, because another card on the stack also changed `v1.yaml`):

1. `git worktree add -b tmp/<x> <path> local/stack` (unsandboxed — .git/worktrees is read-only in the sandbox)
2. merge `origin/<branch>`, take either side of the generated file, run `make gen-http-fiber`, `go build ./...`, commit
3. in the main checkout: `git merge --ff-only tmp/<x>`. If another session committed onto local/stack meanwhile, merge `local/stack` into tmp first, rebuild, ff again
4. remove the worktree + tmp branch

The running checkout never sits half-merged (air would build a broken tree). The branch is not in the script's list, so a `rebuild` drops it — re-do then. See [[local-stack-add-conflict-means-stale-stack-simulate-rebuild]].
