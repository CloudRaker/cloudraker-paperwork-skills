---
name: paperwork-fill
description: |
  Fill a PDF form with `npx rakerun paperwork fill` on CloudRaker API v2, from a JSON object of values or from source documents. Use for W-9 forms, intake forms, applications and any "complete this form" task.
allowed-tools:
  - Bash(npx rakerun *)
---

# Fill a form

`fill` fills a PDF form and returns the filled PDF. It creates one job on API v2 (`POST /v2/fill`). It has two modes. Use one of them:

- **Values** (`--data <json>`): the field values, by field name. No model. Fast and the same each time.
- **Sources**: source documents after the template. A model drafts one value for each field.

## Quick start

```bash
# Values: your JSON in, the filled PDF out
npx rakerun paperwork fill https://www.irs.gov/pub/irs-pdf/fw9.pdf \
  --data '{"topmostSubform[0].Page1[0].f1_01[0]": "Acme Corp"}' --wait --json

# Sources: the first URL is the template, the next URLs are the sources
npx rakerun paperwork fill https://www.irs.gov/pub/irs-pdf/fw9.pdf https://example.com/vendor-letter.pdf --wait --json

# A stored template: --template-id, then all the files are sources
npx rakerun paperwork fill --template-id <id> --file-id <source id> --wait --json
```

The template is the first URL, else the first `--file-id`, or the file of `--template-id`. The CLI reads a local file, an https URL or a stored file id. It uploads a local file to API v2 first (50 MiB at most).

## Other body fields

Add them with `--options`:

| Field          | Use                                                     |
| -------------- | ------------------------------------------------------- |
| `output`       | `flattened` (default) or `editable`                     |
| `instructions` | A text that guides the draft in the sources mode        |
| `action`       | A saved fill config, by id or slug                      |

## Field names

The values mode needs the exact field names of the PDF, for example `topmostSubform[0].Page1[0].f1_01[0]`. Never guess a name. An unknown name fails the job.

To find the names, run a first fill in the sources mode on a sample source. Then read the fields of the output (`output.output`). API v2 has no route yet to inspect a template, to save a template or to save a fill config. Use a saved config only if the organization already has it.

## Read the result

The result is in `output.output`: the filled file and the values of the fields. Do not open the filled PDF to check it. Read the values in the output. To look at a page, convert it to an image (`npx rakerun paperwork convert image --file-id <id>`, see [paperwork-files](../paperwork-files/SKILL.md)).

## Tips

- The values mode is the path for an integration. Map your data to the field names once. Then each fill gives the same result.
- A scanned source or many sources take longer. Use `--async`, then `npx rakerun jobs get <id> --wait`.

## See also

- [paperwork-sign](../paperwork-sign/SKILL.md): send the filled PDF for signature
- [paperwork-runs](../paperwork-runs/SKILL.md): read and cancel jobs
