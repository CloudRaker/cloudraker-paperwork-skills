---
name: paperwork-compose
description: |
  Generate a PDF from a saved template and JSON data with `npx rakerun paperwork generate` on CloudRaker API v2: invoices, contracts, letters and reports. Use for any "make a document or a PDF from data" task.
allowed-tools:
  - Bash(npx rakerun *)
---

# Generate a PDF from a template

`generate` renders a saved template with your data and returns a PDF file. It creates one job on API v2 (`POST /v2/generate`).

## Generate

```bash
npx rakerun paperwork generate invoice --data '{"customer": "Acme", "total": 1240}' --wait --json | jq '.output.output'
```

- The first argument is the slug of a saved template.
- `--data` is a JSON object with the values of the template. The API checks the data against the schema of the template before it renders. A missing field gives an error that names the field. It never gives a broken document.

The whole job runs in the request and must end within 55 seconds. The output is a file reference in `output.output`. Use its id with `--file-id` in a next command, for example to send it for signature or to convert a page to an image.

## Not on API v2 yet

- **Template authoring:** API v2 has no route to create a template, to add files to it, to check it or to preview it. Ask the person which templates the organization has. Never invent a slug.
- **Batches:** API v2 has no batch route. Run one `generate` command for each document.
- **A raw PDF in the answer:** the output is always a stored file.

## Tips

- Keep the data in a local JSON file for a large document, then pass it: `--data "$(cat data.json)"`.
- Do not open the PDF to check it. To look at a page, convert it to an image (see [paperwork-files](../paperwork-files/SKILL.md)).

## See also

- [paperwork-files](../paperwork-files/SKILL.md): convert, merge and render the generated file
- [paperwork-runs](../paperwork-runs/SKILL.md): read and cancel jobs
