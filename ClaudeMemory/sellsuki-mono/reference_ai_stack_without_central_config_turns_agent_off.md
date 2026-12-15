---
name: reference_ai_stack_without_central_config_turns_agent_off
description: "Local AI stack started without central-config (:8085) → chat-core's flag source is unhealthy, ff.chat-core.agent reads off, and EVERY live turn becomes an agent_disabled handoff; check /system/flags source_healthy:true before any verifier run"
metadata:
  type: reference
---

2026-12-11 (AI-558): I started `Procfile.ai-mvp` with `-l` but left `central-config` out. chat-core came up, its port
answered, and every live customer turn was handed to a person with `agent_disabled`. A verifier lost 4 ACs to it
before the cause was found.

**How to apply:**
- The `-l` list that works: `ai-agent,chat-core,role-perm,central-config,web-ai-chat-admin,kratos-ui,rag-core`.
- Before any live turn or verifier: `curl -s http://127.0.0.1:8099/system/flags` must show `"source_healthy":true`.
- `agent_disabled` on every turn = environment, not the code under test.

Related: [[reference-local-duplicate-overmind-chat-core-and-procfile-reload]], [[reference_procfile_messaging_disables_chat_module]]
