# Reference client

Adapt this to the project's language and HTTP library. Keep its behaviour: the headers, the
timeouts, the `204` case, the content-type check, the distinct Cloudflare error, and no automatic
retry of sends.

The base URL is a constant on purpose. Point it at a stand-in of your own in automated tests: SwiftQom
has no test mode, and every accepted send reaches a real phone and costs credit.

```js
// Node.js 18+
const BASE = "https://swiftqom.io/api/dev/api/v1";
const USER_AGENT = "YourApp/1.0 (+https://yourapp.example)"; // name the real application

export class SwiftQomError extends Error {
  constructor(message, details) {
    super(message);
    Object.assign(this, details); // status, kind, traceId, rayId
  }
}

async function call(method, path, body, timeoutMs = 15_000) {
  const response = await fetch(BASE + path, {
    method,
    headers: {
      "x-api-key": process.env.SWIFTQOM_API_KEY,
      "Accept": "application/json",
      "User-Agent": USER_AGENT,
      ...(body ? { "Content-Type": "application/json" } : {}),
    },
    body: body ? JSON.stringify(body) : undefined,
    signal: AbortSignal.timeout(timeoutMs),
  });

  if (response.status === 204) return null;

  const text = await response.text();
  const isJson = (response.headers.get("content-type") ?? "").includes("application/json");

  if (!isJson) {
    const challenged =
      response.headers.get("cf-mitigated") === "challenge" || /just a moment/i.test(text);
    throw new SwiftQomError(
      challenged
        ? "Blocked by Cloudflare before reaching SwiftQom. Nothing was sent. Change the outbound IP of this server; SwiftQom does not whitelist addresses."
        : `Unexpected ${response.status} response from the gateway`,
      {
        status: response.status,
        kind: challenged ? "cloudflare_challenge" : "gateway",
        rayId: response.headers.get("cf-ray"),
      },
    );
  }

  const data = JSON.parse(text);
  if (!response.ok) {
    throw new SwiftQomError(data.message, { status: response.status, kind: "api", traceId: data.trace_id });
  }
  return data;
}

export const listSenderIds = () => call("GET", "/sender_id");
export const getBalance = (country = "RW") => call("GET", `/balance/send-sms/${country}`);
export const sendSms = (phone, senderId, message) =>
  call("POST", "/send_sms", { phone, sender_id: senderId, message }, 60_000);
export const sendBulkSms = (senderId, message, recipients) =>
  call("POST", "/send_bulk_sms", { sender_id: senderId, message, recipients }, 75_000);
export const getStatus = (messageId, phone) =>
  call("POST", "/sms_status", { message_id: messageId, phone });
```

