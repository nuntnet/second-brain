---
name: reference_codex_worktrees_dir_holds_standalone_clones
description: "~/.codex/worktrees is not only git worktrees — it holds standalone clones (e.g. ai-chat-data-pipeline) and nested sellsuki_mono worktrees; `git worktree remove` reports 'not a working tree' for most, so rm -rf deletes clones with their local-only branches"
metadata:
  node_type: memory
  type: reference
  originSessionId: 41e18883-006c-4805-a6b9-c81e971f2045
  modified: 2026-12-01T12:38:43.914Z
---

Found 2026-11-27 while clearing disk on nunt's request ("ลบ ~/.codex/worktrees").

- Most entries are linked worktrees of `/Users/nunt/sellsuki_mono/.git/modules/<submodule>`, but `git worktree remove --force <path>/` failed with "is not a working tree" (path form mismatch), so the cleanup fell back to `rm -rf` and then `git worktree prune` in each module.
- `ai-chat-data-pipeline/` was a **standalone clone** (its own `.git`, a "main working tree"), with other Codex worktrees pointing at it. Deleting it deletes every local-only branch in it — I only checked the checked-out HEADs, not all branches.
- Branch refs of the linked worktrees live in the submodule's common dir and survive (e.g. unpushed `codex/ux-leads-ui-20261030` a58805bb stayed in frontend/ai-chat-admin-frontend).

**How to apply:** before deleting anything under ~/.codex (or any agent's scratch dir), classify each dir with `git rev-parse --git-common-dir`: if the common dir is inside the dir itself, it is a clone — run `git for-each-ref refs/heads` + `git branch -r --contains` per branch and report unpushed ones before deleting. Related: [[feedback_user_runs_codex_in_parallel]].
