---
name: swiftqom
description: Use when code sends SMS through SwiftQom, calls swiftqom.io/api/dev/api/v1, reads a SwiftQom credit balance, sender ID or message status, receives a SwiftQom delivery callback or checks X-SwiftQom-Signature, or when a SwiftQom call answers an error or a Cloudflare 403 "Just a moment" page.
license: MIT
metadata:
  version: "1.1.0"
---

# SwiftQom SMS API

SwiftQom is a bulk SMS service. This skill is the complete reference for its developer API: these
five endpoints and one callback are all there is. Do not guess endpoints, field names or headers,
and do not copy the shape of other SMS providers.

| Read this file | When |
|---|---|
| [references/client.md](references/client.md) | you write or repair the code that calls the API |
| [references/callbacks.md](references/callbacks.md) | the app should learn by itself that a message was delivered |
| [references/cloudflare-403.md](references/cloudflare-403.md) | a call answers `403` or `503` with an HTML page |

## Rules

1. **Server side only.** Never call the API from a browser or a mobile app: the key would be public.
2. **The key comes from the environment.** Read it from `SWIFTQOM_API_KEY`. Never hard-code it, log
   it or invent one. If the user has no key, tell them to create it in SwiftQom: open the project,
   Settings, then the tab "API keys and webhooks". A key is 64 characters and starts with `SWQ`.
3. **Base URL:** `https://swiftqom.io/api/dev/api/v1`. The word `api` appears twice. That is
   correct; do not "fix" it.
4. **Headers on every request:** `x-api-key: <key>` (no `Bearer`, no `Authorization` header),
   `Accept: application/json`, and a `User-Agent` that names the application, for example
   `AcmeShop/1.0 (+https://acme.example)`. Add `Content-Type: application/json` to every `POST`.
5. **Phone numbers are 12 digits:** country code then number, no `+`, no spaces, no leading zero.
   Rwanda: `250788123456`. Convert what the user stores (`+250 788 123 456`, `0788123456`) before
   sending. If the country of a local number is unknown, ask.
6. **Never retry a send automatically** after a timeout, a lost connection, or a `500`, `502`, `503`
   or `504` that is not the Cloudflare page. Sends
   have no idempotency key: the message may already be accepted and charged, and a retry sends it
   again. Report the failure instead. Retrying is safe only when the request never reached the API:
   `429`, a refused connection or a name that does not resolve, and the
   [Cloudflare challenge](references/cloudflare-403.md). In a job queue, switch automatic retries off for
   the send and mark the message before you call, so that a job that runs twice sends once.
7. **Timeouts:** allow 60 seconds for `send_sms` and 75 seconds for `send_bulk_sms`. Reads answer in
   a few seconds.
8. **Check the key for free first.** `GET /sender_id` and `GET /balance/send-sms/RW` cost nothing.
   Use them to prove the key and the network path before sending a real SMS.
9. **A `200` from a send means accepted and charged, not delivered.** Store the `message_id`, and for a
   bulk send the `failure_report` and the numbers too: no endpoint lists messages or their recipients.
10. **Features that do not exist:** scheduling, an idempotency key, template variables, a
    per-request callback URL. Do not send fields for them.

## Endpoints

### List sender IDs: `GET /sender_id`

No parameters. Lists the approved sender IDs of the account, then the shared default `SWIFTQOM`.
Without an approved one the answer is `204`, not a list with only `SWIFTQOM`.

```json
{ "status": 200, "data": [ { "sender_id": "myshop" }, { "sender_id": "SWIFTQOM" } ] }
```

`204` with an empty body means the account has no approved sender ID yet. `SWIFTQOM` can still be
used. Do not parse the body of a `204`.

### Check balance: `GET /balance/{feature_id}/{country_code}`

`feature_id` is `send-sms`. `country_code` is two letters, for example `RW`.

```json
{ "status": 200, "message": "success", "data": { "credit": 1250, "type": "SEND-SMS" } }
```

One credit sends one SMS of up to 160 characters. Credits are kept per country.

### Send one SMS: `POST /send_sms`

```json
{ "phone": "250788123456", "sender_id": "SWIFTQOM", "message": "Your order is ready." }
```

| Field | Rule |
|---|---|
| `phone` | required, 12 digits |
| `sender_id` | required, an approved sender ID or `SWIFTQOM`, 3 to 11 letters, digits, spaces, `-` or `_`, case-insensitive |
| `message` | required; each 160 characters, rounded up, cost one credit |

```json
{ "status": 200, "message": "success", "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90" }
```

### Send bulk SMS: `POST /send_bulk_sms`

```json
{
  "sender_id": "SWIFTQOM",
  "message": "Our shop is open again from Monday.",
  "recipients": [
    { "phone": "250788123456" },
    { "phone": "250722123456", "message": "Hello Aline, our shop is open again from Monday." }
  ]
}
```

`message` is required even when every recipient has its own. A recipient's `message` replaces it for
that number. A number listed twice is sent once, with its last text. The whole request is one
message with one `message_id`.

