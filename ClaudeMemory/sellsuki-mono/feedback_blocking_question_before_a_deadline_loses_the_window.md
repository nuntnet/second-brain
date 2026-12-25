---
name: blocking-question-before-a-deadline-loses-the-window
description: AskUserQuestion blocks the whole turn until nunt answers; asked at 18:30 with staging closing 21:00, the answer came 22:45 and the deploy missed the day
metadata:
  type: feedback
---

On 2026-12-25 the goal was "on staging today". OC-5035 MR !79 was green and bot-approved at 18:30, blocked only by the inbox gate on D-1019 (a default I had already built). I asked with AskUserQuestion; the call waited until 22:45, after CI and staging shut at 21:00, and the answer reversed the default, so nothing reached staging.

**Why:** a blocking question stops every other step of the turn, and nunt is not watching the chat continuously. My reading, not nunt's words.

**How to apply:** when a main-merge gate (`inbox.py check <CARD>`) depends on an open decision and there is a time window, raise the decision as soon as it is added, hours before the gate, in the closing message / wrap_up question (non-blocking) and keep working on other cards. Use AskUserQuestion only when nothing else can proceed. Related: [[standing-approval-merge-deploy-staging-after-gates]], [[ask-decisions-with-full-context-not-bare-lists]].
