---
name: paperwork-classify
description: |
  Label documents and cut packets of several documents on CloudRaker API v2. `npx rakerun paperwork classify` labels a file or each page and finds where each document starts. `npx rakerun paperwork split` cuts a PDF into one file for each page range. Use to route mail, to pick an extraction schema for each document, or to split a scanned packet before extract.
allowed-tools:
  - Bash(npx rakerun *)
---

# Classify and split

**Classify decides. Split cuts.** Classify uses a model. Split only cuts pages: it uses no model and no classes.

The CLI reads a local file, an https URL or a stored file id (`--file-id <id>`). It uploads a local file to API v2 first (50 MiB at most).

## The flow is three commands

```bash
# 1. Label each page and find where each document starts
npx rakerun paperwork classify https://example.com/packet.pdf --async --json --options '{
  "classes": [
    {"id": "invoice",  "description": "A bill from a supplier with line items and a total due."},
    {"id": "contract", "description": "A signed agreement with clauses and signature blocks."},
    {"id": "other",    "description": "None of the above."}
  ],
  "granularity": "page"
}'
npx rakerun jobs get <classify job id> --wait --json | jq '.output.output.segments'

# 2. Cut on those ranges: copy the segments into the split request
npx rakerun paperwork split https://example.com/packet.pdf --wait --json --options '{
  "segments": [
    {"startPage": 1, "endPage": 3, "classId": "invoice"},
    {"startPage": 4, "endPage": 6, "classId": "contract"}
  ]
}'

# 3. Extract from each new file (see paperwork-extract)
npx rakerun paperwork extract --file-id <id 1> --file-id <id 2> --async --json --options '{"schema": {...}}'
```

There are three commands so that you can check the segments between step 1 and step 2. Fix a segment, or decide that the packet is one document.

If you already know the page ranges, skip step 1. Split then uses no model.

`classifyRunId` on split takes the `job_` id of a succeeded page-mode classify job. Split then copies its segments. Send `segments` to cut other ranges.

## Classify: the descriptions give the accuracy

A class is `{id, description}`. Write the description as you brief a new employee. Put your examples in it.

- 2 to 50 classes. `id` is lowercase letters, digits, `_` or `-`, and unique. It is the only value to branch on.
- One class must catch all other documents (`other` by convention). If you omit it, the API adds one.
- `instructions`: a text that guides the labels.
- `pageRange`: the pages to read, 1-based and inclusive.
- `action`: a saved config, by id or slug. API v2 cannot create a saved config yet.

### Two granularities

| `granularity`        | Answer                                       |
| -------------------- | -------------------------------------------- |
| `document` (default) | One label for each file                      |
| `page`               | A label for each page, and the `segments`    |

Page mode feeds split. A new segment starts where a page starts a new document, not where the class changes. So two invoices in a row give two segments. `rules` (page mode only) merges a short segment into its neighbour.

Classify takes up to 100 files in one command. Document mode is fast. Page mode on a long packet takes longer: use `--async`.

### Confidence

Each label has a `confidence` from 0 to 5. Process `4` and `5` automatically. Send `3` or less to a person, or improve the description. A low score never changes the label. Do not parse the `reasoning` text: it is not evidence.

## Split

- PDF only, with no encryption. Another file type fails the job.
- `segments`: at most 100 ranges, each `{startPage, endPage}` and an optional `classId`. Split copies `classId` and does not check it.
- `materialize: false` returns the ranges and creates no file. It is a safe first call on a big packet.
- The output lists the new files in `output.output.splits`. Use their ids with `--file-id` in the next command.

## Cost

1. Classify costs more per page than split.
2. Document mode reads only the first and the last pages. Page mode reads every page.
3. Each new file of a split is read again by the next command that uses it.

## See also

- [paperwork-extract](../paperwork-extract/SKILL.md): extract from each new file
- [paperwork-runs](../paperwork-runs/SKILL.md): read and cancel jobs
