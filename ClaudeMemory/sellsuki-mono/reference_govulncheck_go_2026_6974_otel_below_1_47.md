---
name: reference_govulncheck_go_2026_6974_otel_below_1_47
description: "Since 2026-12-09 govulncheck (dependency_scan job) fails any Go repo on go.opentelemetry.io/otel < v1.47.0 (GO-2026-6974); fix is a 4-module otel bump, not the MR's code"
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-09T14:19:39.837Z
---

On 2026-12-09 kit MR !43 (ai-platform-kit-go) went red on `dependency_scan_govulncheck` only: GO-2026-6974, AttributeValueLengthLimit bypass in `go.opentelemetry.io/otel/sdk`, found in otel/trace v1.44.0, fixed in v1.47.0. The MR's diff did not touch it; main carried the same version, so any pipeline that re-runs govulncheck now fails the same way.

Fix that passed (kit `5b67aed`): `go get go.opentelemetry.io/otel@v1.47.0 go.opentelemetry.io/otel/metric@v1.47.0 go.opentelemetry.io/otel/sdk@v1.47.0 go.opentelemetry.io/otel/trace@v1.47.0 && go mod tidy`. It also drags testify 1.11→1.12, logr, and yaml.v3 → go.yaml.in/yaml/v3 (the review bot asks for that to be mentioned). `go test ./... -race` and govulncheck clean after.

How to apply: a red govulncheck on an AI-chat Go repo (ai-agent, chat-core, QMS, kit consumers) that names GO-2026-6974 is this advisory, not the MR. Classify it as "fails in code the diff never touched" and bump otel in the same branch with its own commit, or in a `refactor/` branch if the repo's rules want CI/deps changes separate. Consumers pick up the kit's minimums through MVS once they bump to a kit tag after v0.10.0. See [[reference_mr_merge_sh_misreads_bot_ready_lines]] for the merge step after.
