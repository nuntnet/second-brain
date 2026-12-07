---
name: reference_ai_agent_unit_suite_sandbox_off_redis_packages_p1
description: "sellsuki-ai-agent full `go test ./src/... ./cmd/...`: sandbox off (httptest binds a port), breaker_repository + quota_repository share one test Redis and fail when run together (-p 1), offline flags GOPROXY=off GOFLAGS=-mod=readonly; repo has no develop branch"
metadata:
  node_type: memory
  type: reference
  originSessionId: a6421560-23e9-4dd9-a0d7-7aee494c4b18
  modified: 2026-12-07T16:10:04.374Z
---

Running the whole unit suite of `backend/sellsuki-ai-agent` from an agent session (seen 2026-12-07, AI-538):

- Inside the Bash sandbox many packages panic with `httptest: failed to listen on a port … operation not
  permitted`. That is the sandbox, not the code: run the suite with the sandbox off.
- `src/repository/breaker_repository` and `src/repository/quota_repository` both call `testredis.Open(t)`, which
  flushes the same test Redis. Run in parallel (the default) they fail (`TestRedis_TripsOpenAfterThreshold…`,
  `TestRateLimiter_BoundsTheBurst`); alone with `-p 1` they pass. Check `go list -deps` before blaming a change.
- Offline: `GOPROXY=off GOFLAGS=-mod=readonly` with a private `GOCACHE`. `-mod=mod` makes Go try the network.
- A hook rewrites `go test` / `go vet` to `rtk`, also inside a subshell of a background command: the log is a
  summary and the exit code is not the test's. Use `rtk proxy go test …` and read `--- FAIL:` / `ok` lines.
- The repo has only `main` (no `develop`): branch from `main`, MR into `main`.

Related: [[feedback_compare_command_outputs_with_rtk_proxy]], [[reference_chat_core_local_suite_under_load_and_testdb_leftover]].
