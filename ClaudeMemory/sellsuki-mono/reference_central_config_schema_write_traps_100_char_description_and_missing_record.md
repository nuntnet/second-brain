---
name: reference_central_config_schema_write_traps_100_char_description_and_missing_record
description: "central-config UpdateSchema answers a bare \"schema is invalid\" for a description over 100 chars (metaSchema); GetConfig for a location with no record returns schema defaults (version 0) so UpdateConfig then fails NotFound — detect '\"version\"' and CreateConfig"
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-08T13:59:56.102Z
---

Two traps hit on AI-544 (2026-12-08) while adding `ff.chat-core.no-evidence-handoff` to staging `ai-chat-flags`:

1. **Schema write.** `UpdateSchema`/`CreateSchema` validate `schema_config` against `metaSchema` in
   `backend/central-configuration-system/src/entity/schema/schema.go`. Every entry: `type` + `default` required,
   `additionalProperties: false` (boolean: only type/default/description), and **`description` maxLength 100**.
   A violation comes back over gRPC only as `InvalidArgument: schema is invalid` — no field, no reason.
   A 114-char description did it. Cheap check before writing: extract the `metaSchema` const and run python
   `jsonschema.Draft7Validator` on the payload's `schema_config` (`docs/release/scripts/ai544-flag-schema-staging.sh`
   mirrors the two rules inline).

2. **Per-workspace record.** `ConfigService/GetConfig` for a location with no stored record still succeeds and
   returns the schema defaults (version 0, which grpcurl omits). So "GetConfig succeeded" ≠ "record exists";
   `UpdateConfig` on it fails `NotFound: configuration not found`. Detect a record by `"version"` in the grpcurl
   output (as `ai313-staging-flag-source.sh` does), else `CreateConfig`. Same root as
   [[reference_ccs_config_userid_silently_returns_schema_defaults]].

Also: auto mode re-reviews when the rtk hook rewrites `git`/`grep`/`curl` — and `rtk curl` prints a JSON body's
field TYPES, not values; use `rtk proxy curl` to read flag values.
