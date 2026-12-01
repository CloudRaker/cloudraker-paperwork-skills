---
name: paperwork-sessions
description: |
  Paperwork work sessions (named agents, files and a person on one timeline) on CloudRaker API v2. API v2 has no work session routes yet, so this skill says what to use instead. Use when the user asks for a Paperwork work session or a named Paperwork agent.
allowed-tools:
  - Bash(npx rakerun *)
---

# Work sessions

**API v2 has no work session routes yet.** There is no route to find a named Paperwork agent, to open a session, to stream it or to approve its actions. Do not try another API for it.

What to use instead:

- **An agent that works a job with a person:** a Run agent. It can ask a person, wait for an approval and keep a conversation. See [paperwork-agents](../paperwork-agents/SKILL.md).
- **One document task:** the Paperwork command. See [paperwork](../paperwork/SKILL.md).

## See also

- [paperwork-agents](../paperwork-agents/SKILL.md): document flows as Run agents
