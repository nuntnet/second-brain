---
name: ai-reply-quality-target-is-100-percent
description: "nunt 2026-12-21 on the AI-582/583 staging measure: the goal is 100% of measured turns passing, not \"better than before\""
metadata:
  node_type: memory
  type: feedback
  originSessionId: 5ebae901-3567-403c-bbb8-f38c9ed6592a
  modified: 2026-12-21T12:02:14.725Z
---

When AI chat reply-quality ACs are measured on staging (AI-582 AC-7/8/9, AI-583 try-vs-live pairs), nunt's target is **100%** of the measured turns passing ("เป้าหมายคือ 100%", 2026-12-21, after a 2/22, 2/10, 0/10 round).

**Why:** a reply path that fails even a few of 22 identical sends is not shippable to real customers; partial improvement is not the bar.

**How to apply:** report each measure as N/M against 100%, name every failing turn and its cause, and treat sources of run-to-run variance (e.g. sampling temperature, see [[staging-workspaces-temperature-null-provider-default]]) as defects to remove, not noise to accept. Do not call a round "good" below 100% without saying what is still failing.
