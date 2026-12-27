---
name: reboot-wipes-scratchpad-and-stops-docker
description: "A machine reboot empties the session scratchpad (scripts, pinned binaries, Go cache, agent worktrees) and leaves Docker Desktop off; local merge commits survive in the object DB"
metadata:
  node_type: memory
  type: reference
  originSessionId: 58cbf2ae-c13e-4f06-a92f-37cd3655eb32
  modified: 2026-12-27T16:39:13.333Z
---

On 2026-12-27 22:38 the machine rebooted mid-session. What was lost and what survived:

- **Lost:** everything under `/private/tmp/claude-501/s/<id>/scratchpad` — helper scripts (inbox add / private-index commit templates), the pinned `oasdiff` v1.35.0 binary, the Go build cache, logs, and agent worktrees (git then lists them as `prunable`; `git worktree prune -v` clears only those).
- **Lost:** running subagents (they report "didn't finish before the previous session ended").
- **Off:** Docker Desktop, so no local Postgres; integration shards fail until `open -a Docker` (outside the sandbox) brings `sellsuki_mono-postgres-1` back (~1 min). Load average was ~85 for the first minutes; wait before starting a ladder.
- **Survived:** commits made in a detached scratchpad worktree stay in the submodule's object database, so a merged trial tree can be recreated with `git worktree add --detach <path> <sha>` instead of redoing the merges.

**How to apply:** a script or binary that will be needed again in a later turn belongs somewhere durable (repo `scripts/`, or `.context/`), not only in the scratchpad. Ask agents to print the sha of any trial merge tree in their report. See also [[tmpdir-is-shared-between-sessions-use-scratchpad]].
