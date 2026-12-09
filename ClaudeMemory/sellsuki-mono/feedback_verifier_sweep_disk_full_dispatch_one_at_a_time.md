---
name: verifier-sweep-one-agent-disk-full
description: "2026-12-09 two parallel verifier agents filled the disk (ENOSPC, 206 MB free) and both returned NOT-RUN; dispatch one at a time and keep scratch small"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0c8374ae-1d21-4979-a23d-54475cb23f8e
  modified: 2026-12-09T13:52:04.451Z
---

When nunt asked to close all In Review cards, none had a "Card verdict" line in its ledger (36 had no ledger), so I did not mass-move to Done; nunt chose "Verifier first". Two verifier agents run in parallel (Go build cache + `git archive` of whole tags in the scratchpad) filled the disk; Bash then refused to start and every card came back NOT-RUN.

**Why:** disk was already ~411/460 GB used; agents' go cache + tag extracts tipped it. The auto-mode classifier also denied `rm -rf` of the scratch dirs (do not route around it; hand the one-line command to nunt).
**How to apply:** run `df -h /System/Volumes/Data` before a sweep, dispatch ONE verifier at a time, tell it to use `git show <tag>:path` instead of archives, GOCACHE under $TMPDIR deleted at the end, stop if <10 GB free. Eligibility list of 85 cards with code inside prod tags (chat-core v1.3.12, ai-agent v1.3.6, console v1.2.10) was computed by merge-base on commit-message grep; cards whose code is in rps/rag-core/CCS/messaging need a separate check. Related: [[feedback-verifier-closes-cards-review-pack-for-humans]].
