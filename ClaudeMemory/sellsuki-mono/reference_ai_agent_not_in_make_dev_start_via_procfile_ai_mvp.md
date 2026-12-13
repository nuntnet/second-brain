---
name: reference-ai-agent-not-in-make-dev-start-via-procfile-ai-mvp
description: ai-agent (:8101) is NOT in `make dev`; start it alone with Procfile.ai-mvp on its own overmind socket, after a reboot port 8101 stays down until you do
metadata:
  type: reference
---

`make dev` (main Procfile) starts chat-core and ~40 others but not sellsuki-ai-agent. It lives only in `Procfile.ai-mvp`. After a reboot, or when overmind is not running, port 8101 never comes up however long you wait (12-13: 200 s wait after a checkout swap, nothing).

Start just it: `rm -f .overmind-ai-agent.sock; overmind start -f Procfile.ai-mvp -l ai-agent -s .overmind-ai-agent.sock -N -D`. Up in ~25 s, and it builds whatever the ai-agent checkout is on (detach to a branch sha first to test a branch). Status: `overmind status -s .overmind-ai-agent.sock`.

Check the port with unsandboxed Bash; the sandbox hides it. See [[reference-overmind-restart-dead-process-ai-mvp-socket]].
