---
name: feedback_never_chain_mr_merges_through_a_pipe
description: "`mr-merge.sh A | tail && mr-merge.sh B` merges B even when A was refused (&& tests tail's exit); one merge per command, read the MR state via API before the next"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-12T14:36:32.681Z
---

2026-12-04: `scripts/mr-merge.sh CCS 509 … | tail -3 && scripts/mr-merge.sh CCS2 49 …` — !509 was REFUSED
("merge status is unchecked") but `tail` exited 0, so the frontend !49 merged ~1 min before its backend. Dev had a
Cancel-link button calling a route not deployed yet.

**Why:** merge order (producer before consumer, shipping.md §14) is only real if each merge is confirmed.
**How to apply:** run one `mr-merge.sh` per command, capture its own `$?` (redirect output to a file, don't pipe),
then GET the MR and check `state == merged` before merging the next. After a sibling MR merges, GitLab shows
`unchecked` for a minute — poll that one MR, don't move on. Related: [[reference_mr_merge_sh_misreads_bot_ready_lines]].
