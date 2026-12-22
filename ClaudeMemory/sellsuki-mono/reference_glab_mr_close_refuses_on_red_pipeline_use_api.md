---
name: reference_glab_mr_close_refuses_on_red_pipeline_use_api
description: "glab 1.91 `glab mr close <iid>` fails with 'requires a passing pipeline before merging' when the MR's pipeline is red, and leaves the MR open; close with the API (PUT merge_requests/<iid> state_event=close) and read the state back"
metadata:
  type: reference
---

Seen 2026-12-22 on backoffice FE !652 (pipeline failed, `ci_must_pass`). The check is in glab, not GitLab. With rtk the error text was hidden, so the close looked done.

`glab api --method PUT "projects/<enc>/merge_requests/<iid>" -f state_event=close`, then GET the MR and check `state` is `closed`. See [[reference_glab_api_host_follows_cwd]].
