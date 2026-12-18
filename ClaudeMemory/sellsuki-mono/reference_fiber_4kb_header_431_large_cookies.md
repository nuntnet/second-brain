---
name: reference-fiber-4kb-header-431-large-cookies
description: "Go/Fiber services on the default 4 KB ReadBufferSize answer 431 to browsers with many sellsuki.com cookies — the UI shows it as \"no permission\" / missing text, not as 431"
metadata:
  node_type: memory
  type: reference
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-18T06:09:35.477Z
---

Fiber's default `ReadBufferSize` (4096) refuses the cookie header nunt's browser sends to `api.staging-th.sellsuki.com`; the service answers 431 before any handler runs.
Seen so far: CCS (PAT-2578, 16 KB), pis-api (!326, 2026-12-18 — PIS showed "คุณไม่มีสิทธิ์ใช้งานในหน้านี้"), i18n-management (!181, 2026-12-18 — CCS1 loaded with no translations).

**How to apply:** when a page in nunt's browser says "no permission" or loses text but curl works, check the network tab for 431 first. Reproduce with `curl -H "Cookie: j=$(python3 -c 'print("x"*6000)')" <url>`. Fix = `ReadBufferSize: 16*1024` via a `newFiberConfig()` + a real-listener test (8 KB→200, 20 KB→431), proved red at 4 KB. Other Fiber services likely still on 4 KB.
