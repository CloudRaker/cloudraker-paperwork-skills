---
name: paperwork-sign
description: |
  Send a PDF for e-signature on CloudRaker API v2 (`POST /v2/sign`), then follow the envelope, send a new invitation, void the envelope and download the audit trail. Signers are verified by email, and the document is sealed. The rakerun CLI has no sign command yet. Use for a "get this signed" task, to know what works today and what to do instead.
allowed-tools:
  - Bash(npx rakerun *)
---

# Sign

API v2 has a sign route (`POST /v2/sign`). **The `rakerun` CLI has no sign command yet**, and the key of `npx rakerun login` cannot sign. Do not try another CLI or another API to send an envelope.

What to do today:

- **The person sends one document:** tell the person to open the Sign app of CloudRaker and send it there.
- **Code that sends envelopes:** the code calls `POST /v2/sign` with an API key that has the `sign` scope. The person creates the key on the API keys page of the Dashboard (`npx rakerun token list` prints the link). The code reads the key from its own secret store (`CLOUDRAKER_API_KEY`). Never put the key in the chat or in the repository.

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

## After the envelope is out

The `{id}` of these routes is the id of the sign job. Each route needs the `sign` scope. The CLI has no command for them: code calls them, or the person uses the Sign app.

| Task                      | Route                                              | SDK (TypeScript)                    |
| ------------------------- | -------------------------------------------------- | ----------------------------------- |
| Follow the envelope       | `GET /v2/sign/{id}/envelope`                       | `envelopes.get`                     |
| Send a new invitation     | `POST /v2/sign/{id}/signers/{signer_id}/resend`    | `envelopes.resendSigner`            |
| Void the envelope         | `POST /v2/jobs/{id}/cancel`                        | `jobs.cancel`                       |
| Download the audit trail  | `GET /v2/sign/{id}/audit-trail`                    | `envelopes.getAuditTrail`           |
| Get the signed PDF        | `GET /v2/files/{signed_file_id}`                   | `files.get`                         |

In Python, the methods are `envelopes.get`, `envelopes.resend_signer`, `envelopes.get_audit_trail`, `jobs.cancel` and `files.get`. There is no `envelopes.void`: to void an envelope, cancel its job.

- **Follow the envelope:** the answer has the `status` of the envelope (`pending`, `finalizing`, `completed`, `failed` or `voided`) and each signer with its `id`, `status` and `last_invited_at`. Before the job is `needs_input`, the route answers `409 envelope_not_ready`: try again later. Seven days after the job ends, the route answers `404`.
- **Send a new invitation:** only the creator of the job can send it, and only to a signer whose turn it is. Wait 60 seconds between two invitations to the same signer, else the answer is `429 rate_limit_exceeded` with `retry-after`. A signer who signed, a signer who waits for an earlier signer, or a closed envelope gives `409 signer_not_pending` with `details.reason` (`signer_done`, `signer_waiting`, `envelope_closed` or `not_pending`).
- **Void the envelope:** the cancel voids the envelope at once, and the signers can no longer sign. Ask the person first: you cannot undo it. An envelope that is sealing or complete gives `409 job_not_cancellable` with `details.reason` `envelope_not_voidable`.
- **Download the audit trail:** the answer is a JSON file (`audit-trail-<job_id>.json`) with the audit trail of the envelope.
- **Get the signed PDF:** when the envelope is `completed`, `signed_file_id` names the sealed PDF. Read it with `GET /v2/files/{id}` and download the bytes from its `download_url` (see [paperwork-files](../paperwork-files/SKILL.md)).

Docs: [Sign](https://docs.cloudraker.com/paperwork/v2/capabilities/sign).

## See also

- [paperwork-fill](../paperwork-fill/SKILL.md): fill the form before you send it
- [paperwork-webhooks](../paperwork-webhooks/SKILL.md): a webhook when the envelope completes
