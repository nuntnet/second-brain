---
name: index_ai_chat
description: Sub-index of memories for AI Chat Platform — moved out of MEMORY.md 2026-09-27 to keep the loaded index under its size limit
metadata:
  node_type: memory
  type: reference
  originSessionId: ce728c58-5ecc-44e7-9e4f-9ab68d5393d4
  modified: 2026-12-22T12:18:49.797Z
---

# AI Chat Platform — sub-index

- [ai-agent provider = LLM vendor](reference_ai_agent_provider_param_is_llm_vendor_not_ccs_provider.md) — ?provider/ProviderForSource/gate = openrouter, not CCS provider; tenant scoping lives in mgmt (D-591/592); no ai-agent on dev
- [messaging deploys](reference_messaging_backend_deploy_staging_from_main_prod_from_tag.md) — main + vX.Y.Z tag pipelines build on their own; both deploy jobs (staging, prod) are manual (play after approval)
- [rag-core-python DSN = +asyncpg](reference_rag_core_python_prod_dsn_is_sqlalchemy_asyncpg.md) — strip `+asyncpg` in the psql pod or it hits the local socket
- [Drive OAuth worker = data-pipeline CronJob](reference_drive_oauth_worker_is_data_pipeline_cronjob.md) — KC audience → rag-core visibility mapping lives outside the workspace
- [Prod RDS one-shot psql pod](reference_prod_rds_one_shot_psql_pod.md) — chat-core/KC DBs are RDS; postgres:16 pod, DSN from secret, no --rm -i
- [Staging temperature NULL](project_staging_workspaces_temperature_null_provider_default.md) — all 50 staging workspaces send no temperature (provider default); 0.2 platform default proposed, undecided

Open the topic file before relying on any line here.

