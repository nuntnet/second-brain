---
name: reference_oc2plus_local_stack_start_dev_ensure_stale_sockets
description: "OC2Plus services down locally (8089/8102/5176 refuse) → `scripts/dev-ensure.sh ensure`; plain `overmind start -s` fails on stale socket files; member web (5183) is not in its registry"
metadata:
  node_type: memory
  type: reference
  originSessionId: 825eb3b2-061e-4708-9245-a0cff4fffff2
  modified: 2026-12-11T08:02:01.924Z
---

Seen 2026-12-11 (OC-4341). The local stack is many overmind instances, one socket each (`.overmind-oc2api.sock`, `.overmind-oc2plus-member.sock`, `.overmind-oc2plus-fe.sock`, …). After a reboot/crash the socket FILES remain, so `overmind start -f Procfile.oc2api -l oc2plus-api -s .overmind-oc2api.sock -N -D` refuses with "it looks like Overmind is already running".

Fix: `scripts/dev-ensure.sh check` (read-only) then `scripts/dev-ensure.sh ensure` — it removes only sockets whose dial says "connection refused", starts only missing procs, never kills, and refuses ports already held (several services run with an unlinked socket and it names their pid instead).

Its registry covers backoffice-api 8089 (Procfile.oc2api), member-api 8102 (Procfile.oc4344 `member-api`), backoffice web 5176 (Procfile.oc2plus-fe), 3rdparty 8103, messaging, kratos-ui, ccs/rps/consent, address, pay, bola. **The member web app (5183, Procfile.oc4344 `web-member`) is NOT in it** — start it on its own socket (`.overmind-oc2plus-member-web.sock` exists for that).

Member login recipe on local: [[reference_oc2plus_member_app_local_qa_session]].
