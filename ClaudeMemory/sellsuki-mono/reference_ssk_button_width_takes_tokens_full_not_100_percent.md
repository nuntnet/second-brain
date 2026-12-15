---
name: ssk-button-width-takes-tokens-full-not-100-percent
description: "ssk-button `width` takes DS tokens only — `full` works, `100%` is dropped silently; the host looks full width while the inner button (hover, click area) stays short"
metadata:
  node_type: memory
  type: reference
  originSessionId: 6391dff0-53b0-48f2-942a-731e9c020fec
  modified: 2026-12-15T08:55:43.461Z
---

`<ssk-button width="100%">` does nothing: the DS turns the prop into `var(--ssk-width-100)`, which is not defined. `width="full"` gives `--ssk-width-full` = 100%. The skill catalog only says "string, width override". Values tried on 2026-12-15 with DS 0.27.2 in the AI chat console: `full` works; `1`, `calc(100%)`, `stretch` do not.

**Why:** unit tests and a CSS `width:100%` on the host both looked right; only a screenshot showed the highlight covering part of the row (AI-374).

**How to apply:** use `width="full"`, and assert on the inner `shadowRoot` button's width in Playwright, not the host's. Related: [[reference_ds_tokens_built_at_runtime_probe_provider_not_dist]].
