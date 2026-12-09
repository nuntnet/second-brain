---
name: verdict-headline-is-not-the-proposed-move
description: "Verifier \"Card verdict: HAS-FAIL (release record)\" does not mean the card closes once the record is filled — the section's \"Proposed move\" line can say stays In Review for a NOT-RUN row (AI-365 AC10, 12-09)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0c8374ae-1d21-4979-a23d-54475cb23f8e
  modified: 2026-12-09T08:48:17.413Z
---

On 2026-12-09 I told nunt AI-365 was "probably closable" once its `0128` migration was recorded in `docs/release/environments.yaml`, going only on the one-line `Card verdict: HAS-FAIL (release record)`. Reading the section afterwards, its `Proposed move` line said "stays In Review for AC10" (a real customer + scheduled sweep) and a CronJob record was also missing. I caught it before the Jira transition, but the claim had already reached nunt.

**Why:** the headline names only the FAIL rows; NOT-RUN and human rows sit in the table and the Proposed move line, and they hold the card open.
**How to apply:** before saying a card closes, read its whole verdict section (table + Proposed move + Open rows), not the Card verdict line. Related: [[feedback-before-closing-card-count-jira-acs-against-verified-rows]], [[reference-review-pack-buckets-and-card-verdict-lines]].
Also: `scripts/release-plan.py` matches manifest items to `environments.yaml` by exact string, so a summary line like "chat-core: applied through 0150" satisfies nothing; per-card mapping lines (exact migration names) are needed. Prod env vars/flags/CronJobs have no repo source — nunt must read them (tsh/Vault).
