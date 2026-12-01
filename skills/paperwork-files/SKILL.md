---
name: paperwork-files
description: |
  Give files to CloudRaker Paperwork on API v2, and change files with `npx rakerun paperwork convert`: a document to Markdown, a file to PDF, a PDF page to an image, a PDF to one file per page, or several PDFs or recordings into one file. Use to get documents into Paperwork, and instead of pdftk, ffmpeg, LibreOffice or ImageMagick.
allowed-tools:
  - Bash(npx rakerun *)
---

# Files and conversions

## Give a file to a command

Each Paperwork command takes its files as arguments:

- **An https URL** that the API can read without a sign-in, for example a shared link. The API reads it once for the job.
- **A stored file** of the organization: `--file-id <id>`. A job output that is a file has such an id, for example a split, a fill, a redaction or a conversion.

The CLI reads a local file, an https URL or a stored file id. It uploads a local file to API v2 first (50 MiB at most).

The CLI uploads a local file for you (`POST /v2/files`). API v2 has no route yet to list, download or delete stored files. Do not try another API for it.

## Convert

`convert` changes a file with no model. It creates one job on API v2 (`POST /v2/convert`). The first argument is the operation:

| Operation     | Command                                                       | Result                                   |
| ------------- | ------------------------------------------------------------- | ---------------------------------------- |
| `markdown`    | `npx rakerun paperwork convert markdown <file>`               | The text of a document, as Markdown      |
| `pdf`         | `npx rakerun paperwork convert pdf <file>`                    | A PDF from Word, Excel, PowerPoint or an image |
| `image`       | `npx rakerun paperwork convert image <file>`                  | One PDF page as an image                 |
| `split_pages` | `npx rakerun paperwork convert split_pages <file>`            | One PDF file for each page               |
| `stitch`      | `npx rakerun paperwork convert stitch <file> <file>...`       | 2 to 20 files merged into one, in order  |

```bash
# Look at page 2 of a filled form
npx rakerun paperwork convert image --file-id <id> --options '{"page": 2, "scale": 2}' --wait --json | jq '.output.output'

# Merge a contract and its exhibits
npx rakerun paperwork convert stitch https://example.com/msa.pdf https://example.com/exhibit-a.pdf --wait --json

# Merge the parts of a recording
npx rakerun paperwork convert stitch https://example.com/part1.mp3 https://example.com/part2.mp3 --options '{"format": "mp3"}' --wait --json
```

- `image`: `page` (default 1) and `scale` (default 2), with `--options`. PDF only: convert another file to PDF first.
- `stitch`: all the files are of one kind, PDF or audio. For audio, `format` is `mp3`, `m4a` or `wav`.
- The whole job runs in the request and must end within 55 seconds.

The output is in `output.output`. A file output has an id for `--file-id` and a signed URL that expires after about 1 hour.

## When to use which

- **To check a redaction or a filled form:** `convert image` on one page, then look at the image.
- **To prepare an office file** for fill, sign or stitch: `convert pdf`.
- **To take one exhibit out of a bundle:** `convert split_pages`. To cut by document, use `split` (see [paperwork-classify](../paperwork-classify/SKILL.md)).
- **For a quick text with no parse:** `convert markdown`. Save it to a local file and read only the lines that you need.

## See also

- [paperwork-parse](../paperwork-parse/SKILL.md): a full parse, with the engine choice
- [paperwork-runs](../paperwork-runs/SKILL.md): read and cancel jobs
