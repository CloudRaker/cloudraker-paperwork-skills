---
name: paperwork-onboarding
description: |
  Set up CloudRaker Paperwork for a person through an onboarding session, from the first prompt to a first extraction on a document of the person. Send a GET request to the session link, follow its steps, interview the person, connect with `npx rakerun login --session <id>`, then run a first extraction on API v2 with `npx rakerun paperwork extract <file> --wait --json` and show the result. Use when a person pastes a prompt with an onboarding session link (the "Copy the prompt for your agent" action of the sign-up), or asks you to set up or get started with CloudRaker Paperwork.
---

# Paperwork onboarding

One onboarding session sets up Run, Paperwork or both. This skill covers the Paperwork part. For the Run part, use the onboarding skill of the rakerun skills (`npx rakerun skills add developer` or `npx rakerun skills add business`).

Paperwork reads documents: it parses, extracts, classifies, splits, fills, redacts, generates, converts and transcribes. In this onboarding, you use Paperwork through API v2 on the host of the organization (`https://<org>.cloudraker.run/v2`) and the `rakerun` CLI. The login of the session gives the CLI one API key for Run and Paperwork.

## Rules

- Use only `npx rakerun` commands in this onboarding. They call API v2 with the stored login.
- Do not install another CLI. Do not send requests to another API. Do not ask the person for an API key or a token. The login command stores the key and prints no token.
- Install the Paperwork skills when the session tells you to: `npx rakerun skills add paperwork`. They use the same CLI and the same login.
- Do not open, read or paste the document into the chat. Give the path or the https URL of the document to the CLI. The CLI uploads a local file to API v2 first (50 MiB at most), and the API deletes it with the job.
- Do not send a document for signature in the onboarding. The onboarding key cannot sign.
- If you cannot run terminal commands, tell the person: "This version needs an AI agent with a terminal, such as Claude Code, Codex or Cursor."

## 1. The onboarding session

The prompt holds a session link. Send a GET request to it. The answer is markdown: the current step, one next action and the rules. Do the steps in the order that the session gives:

| Session step                | What you do                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------ |
| The interview               | Ask the person why they are here, then `PUT` the profile to `<session link>/profile` (section 2) |
| The sign-in                 | Give the person the link and the code. Run `npx rakerun login --session <id>` and wait           |
| The person selected Connect | The login command ends                                                                           |
| The build steps             | Do the steps for each product that the session gives. For Paperwork, do section 3                |

After the login, the session closes, and its link answers "Session not found". This is correct. If you do not know whether the login ended, run `npx rakerun whoami`. When it prints an organization, the login is done. When it fails, ask the person to copy a new prompt in the sign-up. Outside production, the session step gives the exact login command with its origin flag: copy it as it is.

## 2. Interview: why the person is here

1. Search your memory and your past conversations with the person. Find the work that they want to improve and the documents in it.
2. Ask: "Why are you here? What work do you want to make faster?" Ask one question at a time.
3. Find the documents in that work: invoices, contracts, claims, forms, statements, recordings.
4. Map the work to products:
   - Read data from documents, fill forms, sort or split files: Paperwork.
   - Agents that do work in steps, answer people or keep records: Run. Run agents usually use Paperwork too.
   - Send documents for signature: Sign. Tell the person to open the Sign app. This onboarding does not set up Sign.
5. Put the products in the profile field `products`, for example `["paperwork"]` or `["paperwork", "run"]`. If the person wants signatures, add `sign`, for example `["paperwork", "sign"]`. The session then shows the Sign note, but it does not set up Sign.

## 3. First extraction

Do this after the login, when the session build steps include Paperwork.

1. Ask the person for one document from the work of the interview, for example an invoice or a contract. Ask for the path of the file on the computer, or an https URL that opens the file without a sign-in. A digital PDF gives the fastest result.
2. Run the extraction:

   ```bash
   npx rakerun paperwork extract <file> --wait --json
   ```

   With no schema, Paperwork infers the fields from the document. `--wait` holds the command until the job ends. Run `npx rakerun paperwork help` for the commands and the options.

3. If the command stops and the job still runs, wait for it with `npx rakerun jobs get <id> --wait --json`.
4. Show the result to the person as a short table: each field and its value. Do not show the raw JSON unless the person asks for it.
5. Ask: "Are these the fields that you need?" Propose the next step: the same extraction on more documents, a fixed list of fields, or a Run agent that does it for each new document.

The other Paperwork commands follow the same form: `npx rakerun paperwork <parse|extract|classify|split|fill|redact|generate|convert|transcribe> ... --json`. `npx rakerun jobs list`, `jobs get <id> [--wait]` and `jobs cancel <id>` manage the jobs.

## 4. Next steps

The other skills of this pack describe each command: [paperwork](../paperwork/SKILL.md) is the start. Propose only the commands that the picked work needs:

- A fixed list of fields with citations: [paperwork-extract](../paperwork-extract/SKILL.md).
- A packet of several documents: [paperwork-classify](../paperwork-classify/SKILL.md).
- A form to fill: [paperwork-fill](../paperwork-fill/SKILL.md).
- Personal data to remove: [paperwork-redact](../paperwork-redact/SKILL.md).

Do not propose sign, redline, spaces, pipelines or document agents in the onboarding. The CLI or API v2 does not have them yet.

## Errors

- `401` or "not logged in": the login did not end. Run `npx rakerun whoami`. If it fails, ask the person to copy a new prompt in the sign-up.
- `402`: the credits are used up. Send the person to the Billing page. Do not try again.
- `403`: the key cannot do this command. Tell the person, and do not try another key.
