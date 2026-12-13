---
name: rps-backfill-tool-staging-job-and-remove-mode
description: How to run rps backfill-role-permission (grant or --remove) on staging with a newer image than the deployed pod; review bot often skips rps MRs
metadata:
  node_type: memory
  type: reference
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-13T06:33:07.317Z
---

rps `/app/backfill-role-permission` has `--remove` since 2026-12-13 (rps !215, main efa95667). It undoes a grant through repository UpdateRole, so the Postgres array and the Keto tuples change together. The API refuses edits to system roles, so this tool is the only clean path.

**Run it with an image newer than the deployed pod:** use a one-off Job instead of `kubectl exec`. Template: `docs/release/jobs/pcr-rps-junk-remove-{dry,apply}-staging.yaml`.
- The runtime image is alpine, so `/bin/sh -c` works.
- Env from secret `sellsuki-role-and-permission-management-secret`:
  - `POSTGRES_DB_ROLE_SERVICE_URI` → `DATABASE_ROLE_POSTGRESQL_URI`
  - `REDIS_HOST` / `REDIS_PASSWORD` → `DATABASE_REDIS_LOCK_ADDR` / `DATABASE_REDIS_LOCK_PASSWORD`
- Plain env: Keto `keto-read.share:80` / `keto-write.share:80`, Redis lock DB `0`.
- Put non-ASCII codes in env values, written with `ensure_ascii=False`. `json.dumps` surrogate escapes break the YAML parser.

**Review bot:** it skips some rps MRs entirely (!213, !215). `scripts/mr-merge.sh` then refuses with "no review-bot review", and merging needs `--accept-findings "<why>"`, which posts that reason on the MR.

Related: [[feedback_compare_command_outputs_with_rtk_proxy]]
