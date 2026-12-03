---
name: reference_console_screenshots_via_e2e_mock_harness
description: "AI chat console before/after screenshots without a login — throwaway Playwright spec on the e2e mock harness (own E2E_PORT, sandbox off), before = git checkout --detach origin/main in the same worktree"
metadata:
  node_type: memory
  type: reference
  originSessionId: c5b7b077-a6e4-4124-9848-0115e2bf620e
  modified: 2026-12-03T17:51:44.879Z
---

The one stack's console (`chat.sellsuki.local`, vite 5191) needs a Kratos password login, which an agent may not type,
and the built-in browser pane rejected its TLS cert (2026-12-04). What works: a throwaway spec in `apps/admin/e2e/`
(not committed) that visits `/w/ws_demo_default/...` routes at 1280×800 and 390×844, run with
`E2E_PORT=<free port, e.g. 5297> SHOTS_DIR=... npx playwright test <spec> --workers=2` **unsandboxed** (port bind),
then `git checkout --detach origin/main` in the same worktree for the "before" set and back. Pixel-diff the PNGs
with PIL. Use `waitForLoadState("load")` + a fixed wait, not `networkidle` (realtime polling never idles); some
pages (KB hub, persona) may still be skeletons at 2.5 s. Customers board is `customers?view=board`.
Playwright 1.62.1 there wants `chromium_headless_shell-1234` (`npx playwright install chromium-headless-shell`).
