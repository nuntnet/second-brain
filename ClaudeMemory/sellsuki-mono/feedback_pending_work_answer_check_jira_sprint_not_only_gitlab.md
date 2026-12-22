---
name: pending-work-answer-check-jira-sprint-not-only-gitlab
description: "งานค้างอะไรบ้าง" must be answered from the Jira sprint AND code on main; GitLab + ledgers alone made planned later-sprint work look overdue (nunt corrected 2026-12-22)
metadata:
  type: feedback
---

When nunt asks what is pending, read the active and next OC sprints in Jira before calling anything outstanding, then compare the Done cards with `origin/main`.

**Why:** On 2026-12-22 I answered from GitLab MRs, ledgers and the inbox only, and called the OC wave 2026-12-11 the biggest overdue item. nunt replied "เห็นว่า sprint135 ทีมทำไว้ done หมดแล้ว" and was right: the team had closed the sprint and moved the rest to later sprints. The other direction also failed: two cards marked Done still had code that was on develop but not on main.

**How to apply:**
- Query `sprint in openSprints()` plus the sprint field of each card in the wave; say "planned for sprint N", not "ค้าง", when it sits in a future sprint.
- For Done cards, check main by commit ancestry AND by content (a cherry-pick changes the sha).
- A gap on a Done card: report it and ask before commenting on the card; do not change its status. nunt approved exactly that ("คอมเมนต์เลย").
- The team (not only nunt's sessions) moves cards and merges to main, so a ledger a week old is stale.

Related: [[jira-done-is-merged-plus-verified-not-released-to-prod]], [[sprint-sweep-board-column-means-deploy-not-ac-proof]], [[report-wrong-cards-dont-edit]]
