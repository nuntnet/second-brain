---
name: rps-listroles-order-has-no-tiebreaker
description: rps ListRoles sorts by created_at only, so paging while writing can silently skip a role; a role migration must check that it saw every role
metadata:
  type: reference
---

rps `ListRoles` sorts by `created_at` with no second key. Roles seeded at the same instant can trade pages between two calls, and writing to one is enough to move it. A "list a page, migrate it, next page" loop can then skip a role and still be recorded as done. Comparing `seen >= total` is not enough either: a role deleted mid-scan lowers the total and hides the miss.

**How to apply:** count distinct ids, require the total to stay the same on every page and to equal that count, otherwise scan again and finally return an error. CCS migration 0039 (AI-587) has the pattern. Older CCS role migrations were not checked for this. Found by reading and with a fake rps, 2026-12-15; not observed on a real environment. Related: [[chat-manage-always-includes-read-ai587]]
