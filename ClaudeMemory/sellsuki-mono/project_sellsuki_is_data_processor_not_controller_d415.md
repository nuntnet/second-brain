---
name: project_sellsuki_is_data_processor_not_controller_d415
description: "nunt 2026-12-13 (D-415) — Sellsuki is the data PROCESSOR, the company is the controller; an end-user/Meta deletion request must never delete a company's Page/chat data; notify the company owner (their DPO acts) instead"
metadata:
  node_type: memory
  type: project
  originSessionId: 9cb19269-41f5-4776-b0bc-bce8abadf0ff
  modified: 2026-12-13T06:20:02.095Z
---

nunt, 2026-12-13, answering inbox D-415 on AI-439: we cannot delete data belonging to a company's Page ourselves. We have to tell the company owner, and the DPO the owner appoints does the deleting. Sellsuki is only the data processor, not the data controller. Notifying the owner is a separate feature (its own card).

**Why:** The AI-439 Meta callbacks used to unbind the company's Pages and schedule chat-core erasure (14 d / 28 d) when an end user deauthorized the app or asked for deletion. That code reached prod as messaging v1.4.1..v1.4.5. The hotfix v1.4.6 makes both callbacks verify and audit only.

**How to apply:** any card where an end user, Meta or another outside party triggers deletion of tenant data → the default is to record it, audit it and notify the owner, never to delete. A deletion the company itself starts (a console erase screen, D-413 with `chat.privacy.erase`) is a different case. Related: [[feedback_no_vertical_business_logic_in_code]] style rule, applied to compliance.
