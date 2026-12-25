---
name: design-mock-setup-sh-cannot-fetch-ds-from-public-npm
description: scripts/design-mock/setup.sh fails with npm notarget for the console's pinned DS (0.27.2 is only in the GitLab registry); build _ds by hand from the app's installed package with esbuild
metadata:
  type: reference
---

`scripts/design-mock/setup.sh` runs `npm install @sellsuki-org/sellsuki-components@<pinned>`. For the AI chat console pin (0.27.2, seen 2026-12-26) that fails: `npm error notarget No matching version found`. The version lives in the GitLab registry (project 856), not public npm.

**How to apply:** build the prototype's `_ds/` by hand: copy `style.css` and `docs/` from `frontend/ai-chat-admin-frontend/apps/admin/node_modules/@sellsuki-org/sellsuki-components`, and make `bundle.js` with esbuild (ESM bundle of the package entry). The frontend repo uses bun and has no esbuild binary under `node_modules/.pnpm`; `npm install esbuild` in the session scratchpad works. The script itself is still unfixed.

Also seen in the same prototype: `ux-audit.js` caches `pages.json` in the browser (fetch with `cache: 'no-store'`), and a full audit of about 570 renders takes about 10 minutes split over three pane tabs; `computer wait` caps at 10 s per action. Related: [[ds-tokens-built-at-runtime-probe-provider-not-dist]].
