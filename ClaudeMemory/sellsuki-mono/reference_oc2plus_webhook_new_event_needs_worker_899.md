---
name: reference_oc2plus_webhook_new_event_needs_worker_899
description: "A new OC2Plus outbound-webhook event type needs the relay worker (GitLab 899, outside the monorepo) too, or the outbox row is quarantined"
metadata:
  node_type: memory
  type: reference
  originSessionId: dc3d2e35-747d-45c3-9606-33c68c3ec127
  modified: 2026-12-02T16:54:08.357Z
---

The OC-4428 outbound webhook pipeline has a hop that lives OUTSIDE the monorepo: the relay worker
`sellsuki/oc2plus/line-crm/backend/oc2plus-line-crm-worker-outbound-webhook` (GitLab project 899).
It routes only the event types listed in `cmd/generics_server/helper.go memberEventTypes`
(constants in `src/use_case/model/event_outbox.go`); any other `crm_event_outbox.event_type` is
**quarantined**, not sent and not errored.

So a new webhook event = producer (member-api / 3rdparty-api / backoffice-api) + backoffice-api
fan-out (`supportedWebhookEvents`, fanout switch, spec enum) + **worker 899**. Deploy order: worker
first. Found on OC-4746 (2026-12-02) — the card listed three repos and missed this one.

Also checked then: migration repo 530 has NO check constraint on `event_type`, so new types need
no migration. Read both via `glab api projects/<id>/repository/files/...` (needs sandbox off).
Related: [[reference_oc2plus_jira_project]]
