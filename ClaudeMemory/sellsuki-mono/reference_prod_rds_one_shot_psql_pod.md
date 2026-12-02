---
name: reference_prod_rds_one_shot_psql_pod
description: "prod chat-core and knowledge-connector DBs are RDS (not in-cluster); read/write them with a one-shot postgres:16-alpine pod whose DSN comes from the service's own secret"
metadata:
  node_type: memory
  type: reference
  originSessionId: c0bbaaf9-c856-4741-a704-2b0a7e55e366
  modified: 2026-12-02T17:20:29.915Z
---

Production DBs for chat-core (`sellsuki-chat-core-common-secret` / `DATABASE_CHAT_CORE_POSTGRESQL_URI`) and knowledge-connector (`sellsuki-knowledge-connector-secret` / `DATABASE_KNOWLEDGE_CONNECTOR_POSTGRESQL_URI`) live on RDS `sellsuki-db` (VPC 10.111.0.0/16), not in `datastore/system-postgresql-0` (that pod has no `chat_core` database). Pod exec cannot reach them.

Working pattern (scripts/incident-2026-12-02-switch-model.sh, scripts/ai530-cancel-drive-imports.sh): `kubectl -n sellsuki run <name> --restart=Never --image=postgres:16-alpine --overrides=<json>` with `command: ["psql","$(DSN)",…,"-c",sql]` and env DSN from `secretKeyRef`. Then poll the phase, read `kubectl logs`, and delete the pod. Do NOT use `--rm -i`: attaching races a sub-second pod and loses the output. The DSN is never printed. The script checks that the context contains "production", saves the before-state to `docs/cards/evidence/<CARD>/`, and has check/apply/rollback modes.

nunt runs these scripts ([[user_has_vault_and_prod_access_agent_hands_over_commands]]); the agent can read pods, events and logs with kubectl (Teleport context `teleport.internal.production.sellsuki.com-production-cluster`).
