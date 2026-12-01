---
name: reference-local-seed-dev-account-nuntnet
description: "nunt's local seed-dev (DEV_USER_ID) account is nuntnet@gmail.com, Kratos id 28c87280-dbf5-4469-9555-2eb9acb6977c; how to re-check it via Keto"
metadata:
  node_type: memory
  type: reference
  originSessionId: 58c6eca6-d6eb-446b-bf6a-a91ba8b63329
  modified: 2026-12-01T15:44:21.716Z
---

The local `seed-dev` account (`DEV_USER_ID`) is **nuntnet@gmail.com**, with Kratos id `28c87280-dbf5-4469-9555-2eb9acb6977c`. This was checked on 2026-12-01. It is the only identity that holds all three of these:
- the system roles CCS1 checks (`sellsuki.role:1248` and `1309` on `sellsuki.system:`)
- the Owner role on the `sellsuki` provider (`sellsuki.role:9`)

nuntawit@sellsuki.com (`317c3e2a…`) has the Owner role on `sellsuki` but lacks the newer system roles. If you sign in with it, CCS1's Settings tab shows "การเข้าใช้งานถูกจำกัด".

**How to re-check:** both commands need the sandbox off.
- List identities: `curl -s http://localhost:4434/admin/identities`
- List role holders: `curl -G localhost:4466/relation-tuples --data-urlencode namespace=roles --data-urlencode 'relation=sellsuki.system:'`

**How to apply:** use this account for local login verification and for `DEV_USER_ID` in bypass mode. Related: [[feedback-check-read-only-env-facts-yourself-user-does-not-know]].
