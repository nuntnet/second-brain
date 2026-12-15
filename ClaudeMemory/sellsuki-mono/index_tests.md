# Tests — sub-index

Test-tooling traps and recipes (moved out of MEMORY.md on 2026-11-02 to keep the index under its read limit). Open each file before relying on it.

- [slog.Init once](reference_slog_init_once_silences_the_test_binary.md) · [ssk user-detail](reference_ssk_widget_user_detail_height_is_a_string.md) · [Robot CI no target](reference_sukispace_robot_ci_has_no_target_service.md) · [Robot var case](reference_robot_variables_are_case_insensitive_loop_var_overwrites_suite_var.md) · [BOLA PG tests](reference_bola_postgres_tests_need_disposable_container_and_two_dsn_forms.md)
- [Uncollected](reference_green_count_hides_uncollected_suite.md) · [Sentry dual](reference_sentry_dual_hub_on_version_skew.md) · [Stub loose](reference_test_stub_more_permissive_than_service.md) · [testify](reference_testify_permissive_default_wins.md) · [Timing](reference_timing_dependent_concurrency_tests.md) · [Turbo](reference_turbo_cache_crosssession_false_green.md) · [Lit SSR](reference_lit_react_node_condition_hollows_tests.md) · [DS testId](reference_ds_testid_is_a_property.md) · [FE vitest = node@20](reference_node25_localstorage_jsdom_conflict.md)
- [AssertNotCalled arg count](reference_testify_assert_not_called_wrong_arg_count_always_passes.md) — wrong number of args = always passes; recheck after a mock signature change
- [Mock panic kills binary](reference_testify_mock_panic_in_fiber_handler_kills_test_binary.md) — unmatched mock call in fiber handler → no FAIL/ok; rerun…
- [ai-agent persona budget](reference_ai_agent_platform_prompt_fills_persona_budget.md) — platform prompt fills gpt-4o-mini persona layer; new rule →…
- [chat-core DB tests -p 1](reference_chat_core_db_tests_need_p1.md) — parallel run → "File exists" on TRUNCATE
- [Scenario harness](reference_real_conversation_scenario_harness_lead_goal_step_2026_10_24.md) — turn-by-turn customer chat on local
- [KB table sample](reference_rag_core_structured_table_sample_staging_empty_generate_from_rag_core_code.md) — staging 0 tables 10-29; generate pages with rag-core's own…
- [Prompt A/B via /llm](reference_ai_agent_prompt_ab_via_fake_llm_dump_and_llm_route.md) — fakeLLM dump + replay; history must end with current bubble
- [Console vitest traps](reference_console_vitest_maxworkers_and_eslint_in_tests.md) — --maxWorkers needs --minWorkers=1; eslint config only via CLI child process; guard counts matches
- [Text grader: unseen opposite replies](feedback_text_grader_needs_unseen_opposite_replies.md) — own gold passing proves nothing; dotted times, split negation, short terms in longer words
- [TestErasure flaky](reference_chat_core_testerasure_flaky_clock_file_id.md) — chat-core fixture file id from the clock collides ~1/100; rerun alone, not your change
