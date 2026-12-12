---
name: feedback_fiber_middleware_never_write_captured_config
description: "A Fiber middleware constructor's config is shared by every request; writing a per-request value into it (cfg.X = …) leaks between concurrent requests — review agent-written middleware for this and test with -race"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-12T16:01:08.798Z
---

2026-12-12, AI-461 D-592: a developer agent added `OptionalForRequestProvider` to ai-agent's `provideradmin`. Inside the
returned handler it did `cfg.ProviderCode = providerCode` — `cfg` is the constructor's parameter, captured once and
shared by all requests. A concurrency test measured 1 of 200 requests checked at another request's provider (a
permission held at provider A unlocked money for a caller naming B) plus DATA RACE. The agent's 7 tests were all
sequential, so all were green.

**Why:** an authorization check that reads shared mutable state is a tenancy leak that no single-request test can see.
**How to apply:** when reviewing any middleware/handler factory (Go closures returning `fiber.Handler`, HTTP
handlers built from a config struct), grep the returned func for assignments to captured variables; per-request values
must be locals. For any permission/tenancy gate, add one concurrent test with mixed tenants and run it with `-race`.
Related: [[reference_ai_agent_provider_param_is_llm_vendor_not_ccs_provider]].
