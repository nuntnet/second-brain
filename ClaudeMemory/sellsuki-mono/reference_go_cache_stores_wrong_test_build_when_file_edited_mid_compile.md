---
name: reference_go_cache_stores_wrong_test_build_when_file_edited_mid_compile
description: "A Go test fails 10/10 on the default GOCACHE and passes on a fresh one, with no error text about the cache: a file was edited while Go compiled it, so a wrong test build was stored. Compare `go list -test -export` in both caches and delete only the differing file"
metadata:
  type: reference
---

2026-12-11 (AI-558, chat-core `use_case`): one test failed 10 of 10 runs on the default cache and passed with
`GOCACHE=<empty dir>`. Nothing said "corrupt"; it looked like a real red test. An agent had reported "stale cache" and
was right. The non-test archive was identical, so the air-built service was fine.

**How to apply:**
- A deterministic failure that the source cannot explain → run once with a fresh `GOCACHE` before debugging the code.
- `go list -test -export -f '{{.ImportPath}} {{.Export}}' <pkg>` in both caches, compare the files, delete only the
  differing `-d` file. No `go clean -cache` (other sessions are compiling from it).
- Do not edit files in a tree while its tests are compiling.

Different from the caches broken by ENFILE or a full disk, which do print an error:
[[reference_corrupt_go_build_cache_package_not_in_std]]
