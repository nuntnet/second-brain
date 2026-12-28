---
name: index_git_ci
description: Sub-index of memories for Git / CI — moved out of MEMORY.md 2026-09-27 to keep the loaded index under its size limit
metadata:
  node_type: memory
  type: reference
  originSessionId: ccfb255b-0fea-477f-99bd-b3126c270359
  modified: 2026-12-28T04:10:42.550Z
---

# Git / CI — sub-index

Open the topic file before relying on any line here.

- [CRLF vue](reference_crlf_vue_files_reflow_on_text_rewrite.md) · [FF reverts](reference_fast_forward_merge_silently_reverts.md) · [Semantic break](reference_silent_semantic_merge_break.md) · [Dup symbols](reference_parallel_sessions_duplicate_symbols.md) · [.bak](reference_bak_restore_drops_comments.md) · [Cherry-pick](reference_cherry_pick_divergence_looks_like_lost_work.md) · [Worktree rewind](reference_worktree_remove_rewinds_main_checkout.md) · [Grep origin](reference_grep_stale_branch_not_origin.md)
- [Shallow](reference_submodules_are_shallow_clones.md) · [@{u} zero](reference_git_upstream_false_zero.md) · [Bot reason](reference_review_bot_finding_right_reason_wrong.md) · [Narrow MR](reference_stale_narrow_fix_mr_reverts_the_broad_one.md) · [Gen conflict](reference_generated_file_merge_conflict_regenerate.md) · [Stale conflict](reference_gitlab_stale_conflict_after_force_push.md) · [merge 405](reference_glab_mr_merge_405_means_pipeline_running.md)
- [land.py ตกหล่น](reference_land_py_misses_ledger_subtables.md) — MR ในตารางย่อยของ ledger ไม่ถูกอ่าน การ์ดขึ้น "merge ครบ" ทั้งที่ยังเปิด · เช็คด้วย glab
- [อย่าท่องกฎ CI กลางคืน](feedback_check_pipeline_dont_recite_night_rule.md) — ทายว่าแดงสองรอบ จริงเขียว · ดู pipeline ก่อนพูด
- [CronJob ไม่ pull](reference_helm_installs_cronjob_without_pulling.md) — deploy job สำเร็จทั้งที่ image ผิด หลักฐานโผล่อีก 5 นาทีให้หลัง
- [Retry deploys](reference_pipeline_retry_runs_skipped_deploy_jobs.md) · [Go module CI](reference_gitlab_private_go_module_ci.md) · [Bot targets](reference_gitlab_review_bot_targets.md) · [Dead runner](reference_dead_staging_runner_tag.md) · [ci stale](reference_glab_ci_status_stale_pipeline.md) · [auto-merge](reference_glab_auto_merge_does_not_wait.md) · [rules descope](reference_gitlab_rules_silently_descope_jobs.md) · [SRE tpl](reference_shared_library_skips_sre_template.md) · [Coverage](reference_coverage_gate_on_dbless_job.md)
- [push หลัง merge](reference_push_after_mr_merged_orphans_commits.md) — commit ที่ push ตามหลัง MR merge ค้างเงียบ · เช็ค merge-base + MR state ก่อนบอกว่าเข้าแล้ว (OC-4621)
- [glab host=cwd](reference_glab_api_host_follows_cwd.md) — `glab api` นอก checkout ของ GitLab ยิงไป gitlab.com ได้ค่าว่าง · watcher เบื้องหลังเงียบ 50 นาที · ตั้ง `GITLAB_HOST=gitlab.sellsuki.com`
- [govulncheck GO-2026-6974](reference_govulncheck_go_2026_6974_otel_below_1_47.md) — since 12-09 any Go repo on otel < v1.47 fails dependency_scan; bump the 4 otel modules, not the MR's fault
- [Develop twin push](reference_develop_twin_push_create_remote_branch_first.md) — create the remote branch at develop via API before pushing (redact hook); run the whole suite on the twin
- [entity has no CI](reference_entity_repo_no_ci_mr_merge_refuses.md) — mr-merge.sh refuses; a person merges entity MRs, then tags
- [Submodule worktree inside session wt](reference_session_worktree_hook_put_submodule_worktree_inside.md) — Write hook blocks other worktrees; nest it under the session worktree
- [Sparse docs worktree + reuse sibling merge](reference_sparse_docs_worktree_and_reuse_sibling_merge.md) — ledgers via --no-checkout + sparse docs/cards; reuse a pure wave+main merge
- [Stacked promotion wave](reference_stacked_promotion_wave_develop_to_main.md) — chain-merge in scratch worktree, user runs merge script
- [Auto mode blocks MR create](reference_auto_mode_blocks_glab_mr_create.md) — prepare JSON + create-mrs.sh · project ids inside
- [OC2Plus develop↔main diverged](reference_oc2plus_backoffice_develop_main_diverged_2026_10_11.md) — OC-4736 one-time reunion
- [rps/mgmt-backend lines](reference_rps_and_management_backend_develop_main_diverged.md) — rps not diverged, mgmt-backend is
- [Messaging develop↔main diverged](reference_messaging_backend_develop_main_diverged_oc4583.md) — main-cut MR into develop conflicts (OC-4583) · never…
- [Worktree from main lacks AI repos](reference_monorepo_worktree_from_main_lacks_ai_submodules_and_tooling.md) — detach-worktree each submodule; land ledgers on AI-49 with…
- [Weekend: staging-th runners offline](reference_staging_th_runners_offline_on_sunday_check_runner_status_first.md) — seen Sun 12-06 and Sat 12-26, back Monday; check `projects/<id>/runners` before a morning retry
- [Night = staging-th only](reference_night_window_is_staging_th_only_production_runners_run.md) — prod runners still run
- [First CI run of old specs](reference_first_ci_run_of_never_run_playwright_specs_finds_real_bugs_and_axe_baseline_drift.md) — real bugs + axe drift · never rebase pushed
- [glab mr close refuses on red CI](reference_glab_mr_close_refuses_on_red_pipeline_use_api.md) — MR stays open; use the API state_event=close and read it back
- [Auto-fix = GitHub only](reference_auto_fix_monitor_github_only_not_gitlab.md) — app refuses GitLab MRs; never offer it here, read pipeline + bot once instead
