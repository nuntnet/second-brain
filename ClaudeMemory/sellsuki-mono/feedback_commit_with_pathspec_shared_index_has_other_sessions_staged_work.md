---
name: feedback_commit_with_pathspec_shared_index_has_other_sessions_staged_work
description: "In the monorepo root another session may have files STAGED; `git add mine && git commit` after a failed step commits THEIR staged work under my message. Always commit with a pathspec (`git commit -- <paths>`) or a temp GIT_INDEX_FILE"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-12T17:53:42.610Z
---

2026-12-13 00:5x: a python heredoc that wrote my ledgers died on an apostrophe; the next line
`git add <my files> && git commit -m …` still ran (`;`-chained). My files were unchanged, so the commit picked up
another session's staged work instead (deletion of docs/cards/AI-469.md + 2 INBOX lines) under my message. Caught it
from `git show --stat`; the commit was unpushed, so `git reset --soft HEAD~1` restored their staged state exactly.

**Why:** the root index is shared with parallel sessions; `git commit` without a pathspec commits everything staged,
not just what I added.
**How to apply:** in the root repo commit only with `git commit -m … -- <my paths>` (commits just those paths even if
others are staged) or the temp-index recipe ([[reference_commit_only_my_lines_of_a_shared_dirty_file_via_update_index]]).
After a temp-index commit, `git reset -q HEAD -- <my paths>` so the shared index does not hold stale copies of my files.
Never `;`-chain a commit after a step that can fail; use `&&` from the first write. Always `git show --stat` the commit.

**Trap inside the fix (2026-12-22):** `git commit -- <path>` commits the WORKING-TREE content of that path, not what
was put in the index. So `update-index --cacheinfo` (my lines only) followed by `git commit -- …/INBOX.md` committed
the whole dirty INBOX.md (other sessions' 176 lines) under my message. For a shared dirty file (INBOX.md) the only
safe path is the temp-index + `commit-tree` + `update-ref` recipe; never name that file in a pathspec commit.
