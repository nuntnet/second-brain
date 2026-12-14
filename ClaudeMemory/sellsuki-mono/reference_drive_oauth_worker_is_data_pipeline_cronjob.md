---
name: reference-drive-oauth-worker-is-data-pipeline-cronjob
description: the Drive OAuth import worker that writes Drive files into prod rag-core-python is CronJob data-pipeline/knowledge-connector-oauth-worker (image knowledge-connector-worker); its source is not in any submodule
metadata:
  node_type: memory
  type: reference
  originSessionId: ea512642-6ec9-4544-95f2-bc973bef878e
  modified: 2026-12-14T11:03:16.419Z
---

Console Drive import → chat-core BFF → knowledge-connector (`drive_oauth_import`, holds `publication_audience`) → worker claims the job → rag-core-python ingest (`visibility` / `acl`). On prod (2026-12-14) that worker is CronJob `data-pipeline/knowledge-connector-oauth-worker`, image `registry.fountain.sellsuki.com/service/knowledge-connector-worker:v1.0.2`. Grepping rag-core, KC or chat-core for `worker/claim` / `lease_token` finds nothing: the Python worker lives in another repo.

**How to apply:** when a Drive document's audience/visibility disagrees between the console label (KC) and retrieval (rag-core), the mapping happens in that worker, so read both DB rows before blaming rag-core retrieval. Related: [[reference-pdf-extraction-worker-is-outside-workspace]].
