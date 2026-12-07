---
name: reference-frontend-staging-deploy-manual-gate-is-in-sre-template
description: "ai-chat-admin-frontend `deploy_staging` on a main pipeline is MANUAL; the gate lives in the included SRE template, so the repo's own .gitlab-ci.yml shows no `when: manual`. Read the job's status on the pipeline, not the CI file"
metadata:
  node_type: memory
  type: reference
  originSessionId: 530dfdbe-a2cf-4379-8237-1f2c563f0a88
  modified: 2026-12-07T10:49:37.770Z
---

2026-12-07 (AI-540): I read `frontend/ai-chat-admin-frontend/.gitlab-ci.yml`, saw `deploy_staging:` with no `when: manual`, and reported "the console deploys to staging by itself when main passes". Wrong: job 301338 on main pipeline 70920 sat at `manual` for two hours, and staging kept serving the 2026-12-04 bundle. The manual rule comes from the include `sellsuki/sre/deployment/pipeline-deployment` → `pipelines/gitlab-ci-pipeline.generic-frontend-npm-th.yml`.

**How to apply:** to say how a repo reaches staging, read the job on a real pipeline (`glab api projects/<id>/pipelines/<n>/jobs` → `status: manual` vs `created/success`), not the repo's CI file alone. On the AI chat repos as of that day: ai-agent `deploy_staging_th_amd` runs by itself on main; chat-core `deploy_staging_th_arm` + nine `deploy_cron_staging_arm` are manual; console `deploy_staging` is manual.

**Proving which console build staging serves:** fetch `https://ai-chat-admin.staging-th.sellsuki.com/`, take the `assets/index-<hash>.js` name, download it and check `last-modified` plus a string the change added (`data-testid` values survive the build; 381 of them in the bundle). There is no version endpoint.

Related: [[reference_console_prod_unit_job_flaky_on_prod_runner]], [[reference_ai_chat_staging_is_ns_sellsuki_and_how_to_release_there]].
