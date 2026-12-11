---
name: reference_backoffice_vue_tsc_has_290_preexisting_errors
description: "OC2Plus backoffice FE — `vue-tsc --noEmit -p tsconfig.app.json` exits 2 with ~290 pre-existing errors and takes >8 min under load; filter to touched files"
metadata:
  node_type: memory
  type: reference
  originSessionId: ae5a4d6a-0639-455d-a2fd-6d21141e4468
  modified: 2026-12-11T08:47:32.454Z
---

`frontend/oc2plus-linecrm-frontend-backoffice` is not type-clean (measured 2026-12-11 on the OC-4851 branch, main-based): 292 `error TS` lines, e.g. `RedeemShipmentList.vue`, `RewardMain.vue`, `router/index.ts:378` (from 2025). So "tsc exit 2" says nothing about your change.

How to apply: run it in the background with a long timeout (it hit a 500 s timeout once while vitest ran beside it), then grep the log for the files you touched and fix only those. Full `vitest run` locally also shows 13 files red from Node 26 + jsdom localStorage ([[reference_node25_localstorage_jsdom_conflict]]) — compare against the main checkout before calling them yours.
