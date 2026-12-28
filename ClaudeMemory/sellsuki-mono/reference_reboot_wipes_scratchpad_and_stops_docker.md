---
name: reboot-wipes-scratchpad-and-stops-docker
description: "A machine reboot empties the session scratchpad (scripts, pinned binaries, Go cache, agent worktrees) and leaves Docker Desktop off; local merge commits survive in the object DB"
metadata:
  node_type: memory
  type: reference
  originSessionId: 58cbf2ae-c13e-4f06-a92f-37cd3655eb32
  modified: 2026-12-28T01:18:49.974Z
---

On 2026-12-27 22:38 the machine rebooted mid-session. What was lost and what survived:

- **Lost:** everything under `/private/tmp/claude-501/s/<id>/scratchpad` — helper scripts (inbox add / private-index commit templates), the pinned `oasdiff` v1.35.0 binary, the Go build cache, logs, and agent worktrees (git then lists them as `prunable`; `git worktree prune -v` clears only those).
- **Lost:** running subagents (they report "didn't finish before the previous session ended").
- **Off:** Docker Desktop, so no local Postgres; integration shards fail until `open -a Docker` (outside the sandbox) brings `sellsuki_mono-postgres-1` back (~1 min). Load average was ~85 for the first minutes; wait before starting a ladder.
- **Off:** the overmind stack. `.overmind.sock` is left stale (`overmind status` → "connection refused"); `overmind quit; rm -f .overmind.sock; make dev` brings it back. Seen 2026-12-28: with the Go cache cold, `make dev` builds ~24 Go services at once, load average went past 500 and no Go port answered after 7 minutes (only the Vite frontends were up). Start it early and wait in a background until-loop; do not send a verifier or run a ladder on top of it.
- **Survived:** commits made in a detached scratchpad worktree stay in the submodule's object database, so a merged trial tree can be recreated with `git worktree add --detach <path> <sha>` instead of redoing the merges.

**How to apply:** a script or binary that will be needed again in a later turn belongs somewhere durable (repo `scripts/`, or `.context/`), not only in the scratchpad. Ask agents to print the sha of any trial merge tree in their report. See also [[tmpdir-is-shared-between-sessions-use-scratchpad]].
