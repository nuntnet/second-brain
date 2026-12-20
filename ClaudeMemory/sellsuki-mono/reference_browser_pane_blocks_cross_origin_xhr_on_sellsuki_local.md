---
name: reference_browser_pane_blocks_cross_origin_xhr_on_sellsuki_local
description: The built-in browser pane loads each *.sellsuki.local host on its own but blocks the page's XHR to OTHER hosts (ERR_BLOCKED_BY_CLIENT), so multi-host SPAs (CCS3 → ccs/bola-api) render empty; use headless Playwright from frontend/bola-frontend/node_modules
metadata:
  type: reference
---

Seen 2026-12-20 (BOLA-440 verifier): company.sellsuki.local loaded, but every call to ccs.sellsuki.local / bola-api.sellsuki.local failed `net::ERR_BLOCKED_BY_CLIENT`; `fetch()` from the page console said "Failed to fetch". Navigating the pane straight to the same API URL worked (200, session cookie present). So it is the pane blocking cross-origin subrequests, not the stack, Caddy or CORS. request_access is not offered for it.

**How to apply:** do not report screen ACs on CCS3 / bola-frontend as blocked by the stack. Drive them headless: a script in a scratch dir, `NODE_PATH=/Users/nunt/sellsuki_mono/frontend/bola-frontend/node_modules node s.js`, `chromium.launch()` + `newContext({ignoreHTTPSErrors:true})` (Chromium is in ~/Library/Caches/ms-playwright). chrome-devtools MCP is a single shared profile; another session often holds it ("browser is already running"). Related: [[reference_staging_verifier_preflight_tsh_and_pane_login]].
