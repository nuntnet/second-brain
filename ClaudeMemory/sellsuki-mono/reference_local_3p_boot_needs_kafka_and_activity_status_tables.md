---
name: reference-local-3p-boot-needs-kafka-and-activity-status-tables
description: "Local OC2Plus 3P (port 8103, Procfile.oc2plus3rd) exits at boot if Kafka :9092 is down, and every member read/PATCH returns 500 if local oc2plus_crm lacks member_activity_status (repo 530 20261102000000 + 20261120000100); after a Docker restart kafka-1 stays Exited"
metadata:
  type: reference
---

Seen 2026-12-09 (OC-4875) after Docker Desktop restarted:

- **Kafka does not come back** with the other containers (`sellsuki_mono-kafka-1` stays `Exited (255)`). 3P then dies at boot with `FATAL Error init system event repository … localhost:9092: connection refused`, while overmind still shows the process "running" (air waits after the crash; touching a file did not rebuild). Fix: `docker start sellsuki_mono-kafka-1`, then `overmind quit` + start again on that socket.
- **Stale socket:** `OVERMIND_SOCKET=./.overmind-oc2plus3rd.sock overmind start -f Procfile.oc2plus3rd -D` said "already running" after the crash; `overmind status` gave connection refused. `overmind quit; rm -f ./.overmind-oc2plus3rd.sock` then start. The tmux socket name changes on each start (`/private/tmp/tmux-501/overmind-sellsuki-mono-*`, window `sellsuki-mono:oc2plus-3rd`).
- **Schema gap:** 3P main reads `member_activity_status` for every member (OC-4684). Local `oc2plus_crm` had `member_activity_log` but not that table → `GET /member*` 500, `POST /member` saves then 500 on read-back, `PATCH` 500 "lock member failed". Apply repo-530 `migrations/sqls/20261102000000-create-member-activity-status-up.sql` and `20261120000100-create-company-activity-settings-up.sql` (CREATE IF NOT EXISTS only) to local.
- Local has no gateway: send `X-Api-Key-Id`, `X-Company-Id`, `X-Api-Scope` yourself.

Related: [[reference-local-3rdparty-consent-acceptance-off]], [[feedback-compare-command-outputs-with-rtk-proxy]].