- [Plan](project_ai_chat_platform_plan.md) · [Arch](reference_ai_platform_architecture_artifact.md) · [E0](project_ai_chatsystem_e0_structure.md) · [Gating](project_ai_platform_deploy_gating.md) · [FE design](reference_ai_chat_frontend_design.md) · [MVP](project_ai_mvp_integration.md) · [Neutral](project_chat_platform_is_vertical_neutral.md) · [Sprint 2-4](project_ai_sprint234_autonomous_run.md) · [Merge order](project_ai_chatcore_merge_order.md) · [Topology risk](project_ai_merge_topology_risk.md)
- [SLA](project_sla_ladder_engine_state.md) · [Board stale](reference_ai_board_stale_cards.md) · [In Review](reference_ai_board_in_review_means_merged_unverified.md) · [Placeholder](project_ai_placeholder_cards_review.md) · [Gap sweep](project_ai_backlog_gap_sweep_202608.md) · [E8](project_e8_remaining_blockers.md) · [Audit](reference_ai_chatbot_completeness_audit.md) · [Stateless](project_ai_agent_stateless.md) · [agent CI](reference_ai_agent_ci_gaps.md) · [Flag](reference_flag_without_enforcement.md) · [2658](project_pat2658_reference_collision.md)
- [Admin BFF](reference_chatcore_is_the_admin_bff.md) · [Bootstrap](project_chatcore_role_bootstrap_and_eastwest_auth.md) · [Unprefixed](reference_chatcore_unprefixed_chat_workspace.md) · [List derived](project_chatcore_company_list_derived_not_asked.md) · [0066](reference_chatcore_migrations_break_at_0066.md) · [Route timeout](reference_chatcore_route_tests_timeout_under_load.md) · [WS flaky](reference_chatcore_route_workspace_flaky_under_load.md) · [Zero panic](reference_chatcore_zero_value_usecase_panics.md) · [core CI](reference_chatcore_ci_gaps.md)
- [ของมีอยู่ แต่ไปไม่ถึง](reference_it_exists_but_cannot_reach_the_cluster.md) — สี่ครั้งในคืนเดียว · ตรวจของในคลัสเตอร์ ไม่ใช่ job ที่ผลิตมัน
- [Boot guard pins image](reference_boot_guard_pins_an_old_image_silently.md) — cluster เขียว 1/1 แต่ image ค้าง 16 วัน เพราะ guard ตอน boot + Helm --atomic
- [2 hops](reference_chatcore_ragcore_two_hops.md) — console KB hop กับ reply retrieval hop คนละ credential ตันคนละเรื่อง
- [Dual embed](project_ragcore_dual_embedding_paths.md) · [Tiers](reference_rag_core_visibility_tiers.md) · [KB blockers](reference_kb_entries_three_blockers.md) · [Conv Intel](project_ai_conversation_intelligence.md) · [Port map](project_ai_admin_port_backend_map.md) · [No FE](reference_backend_without_frontend_is_invisible.md) · [150](project_ai150_members_read_only.md) · [119](project_ai119_push_deferred.md) · [115](project_ai115_conversation_goal_backend_only.md) · [146](project_ai146_onboarding_wizard_not_started.md)
- [case_type](project_case_type_setting_has_no_home.md) · [Provider=CCS1](project_provider_create_lives_in_ccs1.md) · [lang=th](project_preferred_language_is_constant_th.md) · [Fact vocab](project_fact_vocabulary_collision.md) · [96](project_ai96_template_catalog_reality.md) · [16](project_ai16_field_set_admin_configurable.md) · [125](project_ai125_oauth_long_lived_server_side.md) · [33 WS](project_ai33_websocket_is_required.md) · [F08](project_f08_fact_schema_versus_values.md) · [Stuck job](reference_stuck_ci_job_holds_resource_group.md)
- [FB subscribe](reference_fb_page_must_be_subscribed_to_app.md) · [FB diagnose](reference_fb_page_delivery_diagnosis_endpoint.md) · [ack+drop](reference_webhook_ack200_and_drop_looks_like_no_delivery.md) · [No staging](reference_ai_chat_has_no_staging_deployment.md) · [Procfile kills](reference_procfile_messaging_disables_chat_module.md) · [4 env keys](reference_ai_chat_local_env_keys_missing.md) · [No Kratos URL](reference_chatcore_missing_kratos_url_503.md)
- [Kratos mail](reference_local_kratos_mail_mailslurper.md) — OTP/verify เมล local อยู่ Mailslurper UI :4436 API :4437 (compose ป้ายสลับ) · curl ต้อง rtk proxy
- [kratos-ui local branch](reference_kratos_ui_local_needs_feature_branch.md) — อย่าสลับ local ไป develop ตรงๆ: signup พัง (DISABLE_CONSENT) + kratos.yml บน develop เก่า v1.3 · อ่าน develop ด้วย git archive
- [signup ข้าม Kratos](reference_kratos_ui_registration_bypasses_kratos_policy.md) — สมัครผ่าน admin CreateIdentity: รหัส "123" ผ่าน, ไม่เช็ค CSRF, OIDC ซ้ำไม่ link · โค้ดใหม่ทำโค้ดเก่าตาย, 5 ครั้งผิด flow ตาย
- [OTP dev→staging](reference_member_api_dev_otp_hits_staging_messaging.md) — member-api dev ยิง messaging ของ staging (.sellsuki ไม่ใช่ .sellsuki-dev) · ร้าน dev ได้ OTP 503 action_not_configured ทั้งที่ตั้งค่าครบ
- [Auth UX PAT-2730..34](project_auth_ux_card_cluster_pat2730.md) — การ์ด kratos-ui ห้าใบ + PO เคาะ: หน้าจอเป็นกลาง บอกวิธีเข้าเฉพาะในอีเมล (ไม่ทำ identifier-first)
- [OC2Plus MCP](project_oc2plus_mcp_assistant_idea.md) — OC-4625 live on dev 2026-09-28 · 23 tool อ่านอย่างเดียวใน backoffice-api /mcp · Hydra client dev เท่านั้น · prod ติด DPA · หน้า "เชื่อมต่อ AI" AC-C6
- [Oathkeeper/Hydra บน cluster](reference_oathkeeper_hydra_cluster_state.md) — rule เป็น CRD ไม่อยู่ใน repo · backoffice รับแค่ cookie · rag-core-mcp ใช้ Hydra introspection แล้ว · octoplus ไม่มี NetworkPolicy
- [rag-core MCP มีอยู่แล้ว](reference_rag_core_mcp_prior_art.md) — repo sellsuki-rag/rag-core (ไม่ใช่ poc ในเวิร์กสเปซ) · kimzey/PAT-2691 · switch_company, OAuth ผ่าน Claude/Gemini/Codex
- [MCP eval ผ่าน claude -p](reference_claude_code_mcp_headless_eval_traps.md) — อย่าใช้ config ชื่อ server ซ้ำระหว่างรัน (credential หาย) · รันทีละข้อ · ผู้ใช้หลายบริษัท model เรียก whoami ก่อนตามออกแบบ วัด tool หลัง whoami


