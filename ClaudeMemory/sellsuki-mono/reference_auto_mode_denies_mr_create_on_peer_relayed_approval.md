---
name: auto-mode-denies-mr-create-on-peer-relayed-approval
description: "In a side session, `glab mr create` was denied by the auto mode classifier when the go-ahead came only through the parent session; ask nunt directly early, before the evening CI cut-off"
metadata:
  node_type: memory
  type: reference
  originSessionId: fcf75888-a2b3-4fd7-a5cc-958ef25d4533
  modified: 2026-12-15T10:25:00.726Z
---

On 2026-12-15 (AI-574, wave A) a side session ran `glab mr create` because the parent session relayed nunt's "session จบแล้วทำต่อได้เลย". The auto mode classifier denied it ("Destructive or Unwanted Actions"). Pushing the feature branches in the same session was allowed. The cause is my reading: the session's own task had said "no MR", and nunt had typed nothing in that session.

**Why:** a relayed approval is not the user's approval in this session, and the denial arrives late, close to the 21:00 CI shutdown.

**How to apply:** when a side session's next step is opening MRs, ask nunt in that session first, naming each repo and target branch, and prepare the descriptions and test runs meanwhile. Do not work around the denial (API, push options, or asking the parent to do it). Related: [[standing-approval-merge-deploy-staging-after-gates]], [[open-mr-per-wave-or-batch-not-per-card]].
