# Memory Index

Titles are 1–3 words on purpose — each file's `description:` carries the real detail. Always open the file before relying on it. Domain detail lives in the sub-indexes at the bottom; open the one for the topic at hand.

## Feedback & how to work
- [Prior art: all Jira projects](feedback_prior_art_sweep_every_jira_project_not_just_target.md) — search PAT+AI+OC, read adjacent cards' content not titles
- [RBAC no-backfill plan](project_rbac_preset_backfill_cards_pat2872_2873.md) — all on PAT epic PAT-2874 (moved from AI board 11-17); CCS reconciler on develop only, rps on main
- [Internal hosts need VPN](reference_outline_mcp_vpn_blocker.md) — docs.sellsuki.com + outline MCP = WireGuard VPN only; `CONNECT_TIMEOUT` at start = VPN off → ask user to connect + Reconnect outline · MST collection hidden from list_collections · [VPN clients](reference_machine_vpn_clients_wireguard_is_company_vpn.md)
- [One-line commands](feedback_give_user_one_line_commands_not_heredocs.md) — things nunt runs = one line / script file, never a heredoc or JSON to paste; verify after
- [Thai](user_language_thai.md) · [Act](feedback_decisive_deep_execution.md) · [Self-explain](feedback_selfexplaining_ux.md) · [Subagents](feedback_subagent_model_tiering.md) · [PMM voice](feedback_product_marketing_voice.md) · [Design fidelity](feedback_design_handoff_full_fidelity.md) · [Entity pure](feedback_entity_pure_zod_dto.md)
- [Card=story](feedback_card_user_story_flows.md) · [No mid-sprint](feedback_no_scope_change_in_sprint.md) · [QA guide](feedback_qa_reproduce_guide.md) · [Cite line](feedback_ground_claims_file_line.md) · [Report not edit](feedback_report_wrong_cards_dont_edit.md) · [Fix reaches all](feedback_fix_must_reach_everyone.md) · [Central≠caller](feedback_central_service_no_caller_domain.md)
- [Reproduce](feedback_reproduce_the_number_before_asking.md) · [As user](feedback_verify_as_the_user_sees_it.md) · [Norm first](feedback_check_the_norm_before_calling_it_broken.md) · [Grep service](feedback_grep_the_spec_is_not_grep_the_service.md) · [Before GAP](feedback_search_before_declaring_gap.md) · [Absence](feedback_verify_absence_claims.md) · [head=sample](feedback_head_on_grep_is_sampling_not_verification.md) · [All layers](feedback_search_the_whole_stack_not_one_layer.md)
- [No bug card](feedback_no_bug_card_for_in_sprint_fixes.md) · [Codex](feedback_user_runs_codex_in_parallel.md) · [Push often](feedback_commit_push_along_the_way.md) · [Git flow](feedback_git_flow_main_develop_main.md) (main→develop test→same branch to main) · [No promo MR](feedback_no_develop_to_main_promotion_mrs.md) · [Git safety](feedback_parallel_sessions_git_safety.md) · [List MRs](feedback_list_open_mrs_before_opening_one.md) · [OC↔PAT](feedback_oc_pat_board_ownership_rule.md) · [OC→develop](feedback_oc2plus_merge_to_develop.md) (partly superseded) · [PIS FF](feedback_ff_only_force_push_ok.md) · [No tiny cards](feedback_no_tiny_cards_bundle_as_ac.md)
- [Generator no rmtree](feedback_generator_must_not_wipe_shared_dirs.md) — write only marker files
- [Nested po-lead](feedback_nested_po_lead_loses_drafts_write_to_files.md) — spawn writers from main session, write to files
- [gemini-2.5-flash only](feedback_gemini_25_flash_is_the_kb_answer_model.md) — SUPERSEDED 12-02: retired upstream, prod on gpt-4o-mini
- [Prove-red no head](feedback_prove_red_script_never_pipe_into_head.md) — head kills the restore; commit first; zsh needs ${=pkgs}
- [Wave = tsc + full e2e](feedback_wave_integration_full_suite_and_tsc_on_merged_tree.md) — unit green hid a TS2308; cards' e2e green hid 14 fails; attribute by card-head worktree
- [Journey first](feedback_journey_first_before_screens_on_multi_card_features.md) — multi-card feature: journey + probe table + prototype before screens; no screenshot-by-screenshot fixes
- [Probe every control](feedback_probe_every_control_against_real_service_before_ui.md) — control × entity table from the real service before UI; one 200 ≠ verified
- [Tests from card](feedback_tests_derive_from_the_card_not_the_code.md) — card = SSOT, never fit expected to code
- [Standing approval staging](feedback_standing_approval_merge_deploy_staging_after_gates.md) — gates green → merge/deploy staging myself · prod still ask
- [MR per wave, not per card](feedback_open_mr_per_wave_or_batch_not_per_card.md) — nunt 11-10 on the PAT5 BOLA set; scope beyond it not confirmed
- [Wave/ledger first](feedback_check_wave_lists_and_ledger_before_starting_a_card.md) — grep waves/*.md + docs/cards/<CARD>.md before briefing; wave card = no MR
- [Inbox gate not in mr-merge](feedback_mr_merge_does_not_check_inbox_gate.md) — run `inbox.py check <CARD>` before any merge to main; chat-core/console have no develop (AI-545 slipped 12-09)
- [Bot before merge](feedback_read_review_bot_before_merging.md) — read the bot Result line; green+mergeable ≠ bot passed
- [Verifier closes, pack for humans](feedback_verifier_closes_cards_review_pack_for_humans.md) — nunt cannot review every AC: verifier verdict counts, human-only rows → review pack, WIP ≤15 In Review
- [Done ≠ released to prod](feedback_jira_done_is_merged_plus_verified_not_released_to_prod.md) — Done = merged to main + verifier PASS; release tracked separately; the old 'on production' wording in shipping.md §1 misled a sweep (fixed 12-09)
- [Review-pack buckets](reference_review_pack_buckets_and_card_verdict_lines.md) — 11-24 HUMAN = has any human row (V rows unverified); parse "Card verdict:" lines in verify-2026-11-25
- [Staging baseline before merge](feedback_capture_staging_baseline_before_the_merge.md) — bug-fix card with a base-then-head staging AC: run the old image before merging; another session may deploy minutes after
- [Count ACs before Done](feedback_before_closing_card_count_jira_acs_against_verified_rows.md) — Jira `\[ \]` bullets were missed; verify every AC has a verdict + its commit is in the prod tag
- [Comment card](feedback_comment_jira_card_when_loop_closes.md) — Jira comment + status follows MR
- [MR after full ladder](feedback_open_mr_only_after_full_test_ladder_green.md) — unit + real-DB -p 1 + AC table proved red, then MR; kit…
- [Never cut AI reply](feedback_never_cut_ai_reply_gates_observe_only.md) — business-rule gates log, prompt enforces (D-060)
- [Urgent thread](feedback_keep_urgent_thread_visible.md) — don't bury live damage under a new topic
- [Sweep Codex branches](feedback_sweep_codex_branches_and_ship_whole.md) — Codex release branch is a superset; its BLOCKED ≠ PO blocker
- [Cap agents when waves parallel](feedback_parallel_wave_sessions_cap_agents_and_ladders.md) — ≤2 card agents, one ladder, e2e --workers=2; load hit ~150
- [Ask with full context](feedback_ask_decisions_with_full_context_not_bare_lists.md) — what/why/options+cost/recommendation
- [Console v9 = mess, reset first](feedback_console_v9_frontend_is_a_mess_reset_before_more_screens.md) — no more screens until audit + IA + visual direction agreed with nunt
- [Console UX rules](feedback_console_ux_story_presets_icons_generic.md) — story/wizard for newcomers, presets not free text, icon+hover not labels, never one industry
- [Data-page prototype review](feedback_prototype_review_controls_feasibility_date_ranges.md) — every control live (scripted), feasibility per number on the page, per-customer cycles/date range, one summary + one tab row
- [Other agents' runbooks](feedback_review_other_agents_runbooks_against_git_rules.md) — Grokbot runbook said rebase+force-push and stale "known red"; GET GitLab + translate to merge-main first
- [Handoff ≠ state](feedback_handoff_claims_check_ledger_and_mr.md) — check ledger + open MRs before trusting "no code yet"
- [Check env yourself](feedback_check_read_only_env_facts_yourself_user_does_not_know.md) — port-forward rps + grpcurl, don't ask
- [Agents never reset --hard](feedback_agents_never_reset_hard_cd_guard.md) — a subagent reset the monorepo ROOT 9× (failed cd) 11-19; briefs forbid destructive git, `cd X || exit`, merge-tree for trials
- [Watcher stops on timeout](feedback_background_watcher_must_stop_on_timeout_before_prod_write.md) — a timed-out wait must exit before any prod write; never chain apply/play after a wait in one bg command
- [Kill by PID, never pkill](feedback_never_pkill_pattern_kill_by_pid_on_macos.md) — BSD pkill reads a trailing -n as a pattern; a verifier killed Docker Desktop + apps
- [Read Job logs first](feedback_read_job_logs_before_deleting_the_job.md) — save logs before deleting a Job
- [Morning retries in waves](feedback_morning_retries_in_waves_runner_cluster_is_12_nodes.md) — ≤6–8 jobs per wave, 12-node runner
- [Sprint sweep = deploy](feedback_sprint_sweep_board_column_means_deploy_not_ac_proof.md) — column means deployed, not AC proven
- [Mock review](feedback_mock_mode_ui_review_check_real_adapter_before_calling_defect.md) — check real adapter before calling a defect
- [rtk cat strips comments](feedback_rtk_cat_strips_comments_never_use_cat_to_rewrite_files.md) — write files with python bytes
- [rtk proxy to compare](feedback_compare_command_outputs_with_rtk_proxy.md) — rtk truncates output, hides merge commits in git log, masks go test exit codes, said "ok" on pushes that never landed (ls-remote after); read raw
- [Vault CLI default = local docker](reference_vault_cli_default_is_local_docker_vault.md) — unset VAULT_ADDR writes to 127.0.0.1:8200 (docker); staging = VPN URL or Teleport port-forward + OIDC; force-sync ExternalSecret
- [Vault/prod: hand over commands](user_has_vault_and_prod_access_agent_hands_over_commands.md) — nunt has Vault+prod access
- [Backticks in "..." execute](reference_backticks_in_double_quoted_python_c_execute.md) — markdown in python -c "…" ran a migration; text goes in a file
- [Inbox ids collide](reference_decision_inbox_ids_collide_across_branches.md) — inbox.py = max+1 of THIS branch; sweep all branches first

- [Webhook event → worker 899](reference_oc2plus_webhook_new_event_needs_worker_899.md) — new OC2Plus webhook type also needs relay worker GitLab 899 (else quarantined); 530 has no event_type constraint

- [govulncheck GO-2026-6974](reference_govulncheck_go_2026_6974_otel_below_1_47.md) — since 12-09 any Go repo on otel < v1.47 fails dependency_scan; bump the 4 otel modules, not the MR's fault
- [mr-merge.sh misreads bot](reference_mr_merge_sh_misreads_bot_ready_lines.md) — "unclear" on free-worded Result lines; read it, then --accept-findings with the bot's verdict
- [Prod RDS one-shot psql pod](reference_prod_rds_one_shot_psql_pod.md) — chat-core/KC DBs are RDS; postgres:16 pod, DSN from secret, no --rm -i
- [QMS two plans → AI flaps](reference_qms_two_active_plans_flap_ai_quota_block.md) — AI-534: rag-core 503/"ระบบขัดข้อง" was ai-agent QUOTA_EXHAUSTED from an exhausted 2nd plan; check AI_DISABLED_BY_QUOTA first
- [KC prod readiness + 1 replica](project_knowledge_connector_prod_readiness_and_single_replica.md) — readiness 2–3.7s vs 1s probe → 502s; replica pinned 1; migration Job per tag

- [DS tokens built at runtime](reference_ds_tokens_built_at_runtime_probe_provider_not_dist.md) — --ssk-spacing-<step> lives on ssk-theme-provider :host; dist grep finds 0; probe getComputedStyle
- [Playground ≠ live chat](reference_kb_playground_is_not_an_oracle_for_live_chat.md) — KBPreview skips the escalate gates, different retrieval; read decision_traces score instead
- [Pipeline venv imports main checkout](reference_data_pipeline_venv_imports_main_checkout_not_worktree.md) — ad-hoc python in a data-pipeline worktree needs PYTHONPATH=src; print __file__
- [PDF worker outside workspace](reference_pdf_extraction_worker_is_outside_workspace.md) — rag_knowledge_base_data_pipline (pdf_layout.py); .codex-worktrees data-pipeline is a different repo
- [Console shots via e2e mock](reference_console_screenshots_via_e2e_mock_harness.md) — no login needed; own E2E_PORT, unsandboxed, before = detach origin/main

## Git / branches
- [Submodule worktree inside session wt](reference_session_worktree_hook_put_submodule_worktree_inside.md) — Write hook blocks other worktrees; nest it under the session worktree
- [Sparse docs worktree + reuse sibling merge](reference_sparse_docs_worktree_and_reuse_sibling_merge.md) — ledgers via --no-checkout + sparse docs/cards; reuse a pure wave+main merge
- [Stacked promotion wave](reference_stacked_promotion_wave_develop_to_main.md) — chain-merge in scratch worktree, user runs merge script
- [Commit only my lines of a shared dirty file](reference_commit_only_my_lines_of_a_shared_dirty_file_via_update_index.md) — INBOX.md carries other sessions' rows; hash-object + update-index --cacheinfo; if the shared index has others' staged files, commit via a temp GIT_INDEX_FILE + commit-tree
- [Auto mode blocks MR create](reference_auto_mode_blocks_glab_mr_create.md) — prepare JSON + create-mrs.sh · project ids inside
- [OC2Plus develop↔main diverged](reference_oc2plus_backoffice_develop_main_diverged_2026_10_11.md) — OC-4736 one-time reunion
- [rps/mgmt-backend lines](reference_rps_and_management_backend_develop_main_diverged.md) — rps not diverged, mgmt-backend is
- [Messaging develop↔main diverged](reference_messaging_backend_develop_main_diverged_oc4583.md) — main-cut MR into develop conflicts (OC-4583) · never…
- [Worktree from main lacks AI repos](reference_monorepo_worktree_from_main_lacks_ai_submodules_and_tooling.md) — detach-worktree each submodule; land ledgers on AI-49 with…
- [Sunday: staging-th runners offline](reference_staging_th_runners_offline_on_sunday_check_runner_status_first.md) — seen 2026-12-06 10:45; check `projects/<id>/runners` before a morning retry
- [Night = staging-th only](reference_night_window_is_staging_th_only_production_runners_run.md) — prod runners still run
- [First CI run of old specs](reference_first_ci_run_of_never_run_playwright_specs_finds_real_bugs_and_axe_baseline_drift.md) — real bugs + axe drift · never rebase pushed

## Projects / state
- [Projects / state](index_projects_state.md) — open for in-flight project facts (BOLA wave, PO pack, AI chat prod state, Meta app, CCS prod line, …)

## Jira
- [Jira](index_jira.md) — sprint ids, board quirks, MCP write/search traps, Thai edit drift

## Go / DB / sandbox
- [Unsandboxed TMPDIR shared](reference_unsandboxed_tmpdir_shared_log_names_collide.md) — sandbox-off $TMPDIR is /var/folders shared by all sessions; unit.log collided 11-20; log to scratchpad with a unique name
- [Sandbox: nested clone .git/config denied](reference_sandbox_nested_clone_git_config_denied.md) — clone/switch/push in .wt/<repo> unsandboxed; GOCACHE in $TMPDIR
- [Go rag-core needs go1.25](reference_go_rag_core_needs_go125_toolchain_sonic.md) — sonic v1.14.1 breaks on go1.26 as [build failed]; GOTOOLCHAIN=go1.25.0
- [chat-core suite under load](reference_chat_core_local_suite_under_load_and_testdb_leftover.md) — timeouts at load ~30 → re-run failed pkgs -p 1; drop the leftover <db>_tp_<hash>
- [rag-core: no blanket ruff format](reference_rag_core_ruff_format_touches_unrelated_files.md) — `ruff format src tests` rewrites ~34 unrelated files; CI only lints; format own files by path
- [rag-core branch fixtures](reference_capture_rag_core_branch_fixtures_via_git_archive.md) — git archive + rag-core .venv, drive real ASGI routes; Write hook = stay inside session worktree
- [ai-agent persona budget](reference_ai_agent_persona_layer_budget_drops_document_checks.md) — head text silently drops completeness check/checklist on gemini docs; diff main vs branch with a real persona
- [Dump the prompt first](reference_ai_agent_dump_exact_prompt_before_tuning_a_rule.md) — 0.35 with evidence admitted: read answer_trace.condition_match + the exact prompt before tuning a rule (AI-538: "## Page 3" read as age 3)
- [ai-agent unit suite](reference_ai_agent_unit_suite_sandbox_off_redis_packages_p1.md) — sandbox off, two Redis packages -p 1, GOPROXY=off, no develop branch
- [Shown instruction = followed](reference_prompt_instruction_shown_is_followed_gate_in_code.md) — ai-agent prompt rule: gate the turn in code, measure guard lines too; English rule leaked Chinese ~1%
- [Live eval gate](reference_live_llm_eval_must_gate_on_model_written_reply.md) — degrade templates pass language checks; gate on Decision reply; TryChat+MessageRef refused
- [Local AI stack: no rag-core chunks](reference_local_ai_stack_cannot_return_rag_core_chunks.md) — Procfile.ai-mvp = API only, fake vector store; chunk ACs = tier B staging; KB entry is the local lever
- [AC invariants: scope + random search](feedback_ac_invariant_wording_random_search_before_verifier.md) — 'exactly/every/never' rows about a limit rule failed 2 verifiers (AI-537); seeded property test first; verifier briefs: no process env
- [Ladder on a frozen tree](feedback_do_not_edit_a_tree_while_a_test_ladder_compiles_it.md) — editing mid-run = false [build failed], mixed commits
- [Go / DB / sandbox / test traps](index_go_db_sandbox.md) — sandbox, go cache, pgx/gorm, chat-core test DBs, console e2e ports, ssk-* components, merge traps

- [Local 3P boot traps](reference_local_3p_boot_needs_kafka_and_activity_status_tables.md) — kafka-1 stays Exited after Docker restart → 3P FATAL; member 500s = apply 530 activity-status migrations locally
- [Local seed-dev account](reference_local_seed_dev_account_nuntnet.md) — nuntnet@gmail.com / 28c87280…; nuntawit@ lacks CCS1 system roles; check via Keto roles namespace

## Sub-indexes — open when the topic comes up
- [AI chat / KB](index_ai_chat.md) — KB eval, staging recipes, console, rag-core, Vault (incl. everything formerly listed here)
- [Tests](index_tests.md) — slog, testify, Robot, axe, jsdom, DB-test -p 1, scenario harness, prompt A/B
- [Identity / CCS / rps](index_identity_ccs.md) — Kratos, Keto, rps, CCS config, local traps
- [BOLA](index_bola.md) — deploy, access model, LINE/LIFF, contact, APM
- [OC2Plus](index_oc2plus.md) — prod DB, member app, 3rd-party API, loyalty, consent
- [Personal / infra](index_infra.md) — machine, local stack, overmind, Caddy, rtk, DNS, runners
- [Git / CI](index_git_ci.md) — merge traps, submodules, CI, review bot · [auto-merge no CI](reference_glab_auto_merge_merges_immediately_without_ci_gate.md) · [Outdated deploy job](reference_gitlab_outdated_deployment_job_skips_the_newer_pipeline.md)
- [Patona / OMS / QMS / DS](index_patona_oms_ds.md) · [AI Chat Platform](index_ai_chat.md)
- [Resume dead subagent](reference_resume_dead_subagent_by_sendmessage_not_respawn.md) — SendMessage the same agentId
- [Team workflow goal](project_team_workflow_sharing_goal.md) · [Test users = infra](project_test_users_as_infrastructure.md) · [pstack](project_pstack_as_workflow_benchmark.md) · [SukiSpace vision](project_sukispace_marketplace_ais_vision.md)
- [dev onboarding dead ends](project_dev_onboarding_dead_ends_2026_10_11.md) — 2 unfixed blockers for new dev users
- [Env / sandbox / test / worktree traps](index_traps_tail.md) — verifier exec denied, sandbox glab/go/TMPDIR, ssk-* DS quirks, e2e ports, ladders, worktree/merge traps, console login
- [Providers patona/poshmedica](reference_providers_patona_poshmedica_company_pickers.md) — prod has no "sellsuki" provider yet (PAT-1529 renames patona); each app's company picker filters its own provider
- [Prod onboarding state 11-17](project_ai_chat_prod_onboarding_state_2026_11_17.md) — CCS prod v1.7.0, Owner chat perms granted by hand, re-grant CronJob suspended, AI-466 replaces OC2Plus route, trial-only plan defaults
- [Staging deploy: read the job, not the CI file](reference_frontend_staging_deploy_manual_gate_is_in_sre_template.md) — console `deploy_staging` is manual via the SRE template; prove the build by bundle name + last-modified
- [Console header → chat-core CORS](reference_console_new_request_header_needs_chat_core_cors.md) — AllowHeaders hard-coded; kit traceparent broke staging console 11-23; ship CORS first
- [Local console logout](reference_local_console_logout_needs_kratos_ui_main.md) — local kratos-ui-go old branch breaks it; use accounts.sellsuki.local/logout; replay with a session before claiming fixed
- [Console prod pipeline](reference_console_prod_unit_job_flaky_on_prod_runner.md) — fixed in v1.2.7 (1h45m); shared `test` lock blocks prod at night; deploy_production is MANUAL; verify on the site
- [App registry write perm](project_portal_app_registry_write_permission_welcome_apps.md) — config.update on sellsuki.user:"": dev 4 holders, staging none; Welcome Apps page (Kim) develop-only
- [catalog-frontend iframe-only](project_catalog_frontend_iframe_only_never_embedded.md) — no workspace host ever embedded it (they embed PIS); CCS3 = first host, needs whitelist + pc.* handlers
- [Verdict headline ≠ move](feedback_verdict_headline_is_not_the_proposed_move_read_the_section.md) — read the whole verifier section before saying a card closes; release-plan.py matches exact strings
- [Verifier sweep: disk full](feedback_verifier_sweep_disk_full_dispatch_one_at_a_time.md) — one verifier at a time, small scratch; no mass Done without verdicts
- [D-049 Vault v14](project_d049_staging_vault_secret_v14_vault_token_changed.md) — only VAULT_TOKEN changed 10-24, no key removed
- [Hot-lead sender = AI-399](reference_hot_lead_sender_exists_ai399_flag_off_everywhere.md) — sender+guard exist, flag off everywhere; notify UI route; per-workspace group filter undecided