## Moved from MEMORY.md (2026-11-02 compaction)
- [KB100 eval + RAG direction](project_kb100_eval_state_and_rag_direction.md) · [local kb_rag DB](reference_local_kb_rag_db_and_milvus.md) · [Drive MCP by ID](reference_google_drive_mcp_shared_files_by_id.md) · [poppler 25.03 Thai](reference_poppler_2503_breaks_thai_pdf_text.md) · [402 quota](reference_ai_agent_quota_exhausted_is_openrouter_402.md)
- [Staging = ns sellsuki](reference_ai_chat_staging_is_ns_sellsuki_and_how_to_release_there.md) · [Replay in pod](reference_staging_chat_core_replay_recipe_in_pod_wget.md) · [Inbound forward local](reference_chat_core_local_inbound_forward_for_live_tests.md) · [Connector 403](reference_connector_403_is_often_chat_core_token_mismatch.md)
- [Pane shadow DOM inputs](reference_ai_chat_console_pane_shadow_dom_inputs_need_js_setter.md) — set value via native setter, click inner button; pane…
- [Console local](reference_local_ai_chat_console_open_on_localhost_with_seed_identity.md) · [Console staging pane](reference_staging_ai_chat_console_drive_recipe.md) · [Console mock :5192](reference_ai_chat_admin_mock_preview_5192_no_login.md) · [Verifier preflight](reference_staging_verifier_preflight_tsh_and_pane_login.md) · [MR+Jira recipe](reference_ai_chat_mr_and_jira_landing_recipe_2026_10_25.md)
- [Agent Vault expiry](reference_ai_agent_staging_vault_token_expiry_crash_on_restart.md) · [Messaging Vault 403](reference_messaging_backend_staging_vault_token_403_makes_fb_webhook_500.md) · [503 = pg18 disk](reference_staging_chat_core_503_is_often_shared_postgres_pg18_disk_full.md)
- [Morning restarts = Keto](reference_staging_morning_boot_restarts_on_keto_are_expected.md) — 09:00 boot order, not a bug · [Probe in pod with nc](reference_probe_staging_routes_from_inside_the_pod_with_nc.md) — no port-forward in sandbox; lookup-self body holds the token
- [Webhook 404 = page unbound](reference_staging_fb_webhook_404_is_page_unbound_silently.md) — no log line; read fb_app_audit_log · becomes 200+metric…
- [Local API probe recipe](reference_local_ai_chat_api_probe_recipe_headers_provision_vault_denied.md) — Kratos login, provision w/ local-dev-token, ai-agent…
- [KB100 on staging](reference_kb100_on_staging_playground_and_grader_token.md) — in-page loop, retry 'unavailable', grader needs…
- [Playground fetch staging](reference_staging_kb_playground_fetch_from_console_pane.md) — raw score/retrieval_mode via pane fetch; playground score ≠…
- [Admin-fe testId → axe baseline](reference_admin_fe_testid_shifts_axe_baseline_and_turbo_loose_env.md) — new testId on ssk-* reds e2e a11y; turbo --env-mode=loose…
- [ssk-text color prop / e2e port / TTTT shard](reference_admin_fe_ssk_text_color_prop_unreachable_and_e2e_port.md) — shadow p owns colour; :5196 collides; starved shard → retry…
- [Admin-fe worktree core skew](reference_admin_fe_worktree_borrowed_node_modules_test_main_core.md) — borrowed node_modules test main's core; use --root…
- [Who sent / who did](reference_staging_ai_chat_who_sent_who_did_lookup.md) — PSID→name in db `chat_core`.chat_sessions · actor→name in…
- [FB staging test app](reference_staging_fb_app_is_a_test_app.md) · [Sellsuki-New review](reference_sellsuki_new_meta_app_state.md) · [Model = provider perm](project_model_change_is_provider_level.md)
- [Docs on AI-49](reference_monorepo_docs_live_on_ai49_branch.md) · [control-tower diverged](reference_control_tower_data_js_diverged_main_vs_ai49.md)

- [Local 2nd identity](reference_local_second_identity_operator_manager_recipe.md) — Operator via chat-core /operators (works), Manager via rps…
- [Local chat-core API drive](reference_local_chat_core_api_drive_recipe_and_consent_gap.md) — Kratos cookie via :5191, X-Service-Token, VL3 cleanup…

