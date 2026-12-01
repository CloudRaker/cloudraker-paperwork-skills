---
name: paperwork-extract
description: |
  Extract structured JSON with citations from documents or audio with `npx rakerun paperwork extract` on CloudRaker API v2: invoices, contracts, forms and transcripts to fields with their source. Use whenever the user wants specific fields or data out of files.
allowed-tools:
  - Bash(npx rakerun *)
---

# Extract

`extract` returns the fields that you ask for, each with its source. It creates one job on API v2 (`POST /v2/extract`). One file or up to 100 files, with a schema or with no schema.

## Quick start

```bash
# No schema: Paperwork finds the fields itself
npx rakerun paperwork extract https://www.irs.gov/pub/irs-pdf/fw9.pdf --wait --json | jq '.output.output'

# A schema and citations
npx rakerun paperwork extract https://www.irs.gov/pub/irs-pdf/fw9.pdf --wait --json --options '{
  "schema": {
    "type": "object",
    "properties": {
      "business_name": {"type": ["string", "null"]},
      "tax_classification": {"type": ["string", "null"]}
    }
  },
  "citations": true
}' | jq '.output.output'
```

The CLI reads a local file, an https URL or a stored file id (`--file-id <id>`). It uploads a local file to API v2 first (50 MiB at most).

**This command keeps documents out of your context.** It returns only the fields that you ask for. Do not parse a document and read its text to find values.

## Shape the output (send one at most)

- **`schema`**: a JSON Schema object. Make each leaf type nullable (`["string", "null"]`). Then a missing value comes back `null` and is not invented.
- **`action`**: a saved config, by id or slug. API v2 cannot create or change a saved config yet. Use one only if the organization already has it.
- **Neither**: Paperwork infers the schema from the documents. Guide it with `hints`, a short text.

The other body fields:

| Field          | Use                                                                              |
| -------------- | -------------------------------------------------------------------------------- |
| `citations`    | `true` grounds each value in the source: the file, the page and the box.         |
| `judge`        | `true` scores each value. It needs `citations`.                                  |
| `instructions` | A text that guides the extraction.                                               |
| `unit`         | `per_document`, `across_documents` or `rows_per_document`.                        |

Ask for citations when correctness matters. A cited value can be checked. A value with no citation is a guess.

## Read the result

The result is in `output.output`. For one file, the values are in `output.output.value`. For many files, there is one entry for each file in `output.output.documents`. With citations, `output.output.citations` maps each field to its source, or marks it as not found.

```bash
npx rakerun jobs get <job id> --json | jq '.output.output.value'
```

## Many files

Give up to 100 files in one command. All the files use the same schema.

```bash
npx rakerun paperwork extract https://example.com/a.pdf https://example.com/b.pdf \
  --file-id <id> --async --json --options '{"schema": {...}, "citations": true}'
npx rakerun jobs get <job id> --wait --json
```

Many files take longer. Use `--async`, then `npx rakerun jobs get <id> --wait`. API v2 has no batch route that makes one job for each file. To get one job for each file, run one command for each file.

## Tips

- Keep each schema small: only the fields that the person needs.
- Show the values to the person as a table, not as raw JSON.
- If a value is `null`, tell the person that the document does not have it. Do not guess it.

## See also

- [paperwork-classify](../paperwork-classify/SKILL.md): split a packet into documents before you extract
- [paperwork-runs](../paperwork-runs/SKILL.md): read, list and cancel jobs
