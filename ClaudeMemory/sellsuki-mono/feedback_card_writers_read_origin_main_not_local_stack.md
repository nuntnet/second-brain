---
name: feedback_card_writers_read_origin_main_not_local_stack
description: "Card/research agents read the checked-out branch (local/stack), so their file:line and 'what exists' claims differ from origin/main; briefs must say read origin/main via git show/grep"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 5ebae901-3567-403c-bbb8-f38c9ed6592a
  modified: 2026-12-14T16:37:41.007Z
---

Every submodule's main checkout usually sits on `local/stack` (feature branches merged for the local stack). An agent that
writes or researches cards by opening files reads that branch, not `origin/main`.

On 2026-12-14 (reply path v2 drafts, `docs/cards/drafts/reply-path-2026-12-14/`) an independent reviewer checked 42 code
claims against `origin/main`: 10 were true only on `local/stack` (moved line numbers, AI-558 symbols not yet on main), and
one cause that main already sends (`unanswered_question`, AI-312, merged 12-13/12-14) was missing from a "closed list"
because `local/stack` was behind main there. This is my own finding, not a correction from nunt.

**Why:** a card's AC built on a symbol that is not on main cannot be implemented from a branch cut from main, and a
closed list missing a value main already emits fails its own "unmapped = 0" AC.

**How to apply:** in any brief for a card writer, researcher or reviewer, say: read code with
`git -C <submodule> show origin/main:<path>` / `git -C <submodule> grep -n <sym> origin/main`, state the commit read, and
treat the working tree as possibly ahead of AND behind main. Related: [[feedback_sharpen_before_implementing_sprint_cards]],
[[feedback_handoff_claims_check_ledger_and_mr]].
