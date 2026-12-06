---
name: reference_rag_core_ruff_format_touches_unrelated_files
description: "backend/rag-core (Python) is not ruff-format clean: `ruff format src tests` / `make fmt` rewrites ~34 files a card does not own; CI runs only `ruff check`. Format the card's own files by path"
metadata:
  node_type: memory
  type: reference
  originSessionId: a6421560-23e9-4dd9-a0d7-7aee494c4b18
  modified: 2026-12-06T05:44:53.163Z
---

In `backend/rag-core` (Python rag-core, GitLab project 787) the tree is **not** `ruff format` clean.
Seen 2026-12-06 on `main` a5db51b (AI-538): `ruff format src tests` reformatted 35 files, 34 of them
unrelated to the card. `make ci` runs `ruff check` (lint), mypy, import-linter, coverage and the SSE
contract; it does not run `ruff format --check`, so nothing in CI notices either way.

**How to apply:** never run `ruff format src tests` or `make fmt` there, despite the repo's own
`python-conventions.md` saying to run it before commit. Format only the files the card touched:
`.venv/bin/ruff format <path> <path>`. If it already happened, restore the others with
`git checkout -- <files>` built from `git status --short` (review the list first; do not reset).
Same family as [[feedback_parallel_sessions_git_safety]]: a diff that carries files you did not mean
to change.