The answer is `200` even when some or all recipients are refused. Always read `failure_report`:

```json
{
  "status": 200,
  "message": "success",
  "message_id": "0193b8a9-11c4-7e0b-8f26-5d9a3c7b2e41",
  "failure_report": {
    "total_sent": 1,
    "total_failed": 1,
    "failed_recipients": [
      { "country": "RW", "reason": "NOT_ENOUGH_CREDIT", "message_count": 1, "recipients": ["250722123456"] }
    ]
  }
}
```

`total_sent` counts recipients accepted for sending, not delivered. `failed_recipients` is `null`
when nobody is refused. Refused recipients are not charged. The reasons:

| `reason` | Meaning | What to do |
|---|---|---|
| `INVALID_PHONE_NUMBER` | something else than digits | correct the number |
| `INVALID_PHONE_LENGTH` | digits, but not 12 | correct the number |
| `UNSUPPORTED_COUNTRY` | the country is not served; `country` is `UNKNOWN` | correct the number, or leave it out |
| `NOT_ENOUGH_CREDIT` | no credit left for that country | top up in the app, then send to these numbers |
| `CONTACT_DISABLED` | the account marked this person as "do not message" | never message it |
| `EMPTY_MESSAGE` | the text for this number is empty | give a text |
| `SYSTEM_ERROR` | our side | these numbers can be sent again later |

A new reason can be added: treat one you do not know as "not sent" and show it.

### Check message status: `POST /sms_status`

A `POST` with a body, although it only reads.

```json
{ "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90", "phone": "250788123456" }
```

```json
{
  "status": 200,
  "data": {
    "status": "DELIVERED",
    "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90",
    "phone": "250788123456",
    "country": "RW",
    "sender_id": "SWIFTQOM",
    "message": "Your order is ready.",
    "error_message": ""
  }
}
```

| `data.status` | Meaning | Final |
|---|---|---|
| `PENDING` | accepted and paid for, waiting to be sent | no |
| `SENDING` | being handed to the mobile network | no |
| `SENT` | the network accepted it, no delivery report yet | no |
| `DELIVERED` | the network confirmed it reached the phone | yes |
| `FAILED` | not sent; reason in `error_message` | yes |
| `REVIEW` | the network may or may not have accepted it; never resent automatically | no |
| anything else (`UNDELIV`, `EXPIRED`, `REJECTD`, ...) | final state from the network: not delivered | yes |

A `404` for a number of a bulk send means that this number is not in that message: check how it is
written. There is one call per number; it counts toward the 1,000 requests a minute.

**Sending again** is a new message and costs credit again. Only after a person decided, and never for
`REVIEW`, `PENDING`, `SENDING` or `SENT`: those may still arrive or already have.

Poll gently: every 30 to 60 seconds, and stop at a final status. Prefer
[callbacks](references/callbacks.md).

## Errors

API errors are JSON:

```json
{ "status": 400, "message": "Not enough credit to send message to RW", "trace_id": "" }
```

Show `message` to the developer. On a `500` the `trace_id` is filled: include it in a bug report.

| Status | Message | Meaning |
|---|---|---|
| 401 (400 on older releases) | `Please provide a valid api key` | header missing or the key is malformed |
| 401 (400 on older releases) | `Invalid API Key, not found` | unknown or deleted key |
| 401 (400 on older releases) | `API Key expired` | generate a new key |
| 400 | `Please provide all required data` | body is not JSON, or `Content-Type` is missing |
| 400 | `Data is not valid, ...` | a field is missing or malformed |
| 400 | `Sender id does not exists` | not registered for the account |
| 400 | `You are not allowed to use this sender id` | not approved yet, or rejected |
| 400 | `Unsupported country for the provided phone number, ...` | wrong country code |
| 400 | `Not enough credit to send message to RW` | top up in the app |
| 400 | `This number is a disabled contact of the account (do not message)` | never message it |
| 404 | `Message not found` | `sms_status`: wrong ID or phone |
| 429 | (may not be JSON) | more than 1,000 requests a minute; wait and continue |
| 403, 503 with an HTML page | | [Cloudflare](references/cloudflare-403.md) stopped the call before it reached SwiftQom |
| 500, 503 with JSON | `..., Sorry for the inconvenience! ... Trace_id: ...` | our side |
| 504 | (may not be JSON) | gateway timeout; for a send the outcome is unknown |

Key errors are detected by the message as well as the status, because older releases answer `400`.
Always check the `Content-Type` of the response before parsing JSON.

## Before you finish

- The key is read from the environment and appears in no file, log or error message.
- Phone numbers are converted to 12 digits before every send.
- `GET /sender_id` was used to prove the key and the network path.
- Sends are not retried automatically, and bulk sends read `failure_report`.
- A non-JSON response is reported as a gateway or Cloudflare problem, not parsed.
- The `message_id` of every send is stored so its status can be followed.

Full reference for people: https://swiftqom.io/docs
