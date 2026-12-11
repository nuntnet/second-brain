---
name: reference-commit-only-my-lines-of-a-shared-dirty-file-via-update-index
description: "When a file (docs/decisions/INBOX.md) already carries another session's uncommitted lines, commit only my rows by building the index blob from HEAD + my lines (git hash-object -w, git update-index --cacheinfo); git add -p is not available here"
metadata:
  node_type: memory
  type: reference
  originSessionId: 300c6962-12fa-4740-9aa3-3eb3ab997d45
  modified: 2026-12-11T08:02:17.739Z
---

`docs/decisions/INBOX.md` in the monorepo root routinely holds other sessions' uncommitted rows (2026-11-10: D-320 and D-328..D-338 were in the working tree, not in HEAD). `inbox.py add` appends mine to the same file, so `git add docs/decisions/INBOX.md` would commit their rows under my message, and interactive `git add -p` is not supported in this harness.

What worked:
1. `git show HEAD:<path> > head.md`, read the working file, pick out only my rows (regex on my `D-` ids).
2. Write `HEAD content + my rows` (inserted after the last `| D-` row) to a scratch file.
3. `blob=$(git hash-object -w scratch.md)` then `git update-index --cacheinfo 100644,$blob,<path>`.
4. Check `git diff --cached --stat` shows only my insertions and nothing else is staged, then `git commit` with no pathspec (a pathspec would re-read the working file and pull the other rows in).

**Trap (2026-11-14, AI-442):** the scratch blob file name was reused across turns; when the python step failed on an assert, the shell still ran `hash-object` on the OLD scratch file and staged it, and the commit silently removed four other sessions' committed rows (D-465..468). Rules: chain the python step and `hash-object` with `&&` in the SAME command (or `set -e`), delete the scratch file right after use, and always read `git diff --cached -- <path>` for `-` lines before committing — a removal there is never mine. Also: `inbox.py add` prints the id it actually assigned; read it, ids move while other sessions add rows.

**When the shared INDEX itself holds other sessions' staged files** (2026-12-07, AI-539: `git status` showed dozens of `A` entries — `.context/ladder/...`, `.claude/verify/...`), step 4's "commit with no pathspec" would sweep all of them in. Build the commit off a private index instead: `GIT_INDEX_FILE=<scratch>/tmp.index git read-tree HEAD`, `update-index --cacheinfo` my blobs into it, `write-tree`, `git commit-tree $tree -p HEAD`, `git update-ref refs/heads/<branch> $c $parent`. Then point the SHARED index entries for my paths at the new HEAD blobs (`git update-index --cacheinfo 100644,$(git rev-parse HEAD:<path>),<path>`) — otherwise the shared index still holds the old blob and reads as a staged revert of my commit for the next session that commits.
**That last step can fail on `.git/index.lock`** (2026-12-11, OC-4875: another session held it twice; `update-ref` had already moved HEAD, so my 3 paths read as staged DELETIONS — a new file I added showed `D `). Never `rm` the lock (it is another session's). Retry at once in a wait loop (python: poll `os.path.exists(".git/index.lock")` up to ~90 s, then `update-index --add --cacheinfo <mode>,<sha>,<path>` from `git ls-tree HEAD -- <path>`, `--add` for new files), and confirm `git diff --cached --stat -- <paths>` is empty before pushing.

Afterwards `git diff -- <path>` still shows the other sessions' rows as unstaged, which is the intended state. Related: [[feedback_parallel_sessions_git_safety]], [[reference_decision_inbox_ids_collide_across_branches]].

**Pin the parent, never `HEAD` twice** (2026-12-09, 5d93cddb6): `read-tree HEAD` then `commit-tree -p HEAD` + `update-ref … HEAD` read HEAD at two moments. Another session committed OC-4875 to the same branch in between, so my commit had the OLD tree on the NEW parent and silently reverted their 26 lines (fixed by restoring their blob in a new commit). Do `P0=$(git rev-parse refs/heads/<branch>)` once, then `read-tree $P0`, `commit-tree -p $P0`, `update-ref refs/heads/<branch> $C $P0`: a concurrent commit makes update-ref fail instead of overwriting. Then check `git diff --stat <their sha> <mine>` lists only my paths. Also: in zsh `$P` holding several paths does not split (use `${=P}` or write them out) — that once produced an empty commit.
