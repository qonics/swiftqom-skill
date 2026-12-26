# 403 with an HTML page: the Cloudflare challenge

swiftqom.io is protected by Cloudflare. Sometimes Cloudflare stops a request before it reaches the
API. It looks like this:

- status `403` (sometimes `503`)
- `Content-Type: text/html`, a page titled "Just a moment..."
- response headers `server: cloudflare`, `cf-mitigated: challenge` and `cf-ray`

What it means: the request never reached SwiftQom. Nothing was sent, nothing was charged, and the
API key was not checked. It is an automatic decision about the network address and the client that
made the request. It says nothing about the account, the key or the request body.

**Do not tell the user to ask SwiftQom to whitelist an IP address or to disable the challenge.**
SwiftQom does not exempt individual addresses and does not switch the protection off. That request
goes nowhere. The fix is on the caller's side:

1. **Confirm it is the address.** Run the same request from another network, such as the
   developer's machine or another server. If it works there, the code is right and the outbound
   address of the failing server is the one being challenged.
2. **Change the outbound address of the failing server.** Attach a new static address (an Elastic
   IP or a NAT gateway on AWS, a reserved address elsewhere), or move the part that calls SwiftQom
   to another region or provider, or relay SwiftQom calls through a server of the user's whose
   address works. Shared and recycled cloud addresses are challenged more often than a dedicated
   static one.
3. **Be a plain API client.** Call from a server, not through a VPN, a proxy or Tor. Use HTTPS, a
   standard HTTP library with current TLS, a `User-Agent` that names the application, and
   `Accept: application/json`.
4. **Stop retry loops.** After a challenge wait a few minutes before the next attempt and cap the
   attempts. Hammering a challenged address keeps it flagged. (Retrying later is safe: nothing was
   sent.)
5. **Never try to pass or get around the challenge**: no headless browsers, no browser
   impersonation, no challenge-solving services. It does not work for long and gets the address
   blocked outright.
6. **Report it clearly in the code.** Raise a distinct error such as "blocked by Cloudflare before
   reaching SwiftQom" with the `cf-ray` value, so nobody debugs the API key or the payload.

Only if a clean, static address is still challenged after all of this: the user can send SwiftQom
support the `cf-ray` value, the time and the address so the event can be looked up. Support can say
what stopped it. It cannot exempt an address.

