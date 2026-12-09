---
name: hot-lead-sender-ai399-flag-off
description: D-298 is answered by AI-399 — chat-core already has the BOLA hot-lead sender + backlog guard; HOT_LEAD_DELIVERY_ENABLED is false in dev/staging/prod; console UI is Settings > Team and channels > Notifications
metadata:
  node_type: memory
  type: reference
  originSessionId: 0c8374ae-1d21-4979-a23d-54475cb23f8e
  modified: 2026-12-09T13:52:04.653Z
---

As of chat-core main e68e7a61 (2026-12-09): `cmd/chat_core_server/hot_lead_sender.go` builds the real sender only when `HOT_LEAD_DELIVERY_ENABLED=true`, `BOLA_BASE_URL` set and `ADMIN_PANEL_BASE_URL` absolute; `backlogGuard` (`src/use_case/hot_lead_notify/delivery.go`) closes intents older than `HOT_LEAD_MAX_AGE` (30m) or before `HOT_LEAD_DELIVERY_SINCE` as `skipped_stale`. Flag is false and SINCE is commented out in all three `deployment/values-*.yml`. So no new sender card is needed; what remains is a staging enable (set SINCE, URLs, flip flag, expect 1 LINE message).

LINE group choice is per company, made in the console (route `/w/<ws>/settings/notifications`, `LineNotifyPanel.tsx` / `StageAlertsPanel.tsx`, in v1.2.10); chat-core calls BOLA with the CCS company id, no workspace map. Open question raised by nunt: a company can have several workspaces, and BOLA merges groups of all its workspaces, so every chat workspace sees the same group list — whether to filter per workspace is undecided (not yet in the inbox).
