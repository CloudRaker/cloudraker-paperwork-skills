---
name: paperwork
description: |
  Any document task with CloudRaker Paperwork on API v2, through the `npx rakerun paperwork` and `npx rakerun jobs` commands: parse, extract with citations, classify and split, fill forms, redact, generate PDFs from templates, convert files and transcribe audio. Use whenever the user wants to read, change, generate or sort documents with CloudRaker.
allowed-tools:
  - Bash(npx rakerun *)
---

# Paperwork on API v2

CloudRaker Paperwork does document tasks through API v2, on the host of the organization (`https://<org>.cloudraker.run/v2`). The `rakerun` CLI calls it for you:

- `npx rakerun paperwork <command> ...` starts one job: `parse`, `extract`, `classify`, `split`, `fill`, `redact`, `generate`, `convert` or `transcribe`.
- `npx rakerun jobs <list|get|cancel>` reads and stops jobs.

**With an onboarding session:** the person pasted a prompt with a session link ("Copy the prompt for your agent" in the sign-up). Send a GET request to the link and follow its steps. See [paperwork-onboarding](../paperwork-onboarding/SKILL.md).

## Sign in

```bash
npx rakerun login     # opens the browser, stores one API key for the organization
npx rakerun whoami    # prints the organization when the login works
```

The login stores the key in the CLI profile and prints no token. Do not ask the person for a key or a token. Do not put a key in a file or in the chat. If a command answers `401` or "not logged in", run `npx rakerun login` again. The person must approve it in the browser.

## Files

A command takes its input files as arguments:

- An https URL that the API can read without a sign-in, for example a shared link. The API reads it once for the job.
- A file that the organization already stores: `--file-id <id>`. A job output that is a file has such an id.

The CLI reads a local file, an https URL or a stored file id. It uploads a local file to API v2 first (50 MiB at most).

## Wait for the result

Each command creates a job. A job has a status: `queued`, `running`, `needs_input`, `succeeded`, `failed`, `cancelled` or `expired`.

- No flag: the API holds the request for up to 30 seconds. If the job still runs, the CLI prints the job id and the command to wait for it.
- `--wait`: the CLI holds the request, then reads the job until it ends (at most 30 minutes). Use it for one document.
- `--async`: the API answers at once with the job id. Use it for audio, long scans and many files. Then run `npx rakerun jobs get <id> --wait --json`.

`needs_input` means that the job waits for a person. Tell the person. Do not read the job again in a loop.

The CLI exits `1` when a job ends `failed`, `cancelled` or `expired`, and `2` on a bad command.

## Read the result

Add `--json` to get the whole job as JSON. The result of a Paperwork job is in `output.output`. The error of a failed job is in `error` (`code`, `message`, `retryable`).

```bash
npx rakerun paperwork extract https://example.com/invoice.pdf --wait --json | jq '.output.output'
```

Use `jq` to keep only the fields that you need. Without `--json`, the CLI prints the job fields, then the output as JSON.

The API keeps a job for 30 days. A signed URL in the output expires after about 1 hour. `npx rakerun jobs get <id>` returns new URLs.

## Keep documents out of your context

Paperwork reads the documents so you do not have to. Do not open, `cat` or read a PDF, a `.docx` or an audio file. Do not paste a whole parsed text into the chat.

- To get values, run `extract` with a schema and citations. Do not parse, then read all the text.
- To get the text, run `parse` or `convert markdown`. Save the text to a local file, then read only the lines that you need with `grep` or `head`.
- Chain the commands with job ids and file ids, not with the content.

## Add body fields

`--options <json>` adds fields to the request body, for example a schema, classes or redaction categories. The fields of each request are in the skill of the command. Put the JSON in single quotes.

```bash
npx rakerun paperwork extract https://example.com/w9.pdf --wait --json \
  --options '{"schema": {"type": "object", "properties": {"name": {"type": ["string", "null"]}}}, "citations": true}'
```

## Which command

| Need                                                  | Command                                                              | Skill               |
| ----------------------------------------------------- | -------------------------------------------------------------------- | ------------------- |
| The text and structure of a document                  | `npx rakerun paperwork parse <file>`                                 | paperwork-parse     |
| Structured data with citations                        | `npx rakerun paperwork extract <file>...`                            | paperwork-extract   |
| A label for a document or for each page               | `npx rakerun paperwork classify <file>...`                           | paperwork-classify  |
| One file for each document of a packet                | `npx rakerun paperwork split <file>`                                 | paperwork-classify  |
| A filled PDF form                                     | `npx rakerun paperwork fill <template> [<source>...]`                | paperwork-fill      |
| A copy with no personal data                          | `npx rakerun paperwork redact <file>`                                | paperwork-redact    |
| A PDF from a saved template and data                  | `npx rakerun paperwork generate <slug> --data <json>`                | paperwork-compose   |
| Markdown, PDF, a page image, pages or one merged file | `npx rakerun paperwork convert <operation> <file>...`                | paperwork-files     |
| The transcript of an audio or video file              | `npx rakerun paperwork transcribe <file>`                            | paperwork-parse     |
| Several tasks on the same files                       | One command for each task                                            | paperwork-pipeline  |
| Read, list or cancel jobs                             | `npx rakerun jobs list`, `jobs get <id>`, `jobs cancel <id>`         | paperwork-runs      |
| A webhook when a job ends                             | `notify` in `--options`                                              | paperwork-webhooks  |

Run `npx rakerun paperwork help` for the exact arguments of each command.

## Not in the CLI or not on API v2 yet

- **Sign** and **redline** have API v2 routes, but the CLI has no command for them yet. See [paperwork-sign](../paperwork-sign/SKILL.md) and [paperwork-redline](../paperwork-redline/SKILL.md).
- **File upload, spaces, pipelines, saved configs, template authoring and document agents** have no API v2 route yet. The skills [paperwork-files](../paperwork-files/SKILL.md), [paperwork-spaces](../paperwork-spaces/SKILL.md), [paperwork-pipeline](../paperwork-pipeline/SKILL.md), [paperwork-compose](../paperwork-compose/SKILL.md), [paperwork-agents](../paperwork-agents/SKILL.md) and [paperwork-sessions](../paperwork-sessions/SKILL.md) say what to do instead.

## Errors

- `401`: the login is missing or old. Run `npx rakerun login`.
- `402` or `credits_exhausted`: the credits are used up. Send the person to the Billing page. Do not try again.
- `403 insufficient_scope`: the key cannot do this command. Tell the person. Do not try another key.
- `429`: too many requests. Wait, then try again.
- A failed job: read `error.code` and `error.retryable`. Try again only when `retryable` is true.
