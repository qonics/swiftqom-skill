# Delivery callbacks

If the API key was created with a callback URL (https, public), SwiftQom posts each status change
of messages sent with that key: `SENT`, `DELIVERED`, `FAILED`, and the network's final states. A
delivered message produces two callbacks. Recipients refused in the send response produce none.

Headers: `X-SwiftQom-Event: message.status`, `X-SwiftQom-Delivery: <delivery id>`,
`X-SwiftQom-Timestamp: <unix seconds>`, `X-SwiftQom-Signature: v1=<hex>`,
`User-Agent: SwiftQom-Callbacks/1`.

```json
{
  "event": "message.status",
  "delivery_id": "0193b8a5-02d7-7a41-b6e3-91c4f7d8a215",
  "message_id": "0193b8a4-6f1e-7c52-9d3a-2b7e4c1f8a90",
  "phone": "250788123456",
  "status": "DELIVERED",
  "error_message": "",
  "sender_id": "SWIFTQOM",
  "country": "RW",
  "sms_count": 1,
  "sent_at": "2026-12-12T09:14:03.527310+00:00",
  "delivered_at": "2026-12-12T09:14:09.118204+00:00",
  "occurred_at": "2026-12-12T09:14:09.201877+00:00"
}
```

The handler must:

- verify the signature on the raw body, before JSON parsing. In Express, put the route with
  `express.raw({ type: "application/json" })` **before** `app.use(express.json())`; a body that was
  parsed and written again never matches
- answer `401` when the signature is wrong
- refuse a timestamp more than five minutes old; every attempt is signed anew, so retries pass
- answer any `2xx` within 10 seconds, then do slow work
- skip a `delivery_id` it has already handled (events can repeat)
- accept a callback for a `message_id` it has not stored yet: it can arrive before the answer to the send
- not let a late `SENT` overwrite a `DELIVERED` (events can arrive out of order)

Failed deliveries are retried after 30 s, 2 min, 10 min, 30 min, 1 h, 3 h and 6 h (eight attempts),
and dropped after 24 hours. A redirect counts as a failure. After five failures in a row SwiftQom
waits longer before it calls that address again, for all its messages.

The callback URL belongs to the API key and is given when the key is made. To add or change one, make
a new key in SwiftQom (project, Settings, "API keys and webhooks"), put it on the server and delete
the old key. Deleting a key also drops the callbacks that still wait for it. There is no API for
this, and a callback cannot reach `localhost`: use a public https address of a test server.

Signature: `signing_secret = hex(HMAC-SHA256(key = API key, message = "swiftqom-callback-signing-v1"))`,
then `signature = "v1=" + hex(HMAC-SHA256(key = signing_secret, message = timestamp + "." + raw_body))`.
Compare with `X-SwiftQom-Signature` in constant time. The key is the one the message was sent with:
while two keys are in use, try the secret of each.

```js
import crypto from "node:crypto";

const signingSecret = crypto
  .createHmac("sha256", process.env.SWIFTQOM_API_KEY)
  .update("swiftqom-callback-signing-v1")
  .digest("hex");

export function isFromSwiftQom(rawBody, headers) {
  const timestamp = headers["x-swiftqom-timestamp"] ?? "";
  if (!(Math.abs(Date.now() / 1000 - Number(timestamp)) < 300)) return false; // an old call, sent again by somebody
  const received = Buffer.from(headers["x-swiftqom-signature"] ?? "");
  const expected = Buffer.from(
    "v1=" + crypto.createHmac("sha256", signingSecret).update(timestamp + ".").update(rawBody).digest("hex"),
  );
  return received.length === expected.length && crypto.timingSafeEqual(received, expected);
}
```

```python
import hashlib, hmac, os, time

signing_secret = hmac.new(
    os.environ["SWIFTQOM_API_KEY"].encode(), b"swiftqom-callback-signing-v1", hashlib.sha256
).hexdigest()

def is_from_swiftqom(raw_body: bytes, headers) -> bool:
    timestamp = headers.get("X-SwiftQom-Timestamp", "")
    if not timestamp.isdigit() or abs(time.time() - int(timestamp)) > 300:
        return False  # an old call, sent again by somebody
    expected = "v1=" + hmac.new(
        signing_secret.encode(), timestamp.encode() + b"." + raw_body, hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, headers.get("X-SwiftQom-Signature", ""))
```

