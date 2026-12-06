---
name: reference-staging-th-runners-offline-on-sunday-check-runner-status-first
description: "MR pipelines of the AI chat repos run on staging-th runners; on Sunday 2026-12-06 10:45 all three were offline, so a morning retry stayed pending. Check runner status before retrying jobs"
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-06T03:44:56.395Z
---

Observed 2026-12-06 (a Sunday) at 10:45 +07, while landing AI-537: the retried jobs of chat-core !282 and ai-agent !137 stayed `pending` with no runner. `glab api "projects/<id>/runners"` showed the two production runners online and all three `Staging-th` runners (General, ARM, base) offline. MR jobs carry the tags `amd, docker, general, sellsuki, staging-th`, so only those runners can take them. `shipping.md` §9 names the nightly window only; one Sunday is what I saw, I did not check a Saturday or ask whether it is a schedule.

**How to apply:** before a "morning retry", run `glab api "projects/<id>/runners?per_page=50"` (unsandboxed, from inside the submodule) and look for an online staging-th runner. If none, do not retry: the job will age out as `stuck_pending_no_matching_runners` again. Say so and stop; do not look for another way to merge (`ci_must_pass`).

Related: [[reference_night_window_is_staging_th_only_production_runners_run]], [[feedback_morning_retries_in_waves_runner_cluster_is_12_nodes]].
