---
name: paperwork-webhooks
description: |
  Get a signed webhook when a CloudRaker Paperwork job ends on API v2: `notify` on one job, or a saved endpoint on the Webhooks page of the Dashboard, and RS256 signature checks. Use when production code must react to the end of a job with no polling.
allowed-tools:
  - Bash(npx rakerun *)
---

# Webhooks

A webhook tells your server that a job reached a new state. Each delivery has a signed JWT. You verify it with the public keys of your organization. There is no shared secret.

**Use webhooks for production code.** In an agent session, wait with `--wait` or `npx rakerun jobs get <id> --wait`. Do not create webhook infrastructure for a single task.

## Subscribe

Two methods. They work together.

**For one job:** add `notify` to the body with `--options`.

```bash
npx rakerun paperwork extract https://example.com/invoice.pdf --async --json \
  --options '{"notify": {"url": "https://example.com/hooks/cloudraker"}}'
```

`notify` also takes `{"endpoint": "whe_..."}`, the id of a saved endpoint.

**For the organization:** the person adds an endpoint on the Webhooks page of the Dashboard: **Add endpoint**, the URL and the events. With no event filter, the endpoint gets every event.

The URL must use `https`, with 512 characters or fewer.

## Events

| Event             | Sent when                                         |
| ----------------- | ------------------------------------------------- |
| `job.succeeded`   | The job succeeded.                                |
| `job.failed`      | The job failed.                                   |
| `job.needs_input` | The job waits for a person. It did not end.       |
| `job.cancelled`   | The credential that created the job cancelled it. |
| `job.expired`     | The work passed its time limit.                   |

The body is JSON. `type` is the event and `data.job` is the Job object.

## Verify the signature

The `x-cr-signature` header holds a JWT. The public keys are at `https://<org>.cloudraker.run/.well-known/jwks.json`.

1. Read the raw body bytes. Do not parse the JSON first.
2. Verify the JWT with the key of its `kid`. Allow RS256 only.
3. Check `iss` (`https://<org>.cloudraker.run`), `aud` (the exact URL of the endpoint) and `exp`.
4. Compute the SHA-256 of the raw body as lowercase hex. Compare it with `body_sha256`.
5. Drop a delivery with a `jti` that you already processed.

Do not act on a webhook before you verify it.

## Retries

- A `2xx` answer within 10 seconds is a success.
- At most 5 attempts, with a longer wait after each one. A redirect is a failed attempt.
- Each retry has the same `jti`. The Webhooks page of the Dashboard shows each delivery and can send it again.

## See also

- [paperwork-runs](../paperwork-runs/SKILL.md): read a job when a webhook arrives
