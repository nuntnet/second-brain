---
name: reference_messaging_backend_deploy_staging_from_main_prod_from_tag
description: sellsuki-messaging-backend — develop pipeline = dev; main pipeline auto-runs tests → build, deploy_staging_th_arm is MANUAL; a vX.Y.Z tag pipeline auto-runs tests → build; deploy_production_amd is MANUAL (play it after approval)
metadata:
  node_type: memory
  type: reference
  originSessionId: 9cb19269-41f5-4776-b0bc-bce8abadf0ff
  modified: 2026-12-13T06:20:06.494Z
---

Observed 2026-12-13 on messaging (GitLab project 568):
- **main pipeline:** runs unit, integration and e2e tests on the staging-th ARM runner, then `build_image_staging_th_arm`. `deploy_staging_th_arm` is **manual** too (72909, job 309393). Staging is covered by the standing approval.
- **tag pipeline (`v1.4.x`):** runs the `*_production_amd` tests and `build_image_production_amd` on their own (about 10 min). `deploy_production_amd` is a **manual** job, started with `POST jobs/<id>/play` (v1.4.6: pipeline 72916, job 309429). Corrected 2026-12-13: I first thought it ran automatically.

**How to apply:** creating a tag only builds the image. Playing the deploy job is the production action, and needs nunt's explicit approval. Before tagging, check that `git log vPREV..origin/main` holds only what was approved. Tags go on main's merge commit.
