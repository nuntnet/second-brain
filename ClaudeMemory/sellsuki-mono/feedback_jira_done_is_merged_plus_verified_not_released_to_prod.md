---
name: jira-done-is-merged-plus-verified-not-released
description: "Jira Done = code merged to main + verifier PASS on agent-observable ACs; production release is tracked separately (release-plan), not by card status"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0c8374ae-1d21-4979-a23d-54475cb23f8e
  modified: 2026-12-09T15:22:38.658Z
---

Jira "Done" and "released to production" are two different questions. A card whose
code is merged to `main` and verifier-PASS on every agent-observable AC is Done even
if no tag carrying it has been deployed yet.

**Why:** nunt 2026-12-09. `shipping.md` §1 said "closed = code on production + verifier PASS",
and a verifier sweep applied it literally: it refused to close finished cards because their
commits were not in a production tag (e.g. AI-392 BOLA, AI-396 console, AI-538 rag-core),
leaving ~80 cards In Review. nunt: shipping.md is right about deploying to production, but
the Jira status does not mean "shipped". The workflow wording misled me; I fixed that bullet
(2026-12-09) and it now says merged to main + verifier PASS, release tracked by
`make release-plan` / `docs/release/environments.yaml`, tier-C rows are release items.

**How to apply:** when sweeping In Review cards, check "is it on main", not "is it in a prod
tag". A card whose code is NOT yet on main is still open. In verifier briefs, drop the
"must be inside a production tag" gate. Still true: human-only rows go to the review pack,
never grade your own homework, tier B blocks main not the MR.
See [[feedback_verifier_closes_cards_review_pack_for_humans]].
