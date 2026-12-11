---
name: reference_backoffice_ssk_white_token_codeblock_pagination_traps
description: "OC2Plus backoffice FE (sellsuki-components 0.26) — --ssk-colors-white does not exist (use white-500), ssk-code-block copyButton is inverted, ssk-pagination prints hard-coded English"
metadata:
  node_type: memory
  type: reference
  originSessionId: ae5a4d6a-0639-455d-a2fd-6d21141e4468
  modified: 2026-12-11T08:47:31.919Z
---

Found on OC-4851 (2026-12-11) in `frontend/oc2plus-linecrm-frontend-backoffice`, checked with getComputedStyle in the browser:

- `var(--ssk-colors-white)` resolves to nothing → every "white" card is transparent (the old webhook page had it too). Use `--ssk-colors-white-500` (#ffffff). Shade tokens exist (`gray-50…900`, `red-50/100/500/600`, `yellow-50/100/600`, `primary-50/500/700`, `background-50/100`). Tests (jsdom) cannot see a dropped declaration — only the browser shows it. Related: [[reference_ds_tokens_built_at_runtime_probe_provider_not_dist]].
- `ssk-code-block` draws its copy button only while `copyButton` is FALSE (`.hidden=${this.copyButton}`). Leave the flag off to get a button.
- `ssk-pagination` prints "Showing x to y of z Items" / "Row Per Page :" in English. For a Thai page use it for buttons only (`showBtnPage`, `:showRowsPage=false`, `:showRowsPerPage=false`) and render the words + an `ssk-dropdown` yourself. Event: `page-changed` with `detail.page`.
- `ssk-tooltip` hidden body still takes layout width: inside a narrow header it pushed a whole page sideways at 375px. `overflow-x: clip` on the header + `placement="right"`.
- Font: body is 20px Thai face (`--ssk-font-size-sm` = 20px, `xs` = 18px); monospace at those sizes reads huge — mono at 0.875rem.
