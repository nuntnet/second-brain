---
name: reference-ai-chat-roadmap-artifact
description: "AI Chat roadmap overview page = artifact b203dc8a… (https://claude.ai/artifact/Nyxeyqu13EwEYJikaD9YMC), source docs/ai-chat-roadmap/index.html; static Jira snapshot, refresh via signed-in Jira tab"
metadata:
  type: reference
---

The page nunt uses to see the whole AI chat roadmap (made 2026-12-09, replaces the stale Oct docs VRvko7… and H4b7P2…, which this account cannot read).

- Artifact slug `b203dc8a-6094-4089-871b-a4d34a8179cf`, URL https://claude.ai/artifact/Nyxeyqu13EwEYJikaD9YMC, private to nunt. Republish to the SAME slug (`publish_files` with slug + base_version from `get_artifact`), never a new one.
- Source: `docs/ai-chat-roadmap/index.html` (root branch `fix/AI-49-safe-worker-activation`). Data is baked in: lanes `L` (card number + status code d/r/p/t per epic), `WK` weekly created/resolved, `P` now/next/later, the production table and the "สิ่งที่ต้องคุม" figures.
- Refresh recipe: the built-in browser is signed in to Jira. On any sellsuki.atlassian.net page run `POST /rest/api/3/search/jql` (jql `project = AI`, fields summary/status/parent/issuetype/customfield_10020/labels/resolutiondate/created, page with nextPageToken) and aggregate in the page; return only compact strings. Lane = parent epic's [E…] tag, else the card's own tag, else "ไม่ได้ผูก epic". The Jira MCP is too verbose for all ~550 cards.

Related: [[reference_ai_chat_dev_order_reconcile_2026_10_27]] · [[reference_ai_platform_architecture_artifact]]
