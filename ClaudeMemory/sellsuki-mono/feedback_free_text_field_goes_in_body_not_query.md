---
name: free-text-field-goes-in-body-not-query
description: "A free-text input (reason, note) designed as a query parameter costs a server-wide buffer change and leaks into access logs; pick a request body when briefing an agent"
metadata:
  node_type: memory
  type: feedback
  originSessionId: bd4060ab-1b4e-4e70-9764-0fc2f149fa5f
  modified: 2026-12-28T01:18:51.446Z
---

On 2026-12-28 (OC-5028 row 13) I briefed a developer agent to send the Revoke `reason` (500 characters) as a query parameter of `DELETE /providers/{code}/assign-plans`, "like the route's other parameters". The agent then found, by tests on the real server:

- 500 Thai characters are about 4.5 KB of URL, over fiber's 4 KB read buffer (431), so space-go's `ReadBufferSize` had to go to 16 KB for the whole server (see [[fiber-4kb-header-431-large-cookies]]);
- the request log and the tracer recorded the URL, so the value had to be stripped before both;
- a gateway access log in front of the service still sees it (left as D-1081).

**Why:** consistency with existing parameters looked cheap and was not; this is my own design mistake, not something nunt said.

**How to apply:** when a card adds free text typed by staff or customers, decide the transport before the brief: request body (or a POST action route when the verb is DELETE). Query parameters are for ids, enums and paging only.
