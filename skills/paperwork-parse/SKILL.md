---
name: paperwork-parse
description: |
  Turn a document into Markdown and structured JSON with `npx rakerun paperwork parse`, and an audio or video file into a transcript with `npx rakerun paperwork transcribe`, on CloudRaker API v2. Use when the user wants the content of a PDF, a scan, an office document or a recording as text.
allowed-tools:
  - Bash(npx rakerun *)
---

# Parse and transcribe

`parse` reads a document and returns its text as Markdown and its structure as JSON. `transcribe` reads an audio or video file and returns a transcript. Each command creates one job on API v2 (`POST /v2/parse`, `POST /v2/transcribe`).

## Parse a document

```bash
# A digital PDF: one call, the result comes back
npx rakerun paperwork parse https://www.irs.gov/pub/irs-pdf/fw9.pdf --wait --json

# A stored file of the organization
npx rakerun paperwork parse --file-id <id> --wait --json
```

`parse` takes one file. The CLI reads a local file, an https URL or a stored file id. It uploads a local file to API v2 first (50 MiB at most).

A long scan can take minutes. Start it with `--async`, then wait for it:

```bash
npx rakerun paperwork parse https://example.com/scan.pdf --async --json | jq -r '.id'
npx rakerun jobs get <job id> --wait --json
```

## Read the output

The result is in `output.output`. It has one of two forms. Read both.

| Form    | When                                                       | Fields                                                     |
| ------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| Inline  | A small PDF or image from a URL, with a wait of 5 s or more | `output.output.markdown` and `output.output.json`          |
| Durable | All other parses, for example `--async` or a large file    | `output.output.markdownUrl` and `output.output.jsonUrl`    |

A signed URL expires after about 1 hour. `npx rakerun jobs get <id>` returns new URLs.

**Keep the text out of your context.** Do not print the Markdown in the chat. Save it to a local file, then read only the lines that you need:

```bash
npx rakerun paperwork parse https://example.com/contract.pdf --wait --json > job.json
jq -r '.output.output.markdown // empty' job.json > doc.md
[ -s doc.md ] || curl -s "$(jq -r '.output.output.markdownUrl' job.json)" -o doc.md
grep -n -i "termination" doc.md | head -20
```

If you need specific values, do not parse. Run `extract` with a schema: it returns only those fields ([paperwork-extract](../paperwork-extract/SKILL.md)).

## Choose the engine

Add `processing` to a URL file with `--options`. The CLI sends the URL as `file.url`, so put the whole file object in the options:

```bash
npx rakerun paperwork parse https://example.com/scan.pdf --wait --json \
  --options '{"file": {"url": "https://example.com/scan.pdf", "processing": "ocr"}}'
```

| `processing` | Use for                                    |
| ------------ | ------------------------------------------ |
| `auto`       | The default. It changes to OCR on a scan.  |
| `ocr`        | Force OCR.                                 |
| `simple`     | The text layer only. The fastest.          |

## Transcribe audio or video

```bash
npx rakerun paperwork transcribe https://example.com/call.mp3 --async --json | jq -r '.id'
npx rakerun jobs get <job id> --wait --json
```

`transcribe` takes one file and answers at once by default: a recording takes minutes. The default engine for a URL is `transcribe_diarize` (with speaker labels). For no speaker labels, send `--options '{"file": {"url": "<the same URL>", "processing": "transcribe"}}'`.

## See also

- [paperwork-extract](../paperwork-extract/SKILL.md): structured data, with no full text
- [paperwork-files](../paperwork-files/SKILL.md): `convert markdown`, a quick text with no parse
- [paperwork-runs](../paperwork-runs/SKILL.md): read and cancel jobs
