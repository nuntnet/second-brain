---
name: reference_ai_chat_staging_deploy_modes_per_repo
description: "AI chat staging deploy per repo on main — ai-agent deploys itself (eks_staging_th cluster, not visible from the teleport kube context); chat-core and console deploy jobs are manual; migrations go first via a Job copied from docs/release/jobs"
metadata:
  node_type: memory
  type: reference
  originSessionId: 78b38b6c-036d-45a5-a343-b52cb993e6dd
  modified: 2026-12-19T04:18:51.778Z
---

Observed 2026-12-19 deploying reply-path v2 wave B:

- **ai-agent**: the main pipeline's `deploy_staging_th_amd` runs on its own after the build. It targets `eks_staging_th-cluster`, which the teleport staging-th kube context does not show, so check the job status in GitLab instead of looking for the pod.
- **chat-core**: `deploy_staging_th_arm` is `manual`. Apply pending migrations first with a Job copied from `docs/release/jobs/ai577-580-chat-core-0158-0160-staging.yaml`. Change the image tag and the Job name to the commit being deployed. Crons call chat-core over HTTP and need no redeploy.
- **console**: `deploy_staging` is `manual` and uploads to S3.
- Staging chat-core may already be on a newer main commit than the last wave. Another session deployed AI-560 in between. Read the running image before assuming which migrations are pending.
- Trap: `git show :<path>` once printed nothing, and the agent then staged an empty blob. Always check the size of anything bound for `update-index`.

Related: [[reference_ai_chat_staging_is_ns_sellsuki_and_how_to_release_there]], [[reference_staging_chat_core_replay_recipe_in_pod_wget]]
