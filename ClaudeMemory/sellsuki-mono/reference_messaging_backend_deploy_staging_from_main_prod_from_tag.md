---
name: reference_messaging_backend_deploy_staging_from_main_prod_from_tag
description: sellsuki-messaging-backend — develop pipeline = dev; main pipeline auto-runs tests → build → deploy_staging_th_arm; a vX.Y.Z tag pipeline auto-runs tests → build → deploy_production_amd (no manual gate — creating the tag IS the prod deploy)
metadata:
  node_type: memory
  type: reference
  originSessionId: 9cb19269-41f5-4776-b0bc-bce8abadf0ff
  modified: 2026-12-13T06:20:06.494Z
---

Observed 2026-12-13 on messaging (GitLab project 568):
- **main pipeline:** runs unit, integration and e2e tests on the staging-th ARM runner, then `build_image_staging_th_arm`, then `deploy_staging_th_arm`. No manual step.
- **tag pipeline (`v1.4.x`):** runs the `*_production_amd` tests, then `build_image_production_amd`, then `deploy_production_amd`. Also no manual step: v1.4.5's pipeline 69393 ran all five jobs in about 10 minutes.

**How to apply:** creating a tag is the production deploy. Create one only with nunt's explicit approval. Before tagging, check that `git log vPREV..origin/main` holds only what was approved. Tags go on main's merge commit.
