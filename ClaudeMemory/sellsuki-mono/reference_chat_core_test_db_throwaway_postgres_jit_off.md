---
name: chat-core-test-db-throwaway-postgres-jit-off
description: chat-core integration tests crawl (35-50 s per test, 30 min timeout) on the shared local Postgres; a throwaway container with fsync off AND jit=off runs all 434 in about 15 minutes, one database per shard
metadata:
  type: reference
---

The slowness is JIT-compiling gorm's `information_schema` queries on every per-test migration, not disk. A tmpfs container alone did not help; `jit=off` made it about 5 times faster (2026-12-24, AI-612).

`docker run -d --rm --name <card>-testpg -p 127.0.0.1:556NN:5432 --tmpfs /var/lib/postgresql/data:size=3g -e POSTGRES_PASSWORD=postgres postgres:16-alpine -c fsync=off -c synchronous_commit=off -c full_page_writes=off -c jit=off -c max_connections=400`

Then `createdb` one database per shard and set `CHAT_CORE_TEST_POSTGRESQL_URI`; run `scripts/ci-integration-shard.sh $i 3` three at once, unit after with `-timeout 40m` (the conversation route package alone passes 10 min on a loaded machine and dies as "test timed out"). Stop only your own container at the end. See [[reference_tmpdir_is_shared_between_sessions_use_scratchpad]].
