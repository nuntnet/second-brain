---
name: ccs2-pipeline-10-min-and-dev-has-no-space-go
description: CCS2 (provider-management-frontend) MR pipelines take ~10 min, deploy_staging on main is a manual job; the dev cluster has no space-go Deployment or gateway rule, so CCS2 plan/quota pages cannot work on dev
metadata:
  type: reference
---

Measured 2026-12-25: `frontend/sellsuki-provider-management-frontend` pipelines finish in about 10 minutes (I had estimated an hour). After a merge to `main`, `deploy_staging` is a manual job: play it with `glab api -X POST projects/<enc>/jobs/<id>/play`; check the served bundle name on ccs.staging.sellsuki.com changed.

The dev cluster (`sellsuki-dev`) has no space-go Deployment and no Oathkeeper rule for it, so every CCS2 page that calls space-go (plans, contracts, quota console) cannot be verified on dev: tier B for those cards runs on staging (D-989). QMS proto stubs on this machine: homebrew protoc is broken, agents generated with buf + local plugins instead of `make generate-grpc`.