- [Local usage routes: deny only](reference_local_usage_routes_cannot_show_allow_cells.md) — no usage.read/billing.read in local rps; ai-agent…
- [BOLA local run](reference_bola_local_run_own_overmind_socket_and_internal_api_auth.md) — own overmind socket :8097, X-System-Token, local DB seed…
- [Restart one dead AI-stack process](reference_overmind_restart_dead_process_ai_mvp_socket.md) — `overmind restart -s .overmind-ai-mvp.sock <name>` only…
- [Messenger 24h window](reference_messenger_24h_window_blocks_reminders_and_followups.md) — messaging-backend blocks sends >24h; reminders/follow-ups…
- [Fact not stored: diagnose](reference_staging_fact_not_stored_diagnosis_chat_core.md) — no value recorded anywhere; psql recipe; enum exact…
- [Roadmap page](reference_ai_chat_roadmap_artifact.md) — artifact b203dc8a…, source docs/ai-chat-roadmap/index.html, refresh from the signed-in Jira tab
- [gemini-2.5-flash only](feedback_gemini_25_flash_is_the_kb_answer_model.md) — SUPERSEDED 12-02: retired upstream, prod on gpt-4o-mini
- [Never cut AI reply](feedback_never_cut_ai_reply_gates_observe_only.md) — business-rule gates log, prompt enforces (D-060)
- [Console v9 = mess, reset first](feedback_console_v9_frontend_is_a_mess_reset_before_more_screens.md) — no more screens until audit + IA + visual direction agreed with nunt
- [Console UX rules](feedback_console_ux_story_presets_icons_generic.md) — story/wizard for newcomers, presets not free text, icon+hover not labels, never one industry
- [QMS two plans → AI flaps](reference_qms_two_active_plans_flap_ai_quota_block.md) — AI-534: rag-core 503/"ระบบขัดข้อง" was ai-agent QUOTA_EXHAUSTED from an exhausted 2nd plan; check AI_DISABLED_BY_QUOTA first
- [KC prod readiness + 1 replica](project_knowledge_connector_prod_readiness_and_single_replica.md) — readiness 2–3.7s vs 1s probe → 502s; replica pinned 1; migration Job per tag
- [Playground ≠ live chat](reference_kb_playground_is_not_an_oracle_for_live_chat.md) — KBPreview skips the escalate gates, different retrieval; read decision_traces score instead
- [Pipeline venv imports main checkout](reference_data_pipeline_venv_imports_main_checkout_not_worktree.md) — ad-hoc python in a data-pipeline worktree needs PYTHONPATH=src; print __file__
- [PDF worker outside workspace](reference_pdf_extraction_worker_is_outside_workspace.md) — rag_knowledge_base_data_pipline (pdf_layout.py); .codex-worktrees data-pipeline is a different repo
- [Console shots via e2e mock](reference_console_screenshots_via_e2e_mock_harness.md) — no login needed; own E2E_PORT, unsandboxed, before = detach origin/main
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
- [Prod onboarding state 11-17](project_ai_chat_prod_onboarding_state_2026_11_17.md) — CCS prod v1.7.0, Owner chat perms granted by hand, re-grant CronJob suspended, AI-466 replaces OC2Plus route, trial-only plan defaults
- [Staging deploy: read the job, not the CI file](reference_frontend_staging_deploy_manual_gate_is_in_sre_template.md) — console `deploy_staging` is manual via the SRE template; prove the build by bundle name + last-modified
- [Console header → chat-core CORS](reference_console_new_request_header_needs_chat_core_cors.md) — AllowHeaders hard-coded; kit traceparent broke staging console 11-23; ship CORS first
- [Local console logout](reference_local_console_logout_needs_kratos_ui_main.md) — local kratos-ui-go old branch breaks it; use accounts.sellsuki.local/logout; replay with a session before claiming fixed
- [Console prod pipeline](reference_console_prod_unit_job_flaky_on_prod_runner.md) — fixed in v1.2.7 (1h45m); shared `test` lock blocks prod at night; deploy_production is MANUAL; verify on the site
- [Hot-lead sender = AI-399](reference_hot_lead_sender_exists_ai399_flag_off_everywhere.md) — sender+guard exist, flag off everywhere; notify UI route; per-workspace group filter undecided
- [ai-agent not in make dev](reference_ai_agent_not_in_make_dev_start_via_procfile_ai_mvp.md) — :8101 stays down until started alone from Procfile.ai-mvp on its own socket
- [Reply-path redesign 12-14](project_ai_chat_reply_path_redesign_decisions_2026_12_14.md) — nunt approved 6 decisions: bot stays on no-evidence, auto-return + chat moves + follow-up on by default; doc PROPOSAL, conflicts AI-446/AI-357
