---
name: quality-cards-focus-on-answer-quality-not-measurement-method
description: "nunt 2026-12-28 — on AI reply-quality cards, do not ask him about measurement setup details or spend paid turns on side conditions; decide those myself"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 58cbf2ae-c13e-4f06-a92f-37cd3655eb32
  modified: 2026-12-28T05:32:13.894Z
---

On an AI chat card whose point is answer quality (eval sets, baselines, reply-path cards), nunt cares about the quality of the answers only. Do not bring him questions about how the measurement is set up (for example whether the test workspace has an alert recipient, bell vs LINE group vs webhook), and do not spend paid model turns re-measuring because of such a side condition.

**Why:** nunt, 2026-12-28, on D-852 (AI-576 baseline measured with no alert recipient): "ผมไม่สนใจวิธีวัดขนาดนั้น จะเป็นแจ้งในกระดิ่งก็ได้หรือแบบใดก็ได้ หรือแค่ webhook ก็ได้ whatever การ์ดนี้ที่เราสนใจจริงๆคือคุณภาพคำตอบล้วนๆ คุณต้องโฟกัสสิ่งนี้ ไม่ใช่เปลืองเงินเทสว่าพนักงานได้รับแจ้งหรือยัง". The question had sat in the inbox 12 days and took three exchanges to explain.

**How to apply:** Pick the measurement setup myself, record the condition in the result file, and move on. Put a question to him only when the answer changes what the customer receives or a product rule. My reading: this extends to other "method" entries in the inbox (which evidence form counts, where to measure) — take the default and say so in one line rather than asking. Whether staff really get notified belongs to the cards that are about notification (AI-575, AI-577), not to quality cards. Related: [[feedback_ask_decisions_with_full_context_not_bare_lists]], [[feedback_ai_reply_quality_target_is_100_percent]].
