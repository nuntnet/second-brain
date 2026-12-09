---
name: catalog-frontend-iframe-only-never-embedded
description: frontend/catalog-frontend (Vue 3 product-catalog UI) is iframe-only and no host repo in the workspace ever embedded it; CCS3 would be its first host
metadata:
  node_type: memory
  type: project
  originSessionId: 16ebeefb-5479-486c-ab69-6262acc7f9cf
  modified: 2026-12-09T07:25:02.995Z
---

`frontend/catalog-frontend` (MS-304/305, created 2024-07, last commit 2026-03-10) has no shell: routes `/catalog-list`, `/add-catalog`, `/edit-catalog`, needs `?ref_id=` from the parent and talks to it by `postMessage` (`pc.*` topics, parent replies `reply.pc.*`). Whitelist only allows `sellercenter.*.patona.online` and `crm.*.oc2.plus`.

Searched 2026-12-09 (git log -S/-G, all branches) in sellercenter-frontend, oc2plus backoffice, CCS3 (sellsuki-company-management-frontend), provider/system mgmt, pis-frontend: no commit ever added or removed an embed of it. Those hosts embed PIS (pis-frontend), not catalog-frontend. nunt's reading (not disproven): built for iframe, never wired into a UI. An older host outside the workspace (legacy patona sellercenter) is not ruled out.

**Why:** the user could not find where it renders; the answer is "nowhere in this workspace".
**How to apply:** don't hunt for a removed embed again. If asked to put it in CCS3, it is a first-time host: needs CCS3 origin in `VITE_APP_WHITE_LIST_URL`, a page copying the PIS embed in `Product.svelte`, parent handlers for `pc.*`, and a check that `/pc` (PC_API_URL) points at the current catalog-service (unverified).
