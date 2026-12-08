---
name: reference-pdf-extraction-worker-is-outside-workspace
description: "PDF/xlsx → Markdown extraction (Poppler + pdfplumber, pdf_layout.py) runs in data-pipeline/rag_knowledge_base_data_pipline, which is not a submodule; .codex-worktrees/AI-234-data-pipeline is a different repo"
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-08T14:46:15.419Z
---

rag-core does not extract PDFs. It receives normalized Markdown at `POST /internal/v1/knowledge/documents/upsert`, and it never normalizes or rewrites stored Thai text.

The extraction worker is the GitLab repo `data-pipeline/rag_knowledge_base_data_pipline`, which holds `pdf_layout.py` (Poppler words + pdfplumber geometry). Sources:
- rag-core `table_mapping.py:218`
- `docs/cards/AI-291.md:212`

That repo is **not** in this monorepo's submodules.

`.codex-worktrees/AI-234-data-pipeline` is a different repo, `sellsuki/data-pipeline/ai_chat_data_pipeline` (main last changed 2026-10-28). It has no `pdf_layout.py`.

**DBs, per samx (2026-12-08 chat) + a production read the same day:** the newer `rag-etl-worker` (fed by Kim's
knowledge-connector) writes DB `sellsuki_rag_poc`; the old `rag_knowledge_base_data_pipline` serves DB `sellsuki-rag` for
the old staging web rag.staging.sellsuki.com. Production AI chat's rag-core (`rag-core-python`) reads its OWN DB
`rag_core_python` — neither of those. Checked 2026-12-08 (repo gitlab.sellsuki.com/sellsuki/data-pipeline/rag-etl-worker,
main c6aefc9): rag-etl-worker is a staging PoC ("ยังไม่ deploy prod"), writes Milvus db `sellsuki_rag_poc` (default host
milvus.data-pipeline-dev.staging-th), Postgres `etl_structured_tables`, Delta on S3; no ETL deploy/SparkApplication on prod.
rag-core-python reads none of it (staging pins MILVUS_DB_NAME `sellsuki_rag`; `sellsuki_rag_poc` = Go rag-core's table_catalog).

**How to apply:** for Thai PDF defects, clone or ask for `rag_knowledge_base_data_pipline` instead of searching rag-core. Thai PDF defects include table-vs-text detection, broken sara am (U+0E4D U+0E32), and tone-mark order (AI-539). Searching rag-core for the cause finds nothing.
