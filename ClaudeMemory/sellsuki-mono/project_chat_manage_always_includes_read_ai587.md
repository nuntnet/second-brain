---
name: chat-manage-always-includes-read-ai587
description: nunt decided 2026-12-15 (AI-587) that sellsuki.chat.workspace.manage always includes workspace.read; "can configure but not read chats" is not a supported role
metadata:
  type: project
---

On 2026-12-15 nunt chose to fix AI-587 in both the kit and CCS ("ทำทั้ง kit และ CCS"; relayed by the session that briefed the work): `sellsuki.chat.workspace.manage` always carries `workspace.read`, and a migration adds `read` to the stored roles that lack it.

**Why:** CCS 0031 gave custom manage roles the seven newer chat codes without `read`, which closed the old manage → read rule and locked them out of every page.

**How to apply:** do not design or test a role that manages a workspace but cannot read its chats; take `manage` away as well. Nothing else is implied by `manage` once the G1 window closes. State, order per environment and open steps: `docs/cards/AI-587.md`. Related: [[rps-listroles-order-has-no-tiebreaker]]
