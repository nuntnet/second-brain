---
name: testify-assert-not-called-wrong-arg-count-always-passes
description: "testify AssertNotCalled with fewer or more args than the real call PASSES even when the method was called; changing a mock's signature silently hollows every such assertion"
metadata:
  type: reference
---

`m.AssertNotCalled(t, "F", mock.Anything)` passes when `F` was called with two arguments: the argument lists differ,
so testify counts it as "not this call". Run and confirmed on testify v1.9.0, 2026-12-15 (OC-4977, backoffice-api).

Two ways it bites:
- A loop over several method names with one fixed argument count. The "view-only staff cannot write" test checked four
  writes with 3 `mock.Anything`; two of those methods take 4 arguments, so they were never checked.
- Adding a parameter to a repository method. `.On(...)` with the old count panics loudly, but `AssertNotCalled` with the
  old count keeps passing.

**How to apply:** after changing a mocked signature, grep `AssertNotCalled(t, "<Method>"` and fix the count. For "nothing
was written", loop over `m.Calls` and compare `c.Method` by name; it does not depend on the argument count.
Related: [[testify-permissive-default-wins]].
