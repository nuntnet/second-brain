---
name: text-grader-needs-unseen-opposite-replies
description: A keyword/rule grader for Thai chat replies passed its author's 39 tests and mutation checks, then failed an independent verifier on ordinary wording (AI-576, 2026-12-15)
metadata:
  type: feedback
---
When building a rule grader for chat replies, "every gold answer passes its own rule" proves nothing about real wording: gold and terms share one author.

**Why:** on AI-576 the first version had 39 green tests and 21/21 mutations red, yet "ปิด 22.00 น." was graded wrong, "ไม่สามารถใส่ได้ค่ะ" and "ร้านออกค่าส่งให้ค่ะ ขอบคุณค่ะ" (term "คุณ" inside "ขอบคุณ") were graded correct.

**How to apply:** before calling a grader ready, write for each sampled turn one natural correct and one natural OPPOSITE reply before looking at the terms, or have the verifier do it. Check dotted Thai times, prices with .00, negation split from the verb (ไม่สามารถ…ได้), and short terms inside longer words. Never report a rule-only score as AI quality. Related: [[tests-derive-from-the-card-not-the-code]].
