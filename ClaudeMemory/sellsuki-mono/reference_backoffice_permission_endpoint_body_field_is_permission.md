---
name: backoffice-permission-endpoint-body-field-is-permission
description: OC2Plus backoffice POST /company/{id}/permission takes {"permission":[...]}; rps "permission invalid" means an EMPTY permission string, not an unknown key
metadata:
  type: reference
---
`POST /backoffice/v1/company/{id}/permission` body is `{"permission": ["oc2plus.x.y"]}` (singular). Sending `permissions` makes every item empty, and rps answers gRPC InvalidArgument **"permission invalid"** — which rps raises only for `permission == ""` (`role_and_permission_service_server.go`), not for a key missing from `permission_lists`.

On OC-4583 this sent the session chasing a "missing rps migration" that was in fact applied. Check the body shape first.
