---
name: paperwork-agents
description: |
  Document agents and automations for CloudRaker Paperwork on API v2. API v2 has no Paperwork agent routes yet: a document flow with steps and people runs as a CloudRaker Run agent that uses the Paperwork commands. Use when a document flow needs steps, approvals or a person in the loop.
allowed-tools:
  - Bash(npx rakerun *)
---

# Document agents

**API v2 has no Paperwork agent routes yet.** There is no route to list, start or steer a Paperwork agent, its human tasks or its automations. Do not try another API for it.

Build the flow as a **Run agent** instead. A Run agent is a folder with an `AGENTS.md` and an `agent.yml` in a Run project. A push deploys it as an HTTPS endpoint. It can use the Paperwork capabilities for its documents, ask a person and wait for an approval.

1. Install the rakerun skills: `npx rakerun skills add developer` (the person writes code) or `npx rakerun skills add business`.
2. Follow the Run skills to create the project, write the agent and deploy it.
3. Start a run: `npx rakerun run start <agent> --input "<a realistic example>" --stream`.

API v2 also starts a deployed Run agent: `POST /v2/agents/{path}` creates a job with the `agents` scope. The result of the run is in `output.result` of the job.

## For one document task

If the flow is one task, for example "extract the lines of each invoice", an agent is not necessary. Run the Paperwork command. See [paperwork](../paperwork/SKILL.md).

## See also

- [paperwork-sessions](../paperwork-sessions/SKILL.md): work sessions, also not on API v2
- [paperwork-runs](../paperwork-runs/SKILL.md): read and cancel jobs
