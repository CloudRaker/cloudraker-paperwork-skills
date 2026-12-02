---
name: paperwork-redline
description: |
  Edit a .docx with tracked changes on CloudRaker API v2 (`/v2/redline`): replace, delete and insert text, accept or reject tracked changes, read and answer Word comments, and export the document. The rakerun CLI has no redline command yet. Use for contract markup and any Word tracked-changes or comment work.
allowed-tools:
  - Bash(npx rakerun *)
---

# Redline

API v2 has redline sessions for Word documents (`/v2/redline`). Only `.docx` works.

**The `rakerun` CLI has no redline command yet.** Code calls the routes with an API key that has the `redline` scope. The person creates the key on the API keys page of the Dashboard (`npx rakerun token list` prints the link). The code reads the key from its own secret store. Never put the key in the chat or in the repository.

The host is `https://<org>.cloudraker.run`. Send the key as `Authorization: Bearer <key>`.

## The session flow

1. **Open a session** from an https URL of the `.docx`. A stored file id does not work here.

   `POST /v2/redline` with `{"file": {"url": "https://example.com/msa.docx"}, "filename": "msa.docx", "ttl": 86400}`. `ttl` is 60 to 604800 seconds. The answer has the session `id` (`rdl_...`), the `revision` and a `summary` (`paragraphCount`, `comments`, `trackedChanges`).

2. **Read the text** by block: `GET /v2/redline/{id}/content?view=accepted`. `view` is `accepted`, `current` or `baseline`. Each block is `{blockId, text}`. Save it to a local file and read only the blocks that you need.

3. **Edit**: `POST /v2/redline/{id}/edits` with one edit:

   | `op`             | Fields                                                                      |
   | ---------------- | --------------------------------------------------------------------------- |
   | `replace`        | `anchorText`, `replacement`, and `occurrence` (1-based) or `all`            |
   | `deleteText`     | `anchorText`, and `occurrence` or `all`                                     |
   | `insertMarkdown` | `markdown`, `position` (`before`, `after` or `end`), `anchorText` for before and after |
   | `fill`           | `fields`: a list of `{anchorText, replacement}`, all in one revision        |

   Each edit is a tracked change by default. `tracked: false` applies it with no tracked change. `author` names the author of the change.

4. **Tracked changes**: `GET /v2/redline/{id}/suggestions` lists them (`id`, `kind`, `author`, `blockId`, `snippet`). `POST /v2/redline/{id}/suggestions/apply` with `{"accept": [...], "reject": [...], "revision": <n>}` decides many at once. A stale `revision` fails the job. One change: `POST .../suggestions/{tcId}/accept` or `/reject`.

5. **Comments**: `GET /v2/redline/{id}/comments`. Add one with `POST .../comments` and `{"anchorText", "body"}`. Reply with `POST .../comments/{commentId}/reply` and `{"body"}`. Resolve with `POST .../comments/{commentId}/resolve`. Delete with `DELETE .../comments/{commentId}`.

6. **Export**: `POST /v2/redline/{id}/export`. It creates a job. The output is a stored `.docx` file in `output.output`. The session stays open, so you can export again later.

7. **Purge** the session when you finish: `DELETE /v2/redline/{id}`.

`GET /v2/redline/{id}/revisions` lists the revisions. `POST .../revisions/{seq}/revert` goes back to one.

## Rules for edits

- Copy `anchorText` exactly from the content. If the text occurs more than one time, give `occurrence` or `all`.
- Read the content again after many edits. The blocks and the revision change.
- Do not paste the whole document into the chat.

## See also

- [paperwork-runs](../paperwork-runs/SKILL.md): read the export and apply jobs
