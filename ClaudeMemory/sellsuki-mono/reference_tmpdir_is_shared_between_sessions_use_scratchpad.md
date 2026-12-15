---
name: tmpdir-is-shared-between-sessions-use-scratchpad
description: $TMPDIR (/tmp/claude-501) is the same folder for every Claude session on this machine; a script saved there can be overwritten by another session and then run by you. Keep scripts in the session scratchpad
metadata:
  node_type: memory
  type: reference
  originSessionId: fcf75888-a2b3-4fd7-a5cc-958ef25d4533
  modified: 2026-12-15T11:06:16.140Z
---

On 2026-12-15 an AI-574 session saved a root-commit script as `$TMPDIR/c.py` and ran it again later. Another session had meanwhile saved its own `c.py` there, so the second run executed that session's script and made an empty duplicate commit on the root branch (`3580a3174`). It was harmless only because its change was already committed.

**Why:** `$TMPDIR` resolves to `/tmp/claude-501` for every session, and short names (`c.py`, `m.json`, `b.go`) collide.

**How to apply:** save any script or data you will reuse in the session's own scratchpad folder, with the card id in the name. Use `$TMPDIR` only for files written and read inside one command. Related: [[commit-with-pathspec-shared-index-has-other-sessions-staged-work]].
