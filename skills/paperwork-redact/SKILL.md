---
name: paperwork-redact
description: |
  Remove personal data from a document or an audio file with `npx rakerun paperwork redact` on CloudRaker API v2. The text leaves the PDF (it is not a black box), and audio gets a beep or silence with a new transcript. Use to anonymize files, to remove private data or to share a clean copy.
allowed-tools:
  - Bash(npx rakerun *)
---

# Redact

`redact` removes sensitive content and returns a new file. The original file does not change. It creates one job on API v2 (`POST /v2/redact`).

## Quick start

```bash
npx rakerun paperwork redact https://example.com/application.pdf --wait --json --options '{
  "categories": ["social security number", "employer identification number"],
  "mode": "targeted"
}'
```

`redact` takes one file. The CLI reads a local file, an https URL or a stored file id (`--file-id <id>`). It uploads a local file to API v2 first (50 MiB at most).

A scan or an audio file takes longer. Use `--async`, then `npx rakerun jobs get <id> --wait`.

## The fields depend on the file type

- **Documents**: `mode` is `targeted` (default, a box for each item) or `lines` (whole lines).
- **Audio and video**: `style` is `beep` or `silence`.

The field of the other file type gives an error.

## Choose what to remove

- `categories`: what counts as sensitive, as free text. This list replaces the default list. The defaults include names, government ids, addresses, phone numbers, emails and dates of birth.
- `instructions`: a text with more guidance, for example "also remove the account numbers in the footer".
- `action`: a saved redact config, by id or slug. API v2 cannot create a saved config yet.

## Check before you share

The result is in `output.output`. It counts the removed items for each category. If the count is zero on a document that has personal data, change `categories` or `instructions` and run it again. When the risk is high, convert one page to an image and look at it (`npx rakerun paperwork convert image --file-id <id>`).

## Tips

- Redaction cannot be undone on the new file. Keep the original file if you need it later.
- Send only the categories that the person asks for. More categories remove more text.

## See also

- [paperwork-files](../paperwork-files/SKILL.md): convert a page to an image to check it
- [paperwork-runs](../paperwork-runs/SKILL.md): read and cancel jobs
