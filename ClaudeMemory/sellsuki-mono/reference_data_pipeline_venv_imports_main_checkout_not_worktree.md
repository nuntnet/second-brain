---
name: reference-data-pipeline-venv-imports-main-checkout-not-worktree
description: The rag_knowledge_base_data_pipline .venv has knowledge_connector_worker installed from the MAIN checkout; ad-hoc python run in a worktree silently imports the old code unless PYTHONPATH=src (pytest is fine via pyproject pythonpath)
metadata:
  node_type: memory
  type: reference
  originSessionId: 070b8709-3ae9-402c-aa27-e1741c491a9e
  modified: 2026-12-07T03:18:07.373Z
---

Worktrees of `data-pipeline/rag_knowledge_base_data_pipline` have no `.venv`, so you borrow
`/Users/nunt/sellsuki_mono/data-pipeline/rag_knowledge_base_data_pipline/.venv/bin/python`. That venv
has the package installed from the main checkout, so `python -c "import knowledge_connector_worker..."`
run from a worktree imports the MAIN checkout's `src/`, not your branch, and prints old output without
any error.

Seen 2026-12-07 (AI-539): a sanity script showed Precious page 4 with no table while the AC-01 test
passed. pytest is not affected, because `pyproject.toml` sets `pythonpath = ["src"]`, and prove-red
mutations in the worktree did turn tests red.

**How to apply:** for any ad-hoc script in a worktree, use `PYTHONPATH=src <venv python> ...` from the
worktree root, and print `<module>.__file__` once to prove which tree was imported. Put the same line
in every verifier brief. Related: [[reference_monorepo_worktree_from_main_lacks_ai_submodules_and_tooling]].
