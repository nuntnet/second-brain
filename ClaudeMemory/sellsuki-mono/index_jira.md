---
name: index_jira
description: sub-index — Jira MCP quirks, boards, sprint ids (moved out of MEMORY.md 2026-12-03)
metadata:
  type: reference
---

# Jira

- [Sprint ids + agile ops](reference_jira_sprint_ids_not_contiguous.md) — ids global across boards; f9f106ba connector `manageJiraSprint`/`listJiraBoardSprints` replaces the browser; AI S25–27 = 3307–3309
- [Sweep via files](reference_jira_board_sweep_via_saved_results.md) · [BOLA](reference_bola_jira_project.md) · [OC2Plus](reference_oc2plus_jira_project.md) · [Patona](reference_pat_jira_project.md) · [Sprint ids](reference_jira_sprint_ids_not_contiguous.md) · [PAT sprints](reference_pat_board_sprints.md) · [PAT epics](project_pat_epic_links_unwired.md) · [Crosses sessions](reference_jira_mcp_crosses_responses_between_sessions.md) · [Quirks](reference_jira_mcp_search_quirks.md) · [ADF Thai](reference_jira_editissue_adf_breakage.md) · [No fallback](reference_no_local_jira_fallback.md) · [403 writes](reference_jira_mcp_writes_403_midsession.md) · [BOLA no In Review](reference_bola_jira_has_no_in_review_status_and_auto_mode_denies_merge.md)

- [Thai Jira edits drift](reference_jira_bulk_thai_edits_drift_use_ascii_escaped_json.md) — re-typed text changes words; paste ASCII-escaped JSON, diff Jira vs file after
- [editJiraIssue fields rejected](reference_jira_mcp_editissue_fields_rejected_as_string.md) — schema-less tool rejects `fields`; the d4aa0ce4 connector's editJiraIssue works for descriptions
- [Meta app prod state 11-14](project_meta_app_sellsuki_a_prod_state_2026_11_14.md) — feed now Subscribed (seen 11-23, Page object), webhook v27 vs Graph v25, login config 3 perms, all Standard access

- [Docker reset → rebuild infra](reference_docker_reset_rebuild_local_infra.md) — images+named volumes gone, data/ survives; postgis apt archive, minio withdrawn→chainguard, rag-core volume, file-service ff
- [Duplicate local chat-core + Procfile reload](reference_local_duplicate_overmind_chat_core_and_procfile_reload.md) — stray .overmind-chat-core.sock eats the queue; restart never rereads Procfile → ai-mvp-restart.sh
- [overmind start -D ≠ one process](reference_overmind_start_d_does_not_start_one_process_use_restart.md) — after stop, only `overmind restart <name> -s <sock>` brings it back; rule file is wrong here

- [Console CSS: lint vs ratchet](reference_console_new_css_lint_vs_reset_ratchet.md) — new CSS can use neither --ssk-spacing-N nor --spacing-*; Tailwind layout; no info alert, strings ≤120
- [KB review POW via rehearsal](reference_console_kb_review_unavailable_in_mock_use_rehearsal.md) — review port UNAVAILABLE in mock; ?kb-range-review-rehearsal on e2e dev server

- [Vite stale proxy after checkout](reference_vite_stale_proxy_after_checkout_switch.md) — CCS2 "Something went wrong" = Vite kept old /ccs-api→:8092 proxy, no X-User-Id → 401; overmind restart web-provider

- [Codex dir has clones](reference_codex_worktrees_dir_holds_standalone_clones.md) — ~/.codex/worktrees mixes worktrees + standalone clones; check every branch of a clone before rm
