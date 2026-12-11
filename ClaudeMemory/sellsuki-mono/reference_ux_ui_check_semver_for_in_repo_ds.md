---
name: reference_ux_ui_check_semver_for_in_repo_ds
description: "scripts/ux-ui-check.py --phase ready rejects a non-semver design_system.version; an app whose DS is in-repo tokens (OC2Plus member FE) uses \"<package version>+<commit>\", e.g. 0.0.0+df08f6b"
metadata:
  node_type: memory
  type: reference
  originSessionId: 825eb3b2-061e-4708-9245-a0cff4fffff2
  modified: 2026-12-11T08:02:04.378Z
---

`design_system.version` must match a semver regex ("use the actual installed exact version, not latest or a range"). The OC2Plus member app (frontend/oc2plus-linecrm-frontend-member) has no external component library — its DS is `src/assets/tokens.css` + `src/theme/designTokens.ts` — and its package.json version is `0.0.0`. Honest value that passes: `0.0.0+<origin/main short sha>`, with `access: source`.

Also: that repo has **no `.claude/` at all** on main or in the checkout, although the root CLAUDE.md table marks it "Done" — read the root rules plus `feature-dod.md` instead. (2026-12-11, OC-4341)
