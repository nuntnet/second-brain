---
name: reference_ux_ui_check_semver_for_in_repo_ds
description: "scripts/ux-ui-check.py: every receipt (references[].receipt, browser_acceptance[].receipt, consumption receipts[].path) must be an existing non-empty FILE path, not prose; and --phase ready rejects a non-semver design_system.version; an app whose DS is in-repo tokens (OC2Plus member FE) uses \"<package version>+<commit>\", e.g. 0.0.0+df08f6b"
metadata:
  node_type: memory
  type: reference
  originSessionId: 825eb3b2-061e-4708-9245-a0cff4fffff2
  modified: 2026-12-11T08:02:04.378Z
---

`design_system.version` must match a semver regex ("use the actual installed exact version, not latest or a range"). The OC2Plus member app (frontend/oc2plus-linecrm-frontend-member) has no external component library — its DS is `src/assets/tokens.css` + `src/theme/designTokens.ts` — and its package.json version is `0.0.0`. Honest value that passes: `0.0.0+<origin/main short sha>`, with `access: source`.

Also: that repo has **no `.claude/` at all** on main or in the checkout, although the root CLAUDE.md table marks it "Done" — read the root rules plus `feature-dod.md` instead. (2026-12-11, OC-4341)

**Receipts are file paths.** Every `references[].receipt`, `browser_acceptance[].receipt` and consumption `receipts[].path` is checked as "evidence file missing or empty" — a prose sentence fails. Write one small markdown per read (what was inspected, source + sha/version, date) under `docs/cards/evidence/<CARD>/receipts/` and point at it. The consumption file needs at least one receipt each of kind `reference`, `component`, `token`, plus `brief_sha256` from the ready output. `--phase verify` fails while any browser_acceptance row is still `planned` — by design, it is the verifier's list. (2026-12-11, OC-4793)

