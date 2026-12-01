---
name: paperwork-runs
description: |
  Read, wait for, list and cancel CloudRaker Paperwork jobs on API v2 with `npx rakerun jobs`. Each Paperwork command creates one job. Use to check a job id, to find the jobs of an integration or to stop a job.
allowed-tools:
  - Bash(npx rakerun *)
---

# Jobs

Each Paperwork command creates one job (`job_` and an id). One route reads every job. The `capability` field tells you which command made it.

## Statuses

| Status        | Ended | Meaning                                                       |
| ------------- | ----- | ------------------------------------------------------------- |
| `queued`      | No    | The API accepted the job. The work did not start yet.         |
| `running`     | No    | The work runs.                                                |
| `needs_input` | No    | The job waits for a person, for example a signature.          |
| `succeeded`   | Yes   | `output` holds the result.                                    |
| `failed`      | Yes   | `error` holds the reason. The job costs nothing.              |
| `cancelled`   | Yes   | The credential that created the job cancelled it.             |
| `expired`     | Yes   | The work passed its time limit. The job costs nothing.        |

An ended job never changes.

## Read a job

```bash
npx rakerun jobs get <id> --json                 # read it once
npx rakerun jobs get <id> --wait --json          # wait until it ends (at most 30 minutes)
npx rakerun jobs get <id> --json | jq '.output.output'   # the result only
npx rakerun jobs get <id> --json | jq -r '.status'       # the status only
```

`--wait` holds each request for up to 55 seconds and reads the job again until it ends or needs input. Do not write your own loop with `sleep`.

If the job is `needs_input`, stop. Tell the person. People answer on their own time.

Read only the fields that you need with `jq`. It keeps the job body out of your context.

## The output

The result of a Paperwork job is in `output.output`. A file output has a signed URL that expires after about 1 hour. `jobs get` returns new URLs for a job older than 45 minutes.

The error of a job that did not succeed is in `error`: `code`, `message` and `retryable`. Try again only when `retryable` is true. For `processing_failed`, `error.details.cause` has the original code.

Download a file only when the person wants the file itself. Do not open a downloaded PDF or text to check it. Read the fields of the output.

## List jobs

```bash
npx rakerun jobs list --capability extract --status succeeded --limit 50
npx rakerun jobs list --from 2026-11-01T00:00:00Z --to 2026-11-08T00:00:00Z --json
```

| Flag           | Filter                                     |
| -------------- | ------------------------------------------ |
| `--capability` | The command, for example `extract`         |
| `--status`     | One status                                 |
| `--from`       | Jobs created at or after this ISO 8601 time |
| `--to`         | Jobs created before this ISO 8601 time     |
| `--limit`      | 1 to 100. Default 20.                      |
| `--cursor`     | The next page. The CLI prints the command. |

The list shows the newest jobs first. It needs the `jobs:read` scope.

## Cancel a job

```bash
npx rakerun jobs cancel <id>
```

Only the credential that created the job can cancel it. A job that ended cannot be cancelled.

## Retention

The API keeps a job for 30 days. After that, a read answers `404 job_not_found`. API v2 has no route to keep a job longer or to delete it now. Save the results that you need in your own system.

## See also

- [paperwork-webhooks](../paperwork-webhooks/SKILL.md): a webhook when a job ends, for production code
