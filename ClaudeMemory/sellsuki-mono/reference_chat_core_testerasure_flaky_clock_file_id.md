---
name: chat-core-testerasure-flaky-clock-file-id
description: chat-core TestErasure fails about 1 run in 100 per seeded pair (expected ["NN000"], actual nil) because the fixture takes the file id from the clock; not your change
metadata:
  type: reference
---

`sellsuki-chat-core` `src/repository/erasure_repository/fixture_test.go:109` sets `FileRecordID` to `1000 + UnixNano() % 100000`. macOS ticks in microseconds, so only 100 ids exist; two people seeded in one test can share an id, then "one file fails" makes both fail. Seen 2026-12-15 in the AI-562 ladder; reproduced every time by forcing both ids equal with `go test -overlay`. Fixed with a counter on branch `refactor/AI-562-coverage-counting` (`1974897e`, 2026-12-15); a branch cut from `main` before that merges still has it.

**How to apply:** if only a `TestErasure/AC2_D2…` or other two-file subtest is red, rerun that package alone and check whether the fixture still uses the clock before blaming the branch. Fix = a counter.
