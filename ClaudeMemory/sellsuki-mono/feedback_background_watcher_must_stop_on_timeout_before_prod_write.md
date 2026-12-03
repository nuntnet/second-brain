---
name: feedback_background_watcher_must_stop_on_timeout_before_prod_write
description: "A background \"wait then do X on production\" script must exit non-zero when its wait loop times out; 2026-12-03 a watcher fell through after the build never ran and created a rag-core migration Job with a non-existent image"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c0bbaaf9-c856-4741-a704-2b0a7e55e366
  modified: 2026-12-03T17:23:19.747Z
---

2026-12-03 23:xx: a background script waited for rag-core v1.0.8 `build_image_production_amd` to succeed, with `for i in $(seq 1 60); do ...; case ... in "success manual"*) break;; esac; sleep 60; done`. The pipeline was stuck `waiting_for_resource` overnight, the loop ran out without `break`, and the script went straight on to `kubectl apply` the production migration Job with `rag-core-python:v1.0.8`. That image did not exist, so the pod sat in `ErrImagePull` and nothing migrated. Had the image been built in the morning, the Job would have run the migration unattended. It was deleted at 00:2x, and a read-only check confirmed alembic was unchanged.

**Why:** a timed-out wait looks the same as a satisfied one unless the script checks it. The production write after the loop then runs on a false premise.

**How to apply:**
- After every wait loop that guards a production write, re-test the condition and `exit 1` if it does not hold: `[ "$ok" = yes ] || { echo TIMEOUT; exit 1; }`.
- Never chain a production `apply`, `play` or tag after a wait in the same background command. Wait in one command, read the result, then act in the next.
- Related: [[reference_night_window_is_staging_th_only_production_runners_run]] (that night the rag-core tag pipeline's test jobs did not get runners).
