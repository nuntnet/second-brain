---
name: reference_auto_fix_monitor_github_only_not_gitlab
description: The desktop app's Auto-fix (ccd_pr set_monitor) refuses GitLab MRs; never offer it for repos on gitlab.sellsuki.com
metadata:
  type: reference
---

`mcp__ccd_pr__set_monitor` with `auto_fix: true` answers "set_monitor turns it on only with GitHub pull requests" (tried on two GitLab MRs, 2026-12-24). Every repo in this workspace is on gitlab.sellsuki.com, so do not offer Auto-fix there, even though `bind_pr` and `get_status` work on GitLab MRs.

Instead: one read of the pipeline and the review-bot note when its answer is next needed. Both MR pipelines and bot reviews were done about 10 minutes after opening. Related: [[feedback_read_review_bot_before_merging]].
