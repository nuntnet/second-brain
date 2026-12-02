---
name: index_projects_state
description: sub-index — project/state pointers moved out of MEMORY.md (2026-12-03)
metadata:
  type: reference
---

# Projects / state

- [BOLA email + wave 11-19](project_bola_invite_email_via_messaging_and_wave_2026_11_19.md) — email via messaging-backend as sellsuki.system:bola-service (BOLA-424); bugs 405-423 + 404/424/311 = one wave, one release
- [PO pack not on main](project_po_workflow_pack_not_on_main_2026_11_02.md) — /po-team only on AI-49 · PO pack = monorepo MR !52 (open, not merged) · engineering half has no MR
- [eval-skill pitfalls](reference_eval_skill_design_pitfalls_2026_10_12.md) — real tier-2 task, strip evidence from baselines, 429 kills agents
- [nunt-mode profile](project_nunt_mode_agent_profile.md) — /my-mode, eval REVISE · round 3 (tier 2) incomplete, rerun after spend limit
- [Tiers + Decision Inbox](project_workflow_tiers_and_inbox_2026_10_13.md) — AC tiers A/B/C + question queue
- [Inbox ids collide](reference_inbox_py_ids_collide_across_branches.md) — inbox.py is max+1 per branch; pin the coordinator's id via load/save
- [OC-4739 file-service backfill](project_oc4739_file_service_access_backfill.md) — staging 14,749 companies · AC8 left
- [Oc2plus SaaS OC-4763](project_oc2plus_saas_plan_epic_oc4763_decisions_2026_10_16.md) — PO quota/billing decisions 10-16
- [System testing direction](project_system_testing_direction_2026_10_11.md) — invariants suite, seed-scenario, ratchet
- [Mahanakhon decisions](project_mahanakhon_proposal_vs_roadmap_decisions_2026_10_14.md) — CRM owns active/tier, per company
- [Playbook/Goal/Lead/KB cards](project_playbook_goal_lead_kb_cards_2026_10_24.md) — AI-312..327 + PO verdicts
- [Wave 1 state 10-25](project_wave1_playbook_goal_lead_kb_state_2026_10_25.md) — 8 cards pushed, no MR/verifier
- [AI-318 depends on model](project_ai318_interest_gate_depends_on_the_model_2026_10_25.md) — gemini fails, gpt-4o-mini passes · D-038
- [AI chat dev order 10-27](reference_ai_chat_dev_order_reconcile_2026_10_27.md) — 5 waves · both sprint cleanups applied…
- [AI chat permission staging 10-27](project_ai_chat_staging_permission_state_2026_10_27.md) — Owner 3 generations · no usage/billing preset · switcher…
- [Settings redesign v9](project_ai_chat_settings_redesign_v9_approved_2026_10_31.md) — v9 approved 10-31 · AI-357..360 cut · D-095 open · resume…
- [chat-core not on prod](project_chat_core_not_deployed_to_production.md) — chat-core cards have no real prod step yet
- [Unscheduled sweeps AI-351](project_chat_core_unscheduled_sweeps_ai351.md) — 9 chat-core sweeps had no CronJob · rolling-summary added…
- [Messaging release path](reference_messaging_backend_release_path.md) — staging = manual job on main pipeline, prod = vX.Y.Z tag; staging tsh expires separately
- [Messaging chat flip 10-27](reference_messaging_chat_module_staging_flip_2026_10_27.md) — off by !80 09:59, back on by !82 16:46 (deploy 275941)…

- [Prod CCS = hotfix line](project_production_ccs_runs_hotfix_line_not_main.md) — OUTDATED 11-24: prod v1.8.0/v1.8.1 are cut from main · [Local tags go stale](reference_local_git_tags_go_stale_compare_remote_before_release.md) — diff vs ls-remote tag before a release
- [SukiSpace subscribe branch-only](project_sukispace_subscribe_only_on_integration_branch_2026_11_20.md) — SG "Done" but code only on feature/sukispace-integration; no BOLA/AI plans
- [CCS2 no mgmt-backend](project_ccs2_no_management_backend_cto_2026_11_26.md) — CTO 11-26: CCS2 pages call space-go provider routes only (SF-PFE-4)
- [AI cost page no margin](project_provider_ai_cost_page_usd_only_no_margin_2026_11_20.md) — CCS2 /ai/usage USD only; revenue/FX missing (AI-461, AI-202)

- [Workspace = store+BOLA+chat](project_workspace_is_multi_product_ccs2_support.md) — CCS2 needs CCS3's unified workspace view for provider-admin support; OC-4263 BOLA-only is outdated
- [Prod: no ai.usage.recorded topic](project_prod_missing_ai_usage_topic_qms_never_debited.md) — 11-27: publish fails before QMS debit, 285 records stuck in spool; knowledge-connector readiness flaps
- [Dashboard+usage need pipeline prod](project_ai_chat_dashboard_and_usage_need_data_pipeline_prod.md) — dashboard-api not on prod + deny-all; URL alone = 403 (AI-498)

- [AI chat GCP project](reference_ai_chat_google_cloud_project_drive_oauth.md) — ai-chatsystem-510115 via authuser=1; prod Picker key must be a production-scoped GitLab var; consent screen Testing

- [Release = tag content](reference_release_check_by_tag_content_not_ancestry.md) — prod tags hold cherry-picks; diff tag vs main per file, not merge-base
- [Prod verify via chrome-devtools](reference_prod_verify_via_chrome_devtools_test_chat.md) — nunt signs in; fetch chat-core from page; Test_Chat-only writes; prod limits
