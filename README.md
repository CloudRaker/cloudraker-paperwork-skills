# CloudRaker Paperwork Skills

Agent skills for CloudRaker Paperwork on API v2, through the `rakerun` CLI. They follow the [Agent Skills](https://agentskills.io) format. They are a plugin for Claude Code and OpenAI Codex.

## Sign in

```bash
npx rakerun login     # opens the browser and stores one API key for the organization
npx rakerun whoami    # prints the organization when the login works
```

The login stores the key in the CLI profile and prints no token. Each Paperwork command then calls API v2 on the host of the organization (`https://<org>.cloudraker.run/v2`).

In CI, set CLOUDRAKER_API_KEY. The CLI then needs no login. Create the key on the API keys page of the Dashboard ([app.cloudraker.com/api-keys](https://app.cloudraker.com/api-keys)).

## Write code

To call the API from your code, use @cloudraker/sdk (TypeScript) or cloudraker-sdk (Python). Both read the key from CLOUDRAKER_API_KEY. See [the SDKs](https://docs.cloudraker.com/paperwork/v2/sdk).

## Docs server

The plugin adds the CloudRaker docs server. It searches the docs. It cannot run jobs.

## Install the skills

```bash
npx rakerun skills add paperwork
```

Or with the `skills` CLI:

```bash
npx skills add cloudraker/cloudraker-paperwork-skills
```

Or as a Claude Code plugin:

```
/plugin marketplace add cloudraker/cloudraker-paperwork-skills
/plugin install paperwork
```

## Onboarding session

A new person selects **Copy the prompt for your agent** in the sign-up and pastes the prompt into their agent. The prompt holds an onboarding session link. The session sets up Run, Paperwork or both. The agent signs in with `npx rakerun login --session <id>` and runs a first extraction with `npx rakerun paperwork extract <file> --wait --json` (a local file or an https URL). See [`paperwork-onboarding`](./skills/paperwork-onboarding).

## Files

The CLI reads a local file, an https URL or a stored file id (`--file-id <id>`). It uploads a local file to API v2 first (50 MiB at most). API v2 can read, download and delete a stored file by its id. It has no route to list files.

## Catalog

| Skill                                                   | What it covers                                                                     |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [`paperwork`](./skills/paperwork)                       | The start: sign-in, files, the wait flags, the output and which command to use     |
| [`paperwork-onboarding`](./skills/paperwork-onboarding) | An onboarding session: the interview, the sign-in and a first extraction           |
| [`paperwork-parse`](./skills/paperwork-parse)           | `parse` (document to Markdown and JSON) and `transcribe` (audio to a transcript)   |
| [`paperwork-extract`](./skills/paperwork-extract)       | `extract`: JSON Schema extraction with citations, up to 100 files                   |
| [`paperwork-classify`](./skills/paperwork-classify)     | `classify` (a label for each document or page) and `split` (one file per document) |
| [`paperwork-fill`](./skills/paperwork-fill)             | `fill`: a PDF form from values or from source documents                            |
| [`paperwork-redact`](./skills/paperwork-redact)         | `redact`: remove personal data from documents and audio                            |
| [`paperwork-compose`](./skills/paperwork-compose)       | `generate`: a PDF from a saved template and data                                   |
| [`paperwork-files`](./skills/paperwork-files)           | File inputs, read, download and delete a file, and `convert`                       |
| [`paperwork-runs`](./skills/paperwork-runs)             | `jobs`: read, wait for, list and cancel jobs                                       |
| [`paperwork-webhooks`](./skills/paperwork-webhooks)     | `notify`, saved endpoints and signature checks                                     |
| [`paperwork-pipeline`](./skills/paperwork-pipeline)     | Several commands on the same files (API v2 has no pipeline route)                  |
| [`paperwork-sign`](./skills/paperwork-sign)             | `POST /v2/sign`, the envelope, a new invitation, the void and the audit trail      |
| [`paperwork-redline`](./skills/paperwork-redline)       | `/v2/redline` tracked changes on `.docx` (the CLI has no redline command yet)      |
| [`paperwork-spaces`](./skills/paperwork-spaces)         | API v2 has no spaces yet: what to use instead                                      |
| [`paperwork-agents`](./skills/paperwork-agents)         | API v2 has no Paperwork agents: build a Run agent                                  |
| [`paperwork-sessions`](./skills/paperwork-sessions)     | API v2 has no work sessions: what to use instead                                   |

## The rules these skills teach

1. **Use the `rakerun` CLI and its login.** Never ask for a key or a token in the chat.
2. **Wait for one document, start long work async.** `--wait` for one document. `--async`, then `npx rakerun jobs get <id> --wait`, for audio, long scans and many files.
3. **Keep documents out of the context of the agent.** Do not open or paste a document. Extract with a schema, or read bounded parts of a saved text.
4. **Chain commands by job id and file id,** never by content.
5. **People answer on their own time.** Tell the person about a `needs_input` job. Do not read it in a loop.

## Docs

- API v2 and the capability guides: [docs.cloudraker.com](https://docs.cloudraker.com)
- The CLI: `npx rakerun paperwork help` and `npx rakerun --help`
