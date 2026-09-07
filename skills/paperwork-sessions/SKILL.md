---
name: paperwork-sessions
description: |
  Open, stream and steer CloudRaker work sessions from the Paperwork CLI — a named paperwork agent works a job on a shared timeline, proposes actions, and waits for a human approval before anything leaves the organization. Use when a document job needs an agent, files and a person in the loop rather than a single verb call.
allowed-tools:
  - Bash(paperwork *)
---

# paperwork work sessions

A work session (`ws_…`) is the unit of work: one durable timeline that humans and named paperwork agents share, with the job's files, its spaces, its artifacts and its approvals hanging off it. Agents are participants on it, not endpoints you call — and nothing an agent proposes that leaves your organization happens until a person approves it.

Sessions are long-lived, so there is **no `--wait` here**. Fire the call, then poll or stream. Path parameters go in `--id` / `--artifact-id` / `--approval-id`, never inside `--json`.

## Find an agent

```bash
paperwork paperwork-agents list-paperwork-agents --limit 25
```

Five fields come back: `id`, `handle`, `name`, `role`, `harness`. The **handle** (`mike`) is what you mention to wake it; the `agt_…` **id** is accepted everywhere the handle is. Instructions, tools, spaces and network policy stay private to the organization — a directory listing is not a configuration export.

Only **published** agents appear, and only published agents can run: a session pins the published version id at open, so an unpublished or archived agent is a `404`.

## Open one

Two doors onto the same session.

```bash
# Full door: several agents, your own spaces and working set
paperwork work-sessions create-work-session --json '{
  "title": "Acme MSA review",
  "description": "Review the attached MSA against our playbook and draft a redline memo.",
  "agents": ["mike"],
  "spaceIds": ["spc_…"],
  "fileIds": ["file_…"],
  "webhookUrl": "https://example.com/hooks/cloudraker",
  "apiVisible": false
}'

# One-call door: one agent, opened and already working when the response returns
paperwork paperwork-agents start-paperwork-agent-session --handle mike --json '{
  "description": "Review the attached MSA and draft a redline memo.",
  "fileIds": ["file_…"]
}'
```

**Access is per key.** Your API key sees only the sessions it opened — another key of the same organization gets `404` on every route here — unless you set `apiVisible: true` at open, which opens it to every key in the organization.

One space per job, as everywhere else: `spaceIds[0]` is where the turns run and where artifacts land, and `fileIds` is the working set every turn is scoped to, so you never re-send the files. Omit `spaceIds` and the session lives in your organization's hidden API workspace. Opening a session **invites** an agent; a mention is what **wakes** one — which is exactly what the one-call door does for you (its response carries `startedTurnIds`).

## Watch it

```bash
paperwork work-sessions stream-work-session --id ws_… --format jsonl
```

The CLI prints each event's payload, one JSON object per line — enough to follow a session, but the SSE **event name** is dropped. To branch on the type, curl the stream yourself:

```bash
curl -N -H "authorization: Bearer $PAPERWORK_TOKEN" \
  "https://api.cloudraker.com/v1/work-sessions/ws_…/stream?afterSeq=0"
```

Ten event types, the same ten your webhook receives:

- `entry` — a durable timeline entry. The SSE `id:` is the entry's `seq`.
- `turn.started` / `turn.finished` / `turn.failed` — an agent began, ended or failed a piece of work.
- `approval.requested` / `approval.decided` — an action needs a person, or got one.
- `artifact.created` / `artifact.committed` — a document was produced, or filed into a space.
- `work_session.waiting` / `work_session.done` — the session needs you, or it has settled.

Plus a `ping` keep-alive every 15s. **Reconnect cursor:** streams end after five minutes (and shortly after the session settles); resume with `?afterSeq=<last seq>` or the `Last-Event-ID` header — both take the entry `seq`, which is gapless and monotonic.

Poll instead when a stream is awkward:

