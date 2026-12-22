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
- [Quality = default, not a flag](feedback_quality_behaviour_is_default_not_a_flag.md) — nunt 12-10: no per-workspace hidden flags for quality/safety behaviour; ship as default, gate on staging
- [Reply quality = 100%](feedback_ai_reply_quality_target_is_100_percent.md) — nunt 12-21: AI reply ACs on staging target 100% of measured turns; report N/M and every failing turn
- [Staging temperature NULL](project_staging_workspaces_temperature_null_provider_default.md) — all 50 staging workspaces send no temperature (provider default); 0.2 platform default proposed, undecided
- [No vertical logic in code](feedback_ai_chat_no_vertical_business_logic_in_code.md) — AI chat is multi-business: words/patterns/vertical = per-workspace data + presets; code = generic engine only (AI-557 regressed this 12-12)
- [Generator no rmtree](feedback_generator_must_not_wipe_shared_dirs.md) — write only marker files
- [Nested po-lead](feedback_nested_po_lead_loses_drafts_write_to_files.md) — spawn writers from main session, write to files
- [Wave = tsc + full e2e](feedback_wave_integration_full_suite_and_tsc_on_merged_tree.md) — unit green hid a TS2308; cards' e2e green hid 14 fails; attribute by card-head worktree
- [Journey first](feedback_journey_first_before_screens_on_multi_card_features.md) — multi-card feature: journey + probe table + prototype before screens; no screenshot-by-screenshot fixes
- [Probe every control](feedback_probe_every_control_against_real_service_before_ui.md) — control × entity table from the real service before UI; one 200 ≠ verified
- [Card writers: origin/main](feedback_card_writers_read_origin_main_not_local_stack.md) — checkouts sit on local/stack; 10/42 card code claims were wrong vs main 12-14; brief agents to `git show origin/main:`
- [Sharpen sprint cards first](feedback_sharpen_before_implementing_sprint_cards.md) — nunt 12-11: cards pulled from a sprint list get /sharpen + content re-check before any build
- [Tests from card](feedback_tests_derive_from_the_card_not_the_code.md) — card = SSOT, never fit expected to code
- [Standing approval staging](feedback_standing_approval_merge_deploy_staging_after_gates.md) — gates green → merge/deploy staging myself · prod still ask
- [MR per wave, not per card](feedback_open_mr_per_wave_or_batch_not_per_card.md) — default everywhere since 11-13; OC 12-11: one MR/repo → develop, close per-card MRs, main MR later
- [Merged ≠ on dev](feedback_merged_to_develop_is_not_on_dev_check_post_merge_pipeline.md) — develop's post-merge pipeline can fail and skip deploy; check it + the served bundle before tier B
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
- [Urgent thread](feedback_keep_urgent_thread_visible.md) — don't bury live damage under a new topic
- [Sweep Codex branches](feedback_sweep_codex_branches_and_ship_whole.md) — Codex release branch is a superset; its BLOCKED ≠ PO blocker
- [Cap agents when waves parallel](feedback_parallel_wave_sessions_cap_agents_and_ladders.md) — ≤2 card agents, one ladder, e2e --workers=2; load hit ~150
- [Ask with full context](feedback_ask_decisions_with_full_context_not_bare_lists.md) — what/why/options+cost/recommendation
- [Data-page prototype review](feedback_prototype_review_controls_feasibility_date_ranges.md) — every control live (scripted), feasibility per number on the page, per-customer cycles/date range, one summary + one tab row
- [Other agents' runbooks](feedback_review_other_agents_runbooks_against_git_rules.md) — Grokbot runbook said rebase+force-push and stale "known red"; GET GitLab + translate to merge-main first
- [Board sweep: read card + MR](feedback_board_sweep_read_card_and_mr_state_before_calling_superseded.md) — titles/ledgers misjudged 3/9 To Do cards 12-11; check card body, named MRs, inbox before 'close/superseded'
- [Pending work: Jira sprint too](feedback_pending_work_answer_check_jira_sprint_not_only_gitlab.md) — nunt 12-22: read the sprint before calling work ค้าง; also check Done cards' code is on main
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

- [OC2Plus stack: dev-ensure](reference_oc2plus_local_stack_start_dev_ensure_stale_sockets.md) — stale overmind sockets block start; `scripts/dev-ensure.sh ensure`; member web 5183 not in its registry
- [AI stack needs central-config](reference_ai_stack_without_central_config_turns_agent_off.md) — without :8085 every live turn = agent_disabled; check /system/flags source_healthy first
- [ux-ui-check semver](reference_ux_ui_check_semver_for_in_repo_ds.md) — receipts must be file paths; in-repo DS version = 0.0.0+<sha>; member FE has no .claude
- [Custom-field writers need BAPI lock](reference_oc2plus_custom_field_value_writers_need_bapi_advisory_lock.md) — member_custom_field_value writers take `custom_field:<company>` advisory lock + re-read defs; 3P OC-4875 misses it
- [Webhook event → worker 899](reference_oc2plus_webhook_new_event_needs_worker_899.md) — new OC2Plus webhook type also needs relay worker GitLab 899 (else quarantined); 530 has no event_type constraint

- [Middleware: never write captured cfg](feedback_fiber_middleware_never_write_captured_config.md) — agent wrote cfg.ProviderCode per request in a shared closure → 1/200 cross-tenant check + race; review factories, add a -race concurrent test
- [Commit with a pathspec](feedback_commit_with_pathspec_shared_index_has_other_sessions_staged_work.md) — root index holds other sessions' staged files; a failed step + bare `git commit` committed their AI-469 deletion under my message 12-13; `git commit -- <paths>`
- [TMPDIR shared](reference_tmpdir_is_shared_between_sessions_use_scratchpad.md) — /tmp/claude-501 is every session's; I ran another session's c.py and made an empty root commit 12-15; scripts go in the scratchpad
- [MR create denied on relayed OK](reference_auto_mode_denies_mr_create_on_peer_relayed_approval.md) — side session: ask nunt there directly before opening MRs, early enough for CI
- [Never chain merges via pipe](feedback_never_chain_mr_merges_through_a_pipe.md) — `| tail &&` merged CCS2 before its CCS backend; one merge per command, GET state before the next
- [Bot silent: bola-backend, CCS2](reference_review_bot_silent_on_bola_backend_and_ccs2.md) — no bot review since !323 / !54 (12-11); independent subagent review + --accept-findings
- [Bot skips Draft MRs](reference_review_bot_skips_draft_mrs_push_to_trigger.md) — undraft does not trigger a review; push a real commit
- [ai-agent provider = LLM vendor](reference_ai_agent_provider_param_is_llm_vendor_not_ccs_provider.md) — ?provider/ProviderForSource/gate = openrouter, not CCS provider; tenant scoping lives in mgmt (D-591/592); no ai-agent on dev
- [CCS env facts](reference_ccs_env_facts_invite_host_chat_allowlist_agent_pod.md) — invite host join.*; dev chat allow-list 'insurance' absent; agent pod 127.0.0.1:80
- [rps backfill Job + --remove](reference_rps_backfill_tool_staging_job_and_remove_mode.md) — run newer tool image as one-off Job (secret keys, alpine sh); bot skips rps MRs → --accept-findings
- [mr-merge.sh misreads bot](reference_mr_merge_sh_misreads_bot_ready_lines.md) — "unclear" on free-worded Result lines; read it, then --accept-findings with the bot's verdict
- [Processor, not controller (D-415)](project_sellsuki_is_data_processor_not_controller_d415.md) — end-user/Meta deletion never deletes tenant data; audit + notify owner
- [AI chat staging deploy modes](reference_ai_chat_staging_deploy_modes_per_repo.md) — ai-agent auto-deploys (eks cluster, not in teleport ctx); chat-core/console manual; migration Job first
- [messaging deploys](reference_messaging_backend_deploy_staging_from_main_prod_from_tag.md) — main + vX.Y.Z tag pipelines build on their own; both deploy jobs (staging, prod) are manual (play after approval)
- [rag-core-python DSN = +asyncpg](reference_rag_core_python_prod_dsn_is_sqlalchemy_asyncpg.md) — strip `+asyncpg` in the psql pod or it hits the local socket
- [Drive OAuth worker = data-pipeline CronJob](reference_drive_oauth_worker_is_data_pipeline_cronjob.md) — KC audience → rag-core visibility mapping lives outside the workspace
- [Prod RDS one-shot psql pod](reference_prod_rds_one_shot_psql_pod.md) — chat-core/KC DBs are RDS; postgres:16 pod, DSN from secret, no --rm -i

- [ssk-button width=full](reference_ssk_button_width_takes_tokens_full_not_100_percent.md) — `100%` is dropped silently; assert the inner shadow button's width
- [DS tokens built at runtime](reference_ds_tokens_built_at_runtime_probe_provider_not_dist.md) — --ssk-spacing-<step> lives on ssk-theme-provider :host; dist grep finds 0; probe getComputedStyle

- [kratos-ui return_to guard](reference_kratos_ui_return_to_guard_refuses_bola_hosts.md) — "original URL is not allowed" = kratos-ui PAT-1526 guard (CCS domains + WHITELIST_DOMAIN), not ory-helm; BOLA hosts fixed via !205/!206

- [Pane blocks cross-host XHR](reference_browser_pane_blocks_cross_origin_xhr_on_sellsuki_local.md) — CCS3/bola FE render empty in the pane (ERR_BLOCKED_BY_CLIENT); headless Playwright via bola-frontend node_modules; also: `go build ./cmd/bola_server/` overwrites a tracked binary
- [Fiber 4 KB → 431](reference_fiber_4kb_header_431_large_cookies.md) — "no permission"/missing text in nunt's browser = 431 from large cookies; 16 KB buffer fix (CCS, pis-api, i18n done)

## Git / branches
- [bola-backend develop≠main](reference_bola_backend_develop_main_diverged_use_develop_cherry_pick.md) — main-cut branch conflicts with develop; develop MR = `<branch>-develop` cherry-pick
- [sellercenter develop MR](reference_sellercenter_develop_mr_needs_cherry_pick_branch.md) — main has SukiSpace work develop lacks; clean merge still drags 46 commits → `<branch>-develop` cherry-pick; main checkout's node_modules is stale
- [Commit only my lines of a shared dirty file](reference_commit_only_my_lines_of_a_shared_dirty_file_via_update_index.md) — INBOX.md carries other sessions' rows; hash-object + update-index --cacheinfo; if the shared index has others' staged files, commit via a temp GIT_INDEX_FILE + commit-tree

## Projects / state
- [Projects / state](index_projects_state.md) — open for in-flight project facts (BOLA wave, PO pack, AI chat prod state, Meta app, CCS prod line, …)

## Jira
- [Jira](index_jira.md) — sprint ids, board quirks, MCP write/search traps, Thai edit drift

## Go / DB / sandbox
- [Go / DB / sandbox / test traps](index_go_db_sandbox.md) — sandbox, go cache, pgx/gorm, chat-core test DBs, console e2e ports, ssk-* components, merge traps


## Sub-indexes — open when the topic comes up (AI chat traps, git/CI/worktree traps, Go/sandbox traps and CCS/identity traps live there, not here)
- [AI chat / KB](index_ai_chat.md) — KB eval, staging recipes, console, rag-core, Vault (incl. everything formerly listed here)
- [Tests](index_tests.md) — slog, testify (AssertNotCalled arg count), Robot, axe, jsdom, DB-test -p 1, scenario harness, prompt A/B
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
- [catalog-frontend iframe-only](project_catalog_frontend_iframe_only_never_embedded.md) — no workspace host ever embedded it (they embed PIS); CCS3 = first host, needs whitelist + pc.* handlers
- [Verdict headline ≠ move](feedback_verdict_headline_is_not_the_proposed_move_read_the_section.md) — read the whole verifier section before saying a card closes; release-plan.py matches exact strings
- [Verifier sweep: disk full](feedback_verifier_sweep_disk_full_dispatch_one_at_a_time.md) — one verifier at a time, small scratch; no mass Done without verdicts
- [D-049 Vault v14](project_d049_staging_vault_secret_v14_vault_token_changed.md) — only VAULT_TOKEN changed 10-24, no key removed
