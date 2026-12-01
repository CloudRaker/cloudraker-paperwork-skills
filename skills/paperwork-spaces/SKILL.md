---
name: paperwork-spaces
description: |
  Paperwork spaces (containers of files with semantic search) on CloudRaker API v2. API v2 has no spaces yet, so this skill says what to use instead. Use when the user asks for a Paperwork space, a searchable document set or results that must stay after a job.
allowed-tools:
  - Bash(npx rakerun *)
---

# Spaces

**API v2 has no spaces yet.** There is no route to create a space, to put files in it or to search it. Do not try another API for it.

What to use instead:

- **Keep the results:** the API keeps each job for 30 days. Save the results that the person needs in their own system, or in a Run data store.
- **Find a value in many documents:** run `extract` with a schema on the files (up to 100 in one command). See [paperwork-extract](../paperwork-extract/SKILL.md).
- **Search a set of documents:** build a Run agent with a knowledge folder. The rakerun skills describe it (`npx rakerun skills add developer` or `npx rakerun skills add business`).
- **Reuse a file:** give its stored file id with `--file-id <id>`. See [paperwork-files](../paperwork-files/SKILL.md).

## See also

- [paperwork](../paperwork/SKILL.md): the commands of API v2
