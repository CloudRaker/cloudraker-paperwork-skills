---
name: paperwork-sign
description: |
  Send a PDF for e-signature on CloudRaker API v2 (`POST /v2/sign`): signers verified by email, a sealed document and an audit trail. The rakerun CLI has no sign command yet. Use for a "get this signed" task, to know what works today and what to do instead.
allowed-tools:
  - Bash(npx rakerun *)
---

# Sign

API v2 has a sign route (`POST /v2/sign`). **The `rakerun` CLI has no sign command yet**, and the key of `npx rakerun login` cannot sign. Do not try another CLI or another API to send an envelope.

What to do today:

- **The person sends one document:** tell the person to open the Sign app of CloudRaker and send it there.
- **Code that sends envelopes:** the code calls `POST /v2/sign` with an API key that has the `sign` scope. The person creates the key on the API keys page of Dash (`npx rakerun token list` prints the link). The code reads the key from its own secret store. Never put the key in the chat or in the repository.

## The request

```json
{
  "file": { "url": "https://example.com/agreement.pdf" },
  "signers": [{ "name": "Ada Lovelace", "email": "ada@example.com" }],
  "cc": [{ "name": "Grace Hopper", "email": "grace@example.com" }],
  "message": "Please countersign by Friday.",
  "placement": "page",
  "expiresInDays": 7
}
```

| Field           | Use                                                                                     |
| --------------- | --------------------------------------------------------------------------------------- |
| `file`          | `{url}` (https) or `{id}` (a stored file)                                                |
| `signers`       | 1 to 50 signers, each `{name, email}`. `routingOrder` sets the signing step (default 1). |
| `cc`            | People who get the sealed document and do not sign                                      |
| `placement`     | `page` (default) adds a certificate page. `tags` puts each signature on a document tag. |
| `expiresInDays` | 1 to 29. Default 7.                                                                     |
| `language`      | `en` (default) or `fr`                                                                  |
| `message`       | A note in the invitation email                                                          |

## The job

The API answers `202` at once. The job is `needs_input` until the last signer signs. Do not read it in a loop: people sign on their own time. Tell the person that the envelope is out. Read the job later with `npx rakerun jobs get <id>` (with a key that can read it), or get a webhook with `notify` (see [paperwork-webhooks](../paperwork-webhooks/SKILL.md)).

## Not on API v2 yet

API v2 has no route to read the envelope of each signer, to send a new signer link or to void an envelope. Use the Sign app for these tasks.

## See also

- [paperwork-fill](../paperwork-fill/SKILL.md): fill the form before you send it
- [paperwork-webhooks](../paperwork-webhooks/SKILL.md): a webhook when the envelope completes
