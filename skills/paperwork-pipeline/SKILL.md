---
name: paperwork-pipeline
description: |
  Run several Paperwork tasks (for example extract and redact) on the same files with CloudRaker API v2. API v2 has no pipeline route yet, so this skill shows how to chain `npx rakerun paperwork` commands instead. Use when a task needs more than one Paperwork command on the same documents.
allowed-tools:
  - Bash(npx rakerun *)
---

# Several tasks on the same files

**API v2 has no pipeline route yet.** Run one `npx rakerun paperwork` command for each task.

## Independent tasks: start them together

When no task needs the output of another task, start each job with `--async`. Then wait for each one:

```bash
URL=https://example.com/application.pdf
EXTRACT=$(npx rakerun paperwork extract "$URL" --async --json --options '{"schema": {...}, "citations": true}' | jq -r '.id')
REDACT=$(npx rakerun paperwork redact "$URL" --async --json --options '{"mode": "targeted"}' | jq -r '.id')

npx rakerun jobs get "$EXTRACT" --wait --json | jq '.output.output'
npx rakerun jobs get "$REDACT" --wait --json | jq '.output.output'
```

## Dependent tasks: chain them by id

When a task needs the output of another task, wait for the first job. Then give the id of its output file to the next command with `--file-id`. For example: split a packet, then extract from each new file. Or fill a form, then convert its first page to an image to check it.

Chain the commands with job ids and file ids. Never chain them with the content of a document.

## Tips

- Each command reads the file again. For a large file, a stored file id (`--file-id`) is faster than a URL.
- A failed job does not stop the other jobs. Check the status of each one.

## See also

- [paperwork](../paperwork/SKILL.md): the commands and the wait flags
- [paperwork-runs](../paperwork-runs/SKILL.md): read, list and cancel jobs
