---
name: tmpdir-differs-between-sandboxed-and-unsandboxed-commands
description: $TMPDIR points to a different folder when a Bash command runs with dangerouslyDisableSandbox; a file saved in one is missing in the other. On 2026-12-22 this committed a 4-row INBOX.md.
metadata:
  node_type: memory
  type: reference
  originSessionId: ce728c58-5ecc-44e7-9e4f-9ab68d5393d4
  modified: 2026-12-22T12:18:28.004Z
---

A sandboxed Bash command gets its own `$TMPDIR`; the same command run with `dangerouslyDisableSandbox: true` gets `/var/folders/.../T/`. A file written in one call is not there in the other.

**Why:** on 2026-12-22 the base copy of `docs/decisions/INBOX.md` was saved sandboxed, then `cp $TMPDIR/inbox.head` failed unsandboxed. The script had no `set -e`, so it built and committed an inbox with only the 4 appended rows (9a4597b23, restored by d6e9df025).

**How to apply:** pass files between calls through the session scratchpad (absolute path), never `$TMPDIR`. Before a plumbing commit (`commit-tree` / `update-ref`), check the numstat of the new commit is the exact line count expected and only then move the ref. Related: [[commit-only-my-lines-of-a-shared-dirty-file-via-update-index]], [[tmpdir-is-shared-between-sessions-use-scratchpad]].
