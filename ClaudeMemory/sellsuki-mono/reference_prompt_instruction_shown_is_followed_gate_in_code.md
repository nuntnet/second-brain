---
name: reference_prompt_instruction_shown_is_followed_gate_in_code
description: "ai-agent prompt work: a turn-specific instruction is obeyed whenever it is shown, the 'ignore this if it does not apply' clause does not hold (gpt-4o-mini); choose the turn in code and measure the turns it must NOT touch; an English instruction next to a Thai reply leaked Chinese words ~1%"
metadata:
  node_type: memory
  type: reference
  originSessionId: 530dfdbe-a2cf-4379-8237-1f2c563f0a88
  modified: 2026-12-07T11:44:47.385Z
---

Measured on AI-540's fix unit (2026-12-07, ai-agent `contact_first.go`, gpt-4o-mini, local dry runs of the reply route).

- **An instruction that is shown is followed.** The first version was shown on any message holding a go-ahead word (`saysGoAhead`: สมัคร ซื้อ เอา จ่าย โอน …) and said "if the message says nothing of the kind, ignore this paragraph". On "จ่ายเบี้ยยังไงได้บ้างคะ" the reply asked for a phone 8 of 8 and skipped the answer in 2 of 8 (`main`: answered 8 of 8). So the turn has to be chosen in code; the text's own "if" is not a guard.
- **A generous word list is safe only where it turns a true into a false.** `saysGoAhead` was written for that use (the accepted flag). Reused as the trigger of an instruction it also fires on "ไม่เอาแล้ว", "เอาไว้ก่อน", "ซื้อที่อื่นแล้ว". Same for "does the message carry a LINE id": "มีไลน์ไหมคะ" only talks about LINE.
- **Measure the guard cases, not only the target rows.** The target rows (L7, L5b) were 8 of 8 on the first commit; the damage was on a payment question that was not a target. Always run a question, a refusal, a "not now" and a plain-interest line beside the targets, before and after.
- **English platform text can leak into a Thai reply as Chinese.** Under the new instruction 3 of 278 replies carried "需要" / "您" (the instruction's "needs" / "you"); 0 of 120 without it. Nothing in ai-agent checks the reply's language after the model.

**How to apply:** for any new prompt rule in ai-agent, write the gate in code first, list the turns it must not fire on as a test, and run base-then-head on both target and guard lines (script shape: `try_chat: true` POST to `:8101/internal/v1/workspaces/<ws>/reply`). Related: [[feedback_never_cut_ai_reply_gates_observe_only]], [[reference_live_llm_eval_must_gate_on_model_written_reply]].
