---
name: staging-workspaces-temperature-null-provider-default
description: "chat_core.workspaces.temperature is NULL on all 50 staging workspaces (read 2026-12-21) — every reply uses the LLM provider's default temperature; a low platform default was proposed, not yet decided"
metadata:
  node_type: memory
  type: project
  originSessionId: 5ebae901-3567-403c-bbb8-f38c9ed6592a
  modified: 2026-12-21T12:02:14.817Z
---

Read 2026-12-21 on staging `chat_core.workspaces`: `temperature` is NULL on all 50 workspaces, AI Chat Pilot (`5266e73a-…`, deepseek-v4.1-flash) included. NULL means ai-agent sends no temperature and the provider's default applies (believed to be 1.0, not confirmed for the provider Pilot uses). Only `signal_repair` calls use an explicit 0. Production was not checked.

**Why:** nunt asked whether to lower temperature to stop off-track answers. The proposal (2026-12-21) was a platform default of 0.2 in ai-agent when the workspace has none, proven first by an A/B measure on Pilot. The decision was still pending at the time this was written.

**How to apply:** before attributing reply variance to the model, check this column and what ai-agent sends. Any default goes in as platform behaviour, not a per-workspace hidden flag ([[feedback_quality_behaviour_is_default_not_a_flag]]). Related: [[ai-reply-quality-target-is-100-percent]].
