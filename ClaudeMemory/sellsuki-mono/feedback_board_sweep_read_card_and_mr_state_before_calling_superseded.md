---
name: feedback_board_sweep_read_card_and_mr_state_before_calling_superseded
description: "A To Do sweep judged from titles + ledgers mislabelled 3 of 9 cards (2026-12-11); read the card body, the MRs it names and its inbox decision before saying \"close / superseded\""
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9cb19269-41f5-4776-b0bc-bce8abadf0ff
  modified: 2026-12-25T17:40:48.805Z
---

On the 2026-12-11 AI board To Do sweep, the first pass was built from titles, ledgers and git log, and 3 of the 9 "group A" cards were judged wrong:
- AI-263 looked like a tidy-up to close. Its AC said "close rps !138 / CCS !351", but both MRs had been **merged**, so the work had actually grown.
- AI-541 looked like a duplicate of AI-554. Decision D-660 says it stays open if the AI-554 canary is not adopted.
- AI-121 looked like a stale status. The suite exists, but main is red and AC2/AC4 are not met.

**Why:** a title or ledger tells you what was planned, not what happened. The MR state and the inbox answer are what decide it. nunt approved the Jira writes only after the corrected second pass.

**How to apply:** before proposing that a card should close, be merged or is superseded, check three things:
1. Read the full card body and its AC.
2. Check the state of every MR the card names (`glab mr view`; in the sandbox glab fails on TLS, see [[reference_sandbox_glab_uv_oasdiff_recipes]]).
3. Grep `docs/decisions/INBOX.md` for the card.

Second data point, 2026-12-26 (AI board, reply path v2): a title pass named 12 cards as superseded by epic AI-573; the deep check (card body + comments, origin/main, inbox) confirmed only 2 (AI-446, AI-507). Most were "partly covered" or untouched, and two suspected successors were the wrong card. A new epic rarely retires old cards whole; expect a re-scope, not a close.

Present first-pass findings as candidates, not verdicts. Related: [[feedback_verify_absence_claims]], [[feedback_handoff_claims_check_ledger_and_mr]].
