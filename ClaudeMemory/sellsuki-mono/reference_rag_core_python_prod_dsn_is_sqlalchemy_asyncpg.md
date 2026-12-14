---
name: reference-rag-core-python-prod-dsn-is-sqlalchemy-asyncpg
description: prod rag-core-python POSTGRES_DSN (secret sellsuki-rag-core-python-secret) is postgresql+asyncpg:// — psql falls back to the local socket unless the +asyncpg suffix is stripped in the pod
metadata:
  node_type: memory
  type: reference
  originSessionId: ea512642-6ec9-4544-95f2-bc973bef878e
  modified: 2026-12-14T11:03:12.273Z
---

The one-shot psql pod pattern ([[reference-prod-rds-one-shot-psql-pod]]) works as-is for chat-core and knowledge-connector DSNs, but rag-core-python's `POSTGRES_DSN` is a SQLAlchemy URL (`postgresql+asyncpg://…`, checked 2026-12-14). psql does not parse it and prints "connection to server on socket /run/postgresql…".

**How to apply:** run `sh -c` in the pod with `psql "$(printf %s "$DSN" | sed -e s/+asyncpg//)"` and pass the SQL as an env var (no single quotes inside a `python3 -c '…'` block). Working example: `docs/release/scripts/ai572-prod-read-only.sh`.
