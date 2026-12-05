---
name: feedback-do-not-edit-a-tree-while-a-test-ladder-compiles-it
description: "A background go test ladder compiles packages one by one; renaming or editing a file in the same tree mid-run gives a false [build failed] for packages not yet compiled, and the run no longer matches one commit"
metadata:
  node_type: memory
  type: feedback
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-05T16:02:14.516Z
---

Own mistake, 2026-12-05, AI-537 (chat-core): I started the full `-p 1` ladder in the background at one commit, then renamed a test file and committed again in the same worktree. `src/use_case` came back `[build failed]` (`open …_test.go: no such file`): the package never ran, and the 207 green packages were a mix of two commits. It cost a re-run and a paragraph of explanation in the ledger.

**Why:** `go test ./...` reads each package's files when it reaches that package, not at the start.

**How to apply:** run a ladder on a tree nobody edits: finish and commit first, or run it from a second detached worktree (or a `git archive` copy) at the sha under test, and keep working in the first. Read `[build failed]` / `[setup failed]` as "did not run", never as a red test. Related: [[feedback_prove_red_script_never_pipe_into_head]], [[feedback_parallel_wave_sessions_cap_agents_and_ladders]].
