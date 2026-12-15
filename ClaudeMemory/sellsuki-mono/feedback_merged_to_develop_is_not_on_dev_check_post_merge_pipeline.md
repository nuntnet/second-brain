---
name: feedback_merged_to_develop_is_not_on_dev_check_post_merge_pipeline
description: "a green MR merged into develop can still never reach dev: read the develop branch's own post-merge pipeline (deploy_development) before saying 'on dev' or starting tier B"
metadata:
  type: feedback
---

On 2026-12-14 evening the OC wave's MRs were merged with green MR pipelines, and the ledger recorded "merged into develop". On 12-15 both frontends turned out not to be on dev: the post-merge develop pipelines had failed (backoffice FE `prepare` on runner_system_failure, member FE `unit_test` on a hook timeout in AppShell.spec), so `deploy_development` was skipped. Retrying only the failed job by id made the later jobs run and deploy by themselves.

**Why:** merge and deploy are two pipelines. Nothing on the MR shows the second one failed, so a tester on dev sees old code and files a bug.

**How to apply:** after a merge into develop, read `pipelines?ref=develop&per_page=1` and its `deploy_development*` job per repo, then confirm on the served bundle (grep the JS for a string the wave added; Last-Modified moves). Say "merged" and "on dev" separately. Same for main → staging, where `deploy_staging*` is a separate job.

Related: [[feedback_verify_as_the_user_sees_it]], [[feedback_morning_retries_in_waves_runner_cluster_is_12_nodes]], [[reference_pipeline_retry_runs_skipped_deploy_jobs]].
