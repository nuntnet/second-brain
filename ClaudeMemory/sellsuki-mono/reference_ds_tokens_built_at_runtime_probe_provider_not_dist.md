---
name: reference_ds_tokens_built_at_runtime_probe_provider_not_dist
description: DS --ssk-* tokens (e.g. --ssk-spacing-<step>) are built from theme-object keys and written on ssk-theme-provider :host at runtime — a grep of the DS dist finds nothing; prove existence with getComputedStyle on the provider
metadata:
  node_type: memory
  type: reference
  originSessionId: c5b7b077-a6e4-4124-9848-0115e2bf620e
  modified: 2026-12-03T17:51:39.889Z
---

`@sellsuki-org/sellsuki-components` (0.27.2) writes its theme as `<style>:host{--ssk-${key}: value}</style>` in the
`<ssk-theme-provider>` shadow root. Names are built from object keys, so `grep -- --ssk-spacing-` over the dist finds
zero and "the token is undefined" is a false conclusion (AI-402 made it; AI-535 piece S nearly shipped a `:root` copy
on it, caught only because the before/after pixel diff came back 0 — 2026-12-04).

Spacing steps that exist: 0,1,2,3,4,5,6,8,10,12,16,20,24,32,40,48,56,64 (N × 0.25rem) plus named xs…5xl whose values
differ from `--spacing-<name>` (`--ssk-spacing-lg` 1.5rem vs `--spacing-lg` 0.5rem). `--ssk-radius-*` does NOT exist.
Values are provider-scoped (empty on html/body), like `--ssk-font-family-sans`; console portals mount inside the
provider (`shell/themedPortalRoot.ts`).

**How to apply:** before calling any DS token missing, probe the running app:
`getComputedStyle(document.querySelector("ssk-theme-provider")).getPropertyValue(name)`; iterating the computed style
lists every name. The kit lint (preset-sellsuki 0.7.0) shares the blind spot. Related: [[feedback_verify_absence_claims]].
