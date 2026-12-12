---
name: console-vitest-maxworkers-and-eslint-in-tests
description: AI chat console (ai-chat-admin-frontend) vitest traps — --maxWorkers alone crashes; eslint config cannot load inside vitest; guard ratchets count matches not lines
metadata:
  type: reference
---

Found 2026-12-12 while clearing AI-535 !200/!201.

- `npx vitest run --maxWorkers=4` in `apps/admin` dies in 3 s with
  `RangeError: options.minThreads and options.maxThreads must not conflict`
  ("no tests" reported). Always pass `--minWorkers=1 --maxWorkers=4`. A ladder
  script that only checks the exit code shows this as a unit failure.
- A vitest test cannot `import { ESLint } from "eslint"` and load the repo's
  `eslint.config.js`: vitest's `browser` resolve condition pulls the DS web
  components in through `@sellsuki-org/preset-sellsuki` → `HTMLElement is not
  defined`. Spawn `node_modules/.bin/eslint --stdin --stdin-filename <path>
  --format json` in a child process instead (`src/test/dsSpacingLint.test.ts`).
- `consoleReset.guard.test.ts` ceilings count regex MATCHES; the review bot
  checks them with `grep | wc -l` (lines) and calls an exact ceiling loose.
  Read the real number with `RATCHET_PRINT=1`.

Related: [[feedback_compare_command_outputs_with_rtk_proxy]] (rtk also hid the log here).
