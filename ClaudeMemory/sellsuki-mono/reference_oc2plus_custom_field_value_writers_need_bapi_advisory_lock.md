---
name: oc2plus-custom-field-value-writers-need-bapi-advisory-lock
description: "Any service writing OC2Plus member_custom_field_value must take BAPI's pg_advisory_xact_lock(hashtext('custom_field:'||company_id)) and re-read definitions in that tx, or the sensitive backfill leaves plaintext"
metadata:
  node_type: memory
  type: reference
  originSessionId: 5612515a-7f10-4a6e-919e-e9802d589630
  modified: 2026-12-11T08:45:26.161Z
---

OC2Plus custom fields (OC-4342 tables in migration repo 530) are written by more than one service: backoffice-api
(definitions + sensitive backfill), 3rdparty-api (OC-4875), member-api (OC-4790). BAPI's `encryptFieldValues`
(`custom_field_repository/postgresql.go`, sealing into `value_sealed` with AAD field `"custom_field:"+fieldID`) is
safe only because every writer holds `pg_advisory_xact_lock(hashtext('custom_field:'||company_id))`. A writer that
skips it can land plaintext after an admin marks the field sensitive.

Found 2026-12-11: 3P's OC-4875 branch does NOT take it (recorded in docs/cards/OC-4875.md); OC-4790 member-api
was briefed to. When reviewing any new writer of that table, check for the lock + definition re-read under it.
Canonical sealed forms: number `::text`, date `YYYY-MM-DD`, dropdown option uuid, checkbox JSON array of uuids.

Related: [[index_oc2plus]]
