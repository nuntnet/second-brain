---
name: reference-local-ai-stack-cannot-return-rag-core-chunks
description: "The local AI stack (Procfile.ai-mvp) runs only rag-core's API with a fake vector store and no ingest worker, so no live turn can get a rag-core chunk or a 1-40 document workspace; KB-chunk ACs are tier B on staging, and a KB (FAQ) entry is the only local way to put knowledge in a live turn"
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-06T16:49:27.847Z
---

Seen 2026-12-05 on AI-537: two independent verifier runs returned `verified-unreachable` for "live chat searches by chunk".

- `Procfile.ai-mvp` starts rag-core `cmds.api` only. Documents, wiki pages and chunks are written by `cmds.ingest_worker`, which is not started.
- With no `MILVUS_URI` rag-core uses its in-process `FakeKnowledgeStore` and `embedding-fake`: a `mode=rag` search returns 0 hits whatever is uploaded.
- rag-core also needs its own Postgres container `sellsuki-rag-postgres`; when it has exited, `/readyz` is 503 and every live turn stores `degrade / kb_unavailable` (start it with `docker start sellsuki-rag-postgres`).
- The search mode chat-core asks for (`auto` / `rag`) and the `context_budget` it sends to ai-agent are logged and stored nowhere. rag-core records only the executed mode, as the metric `rag_hybrid_retrieval_total{mode=...}`; `decision_traces.kb_chunks[].retrieval_mode` is derived from the chunk id.

- Seen 2026-12-06 on AI-540 (Verify A workspace, gpt-4o-mini): with no knowledge to answer from, a customer line that states a detail ("งบเดือนละ 3000 บาทค่ะ") made the model write the no-information sentence, the text-scored confidence gate gave it 0.35 and the turn ended `escalate / low_confidence` in 4 of 5 and 7 of 9 runs. So an AC about a multi-step playbook reaching its last step (cold to warm, a budget fact stored) cannot get a verifier PASS on local either; tier it B at refinement, or seed KB entries first.

**How to apply:** do not send a verifier to observe chunk retrieval on local. Tier that half B (staging) at refinement, with the metric and `kb_chunks` as the pass signal. What does work locally: create a non-verbatim KB entry through `POST /v1/workspaces/<ws>/kb-entries`, send a customer message with `POST :8099/internal/workspaces/<ws>/messages` (`X-Service-Token`), and read `decision_traces` (`kb_chunks`, `prompt_tokens`); ai-agent can also be called directly at `POST :8101/internal/v1/workspaces/<ws>/reply` and its `answer_trace.kb_admission` read. Try-chat needs flag `ff.chat-core.try-chat`. Related: [[reference_kb_playground_is_not_an_oracle_for_live_chat]], [[reference_chat_core_local_suite_under_load_and_testdb_leftover]].
