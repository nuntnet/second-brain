---
name: reference-staging-th-runners-offline-on-sunday-check-runner-status-first
description: "MR pipelines (AI chat and OC2Plus repos) run on staging-th runners; all three were offline on Sunday 2026-12-06 and Saturday 2026-12-26, back on Monday. Check runner status before retrying jobs; plan weekend merges for Monday"
metadata:
  node_type: memory
  type: reference
  originSessionId: d03f00ab-d411-4c58-93fb-75b6f92a6341
  modified: 2026-12-28T04:10:55.013Z
---

Observed 2026-12-06 (a Sunday) at 10:45 +07, while landing AI-537: the retried jobs of chat-core !282 and ai-agent !137 stayed `pending` with no runner. `glab api "projects/<id>/runners"` showed the two production runners online and all three `Staging-th` runners (General, ARM, base) offline. MR jobs carry the tags `amd, docker, general, sellsuki, staging-th`, so only those runners can take them. `shipping.md` §9 names the nightly window only; one Sunday is what I saw, I did not check a Saturday or ask whether it is a schedule.

Seen again on **Saturday 2026-12-26 10:07** (OC-4925, 3rdparty-api !403): same three runners offline. A job opened Friday night and one retried on Saturday morning both aged out with `started_at` null; online again Monday 2026-12-28 10:07, one retry by id passed in about 3 minutes. So it covers both weekend days as far as observed; nobody has confirmed that it is a schedule. An MR opened Friday evening is realistically merged on Monday: schedule the check for Monday, not Saturday.

**How to apply:** before a "morning retry", run `glab api "projects/<id>/runners?per_page=50"` (unsandboxed, from inside the submodule) and look for an online staging-th runner. If none, do not retry: the job will age out as `stuck_pending_no_matching_runners` again. Say so and stop; do not look for another way to merge (`ci_must_pass`).

Related: [[reference_night_window_is_staging_th_only_production_runners_run]], [[feedback_morning_retries_in_waves_runner_cluster_is_12_nodes]].
