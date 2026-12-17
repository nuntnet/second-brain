---
name: sellercenter-develop-mr-needs-cherry-pick-branch
description: "sellercenter-frontend main carries SukiSpace work that develop lacks, so a main-cut branch MR'd to develop drags it in; use a `<branch>-develop` cherry-pick. Also its main checkout's node_modules is stale."
metadata:
  node_type: memory
  type: reference
  originSessionId: e65065c1-87a3-46b3-a9da-90995a63eb56
  modified: 2026-12-17T04:09:33.095Z
---

In `frontend/sellercenter-frontend` (seen 2026-12-17), `main` had SukiSpace commits that `develop` did not. A fix cut from `main` merged cleanly into `develop`, but the MR would have carried 46 other commits (~1,400 lines). The team's pattern here is a second branch, `<branch>-develop`, cut from `origin/develop` with the fix cherry-picked; the original main-cut branch is what later goes to `main`.

**How to apply:** before opening a develop MR, run `git log origin/develop..<branch>` and not only a conflict check. A clean merge does not mean a small MR. Re-check first: the gap may have closed. Same idea as [[bola-backend-develop-main-diverged-use-develop-cherry-pick]].

Also: the main checkout's `node_modules` was older than main's `package.json` (design system 0.24.5 vs 0.29.0, no `jsqr`), so a worktree that symlinks it fails 4 tests and the build for no real reason. Run `bun install --frozen-lockfile` in the worktree (takes seconds).