```bash
while :; do
  S=$(paperwork work-sessions get-work-session --id ws_… --format json | jq -r .data.status)
  case "$S" in open|working) sleep 10 ;; *) break ;; esac
done
echo "$S"   # waiting → a person is needed; done → it settled
paperwork work-sessions list-work-session-entries --id ws_… --after-seq 0
```

Statuses: `open`, `working`, `waiting`, `done`, `archived`. `waiting` means a person is needed — read `counts.approvalsPending` / `counts.tasksPending` and stop spinning. Page the timeline with `--after-seq`; `nextAfterSeq` is `null` at the end. Entries are redacted on the way out: a tool row keeps its name and loses its arguments and its result, and no signed URL ever appears — read bytes through `paperwork files download --id <fileId>`.

## Talk to it

```bash
paperwork work-sessions append-work-session-entry --id ws_… --json '{
  "text": "Use the 2026 template, and flag any indemnity cap above $1M.",
  "mentions": ["mike"],
  "fileIds": ["file_…"]
}'
```

`startedTurnIds` names the turns this message began — a mention of an agent that is **already working** steers its live turn instead and is not listed. `unresolvedMentions` lists handles that resolved to no published agent; they start nothing and are never an error. Files in `fileIds` join the session's working set for good.

Turns start before the message is written, so a `turn_started` entry holds a **lower** `seq` than the message that caused it; the message names the turns it started. Do not put the handle at the start of `text` — a leading `@` makes the CLI read the value as a file path; the mention belongs in `mentions`.

## Unblock it

```bash
paperwork work-sessions decide-work-session-approval --id ws_… --approval-id apr_… \
  --json '{"decision": "approve"}'

paperwork work-sessions decide-work-session-approval --id ws_… --approval-id apr_… \
  --json '{"decision": "reject", "note": "Wrong counterparty entity."}'
```

The platform runs the approved action; the agent never holds the credential. A **rejection requires a `note`** (`422 note_required`) — the agent reads it and takes another route. Edit before approving with `editedParams`, except on an **egress** approval: that releases a credentialed request the agent already formed, so its parameters cannot be changed (`422 egress_not_editable`) and only an approver the agent version names may decide it (`403 not_an_approver`). Deciding one twice is a conflict, and a `503 approval_owner_unavailable` means ownership could not be resolved — the call fails closed on purpose; retry it.

## Collect the output

```bash
paperwork work-sessions list-work-session-artifacts --id ws_… --limit 50
paperwork work-sessions compose-work-session-artifact --id ws_… --artifact-id art_… \
  --json '{"configId": "cfg_…"}'
```

Artifacts come oldest first; page with `--after <last id>` until `nextCursor` is `null`. An artifact is `draft` until it is committed into a space. Fetch bytes by file id (`paperwork files download --id <fileId>`) — never by pasting content back into the session.

`compose-work-session-artifact` renders a `text/markdown` artifact into a PDF and files it back onto the session beside its source. `configId` picks one of your [compose](../paperwork-compose/SKILL.md) templates, which receives the markdown as `body.typ`; without it you get the platform's plain A4 layout. Any other mime answers `422 artifact_not_markdown`.

## Webhooks

Set `webhookUrl` at open for this session alone, or subscribe a saved endpoint (`paperwork webhooks create-webhook-endpoint`) to any of the ten types above — the stream and the webhook speak one vocabulary, so one handler serves both. Every delivery carries `x-rk1-signature`, verified against the published JWKS (`paperwork webhooks webhook-jwks`); **dedupe on `eventId`**, which is derived rather than random, so a redelivery repeats it. Delivery is at-least-once: six attempts, at least ten seconds apart, then the dead-letter queue. Full contract: [Work sessions](https://docs.cloudraker.com/capabilities/work-sessions).

## See also

- [paperwork-agents](../paperwork-agents/SKILL.md) — the `agr_` agent-run surface and HMAC automations
- [paperwork-webhooks](../paperwork-webhooks/SKILL.md) — endpoint management, ES256 verification, delivery debugging
- [paperwork-spaces](../paperwork-spaces/SKILL.md) — the space a session runs its turns in
