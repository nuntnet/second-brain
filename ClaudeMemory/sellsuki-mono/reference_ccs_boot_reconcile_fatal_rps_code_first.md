---
name: reference_ccs_boot_reconcile_fatal_rps_code_first
description: "CCS on dev/staging reconciles role presets at boot and slog.Fatal's on failure — a new preset permission code must be in the rps catalog (migration applied) BEFORE the CCS MR merges"
metadata:
  node_type: memory
  type: reference
  originSessionId: 3bcfa181-c6f6-43b8-b92f-b7cbc73d590a
  modified: 2026-12-10T03:20:29.820Z
---

sellsuki-central-control-backend (develop line, AI-252) runs `reconcileRolePresetsAtStartup` when
`PRESET_ROLE_RECONCILE_ENABLED=true` (set in `deployment/values-development.yml` and `-staging.yml`), and exits
with `slog.Fatal` if it fails (`cmd/generics_server/main.go` ~L153-159). So a CCS MR that adds a code to a preset
(`CompanyOwnerPermissions` etc.) can crash-loop CCS on that environment if rps has not got the code yet.

Order is hard: merge rps → deploy → apply the rps migration Job on that env → only then merge/deploy CCS → run
the `_00NN` migrate_roles_permissions Job (on dev it may report 0 updates, because the boot reconcile already
granted the preset — run it anyway for the record).

Seen on OC-4977, 2026-12-10. Related: [[project_rbac_preset_backfill_cards_pat2872_2873]].
