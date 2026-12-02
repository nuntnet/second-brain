---
name: project_knowledge_connector_prod_readiness_and_single_replica
description: KC prod readiness handler takes 2.0–3.7s (probe timeout was 1s → 502 google_connection_failed); replica count pinned to 1 by deployment tests until qualification; migrations run by a manual Job
metadata:
  node_type: memory
  type: project
  originSessionId: c0bbaaf9-c856-4741-a704-2b0a7e55e366
  modified: 2026-12-02T17:20:35.291Z
---

Measured 2026-12-02 on production (12× GET /system/readiness via port-forward): 200 every time, **2.0–3.7 s**. The readiness check fans out to ~18 dependencies (`src/use_case/health_check.go`). With `timeoutSeconds: 1` (values-base.yml) the probe failed almost always. The single pod dropped out of the Service now and then, and chat-core Drive calls got 502/503 `google_connection_failed` (AI-530). Fix: timeout 5 s, KC MR !73. Which dependency is slow is still unknown.

- **Replicas:** `deployment/deployment_test.go` pins `replicaCount: 1` "until qualification passes". Adding a replica reverses a recorded decision; don't do it as a side fix.
- **Import worker:** it is a data-pipeline CronJob, not in the KC pod.
- **Migrations:** applied by `deployment/job-migration-production.yaml` per tag, before the Deployment.

**Why:** the next "Drive import flaps" report starts here instead of re-measuring.
**How to apply:** check `kubectl -n sellsuki get events | grep knowledge-connector` for `Readiness probe failed` first; see [[reference_prod_rds_one_shot_psql_pod]] for DB reads.
