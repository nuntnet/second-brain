---
name: oc2plus-local-invite-needs-fixture-oa-no-real-sms
description: Driving OC2Plus member invitations on local — localtest has no LINE OA, seed role lacked the permission, local SMS may be real; how OC-4583 got around it
metadata:
  type: reference
---
Local OC2Plus company `localtest` (11111111-…) has **no LINE OA**: `oc2plus_bola_bindings.line_oa_snapshot = {}`, so `LineOAList` is `[]` and no invitation can be started from the backoffice UI.

Recipe used on OC-4583 (2026-12-11), all local, all removed afterwards:
- one fake OA: `jsonb_set(line_oa_snapshot, '{<key>}', {oa_id,name,status:"active",liff_id:"…",register_ready:true,deleted:false,version:1})`; remove with `line_oa_snapshot - '<key>'`.
- revoke path: insert one `member_invitations` row (status sent, expires +7d, actor_id labelled as fixture) on a member that is on the member tab.
- Permission key is `oc2plus.member.invitation.manage` (dots). The local seed role (rps role 65) lacked it until seed-dev.sh was fixed 12-11.
- Local messaging (:8100) is up and its SMS provider config lives in `.env` (unreadable) → never press a send that reaches the provider; drive only refusal paths (`recipient_exists`, validation) from the UI.

Related: [[oc2plus-local-stack-start-dev-ensure-stale-sockets]] (CCS :8092 down ⇒ `/user/company` 500 ⇒ "คุณยังไม่มีกิจการ"; `dev-ensure.sh ensure` fixes it).
