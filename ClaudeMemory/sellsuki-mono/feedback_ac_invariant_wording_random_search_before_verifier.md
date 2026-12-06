---
name: feedback-ac-invariant-wording-random-search-before-verifier
description: "An AC row that says 'exactly', 'every' or 'never' about a budget/limit rule needs its scope stated and a seeded random search run by the author before a verifier sees it; verifier briefs must forbid reading process env"
metadata:
  node_type: memory
  type: feedback
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-06T00:42:13.172Z
---

Own mistake, 2026-12-06, AI-537 (ai-agent floor of the AI-469 room rule, MR !137). The code was right after the second commit, but I wrote the AC rows as universal claims ("a spent room gets exactly the unasked set", "with the ask a turn never carries fewer snippets than without") from one fixture shape (ten equal Thai chunks). Two independent verifiers each broke the wording with an input where `main` behaves the same: short chunks around a long one (skip-and-fill under the old floor), and 100 one-line snippets (per-snippet framing makes the cost exceed the 4,096 ask, which is a hard ceiling). Cost: two FAIL rounds, three verifier runs, two extra Decision Inbox entries (D-599, D-600), for zero behaviour change.

**Why:** an invariant about a rule that composes several limits (ceiling, turn cap, room, floor) is only true inside the limit it belongs to. One hand-made fixture confirms the author's belief; it does not search the input space.

**How to apply:** before sending such a row to a verifier, (1) name which limit the claim is about and what it is not about (here: "the room's budget never removes what both the unasked turn and the ask alone carry"), (2) state the input scope the caller can actually produce (chat-core: at most 10 snippets, 8,000 bytes), and (3) run a seeded random property test over sizes, counts, scripts and tiers myself, and keep it in the suite. If the random search breaks the wording, fix the wording before anyone else spends a run on it.

Second lesson from the same run: verifier run 1 read the service's process environment and a local LLM key landed in its transcript. Every verifier brief now says: do not read process environments or `.env*` files; get tokens only from the path the brief names.

Related: [[feedback_tests_derive_from_the_card_not_the_code]], [[feedback_reproduce_the_number_before_asking]].
