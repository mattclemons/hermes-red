---
name: request-smuggling
description: "Test HTTP request smuggling: CL.TE, TE.CL, HTTP/2 desync."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [request-smuggling, desync, http2, proxy, web]
    related_skills: [ssrf, sqli-testing]
---

# HTTP Request Smuggling

Detect and exploit desync between a front-end and back-end HTTP parser: CL.TE, TE.CL, TE.TE
obfuscation, and HTTP/2 downgrade desync. Parser-mechanism detail and per-stack payloads in
`references/`.

## When to Use

- A reverse proxy, CDN or load balancer sits in front of an app and header rewriting is visible.
- The stack is known-vulnerable (some F5, HAProxy, Envoy, IIS/ASP.NET combinations).
- Access control is enforced at the front end only.

Don't use for a single-tier server with no intermediary, where there is nothing to desync.

## Prerequisites

- Raw request tooling that preserves malformed headers (Burp Repeater, `h2c` capable client,
  or `curl --raw` with a hand-built stream).
- Two requests you can send back to back on one connection.
- Timing baseline for the back end, since TE.CL detection uses delay.

## Procedure

1. Fingerprint the front end and the back end. Look for contradictory headers, error styles
   and version banners; `TRACE` often leaks proxy identity. Criterion: front-end and back-end
   guessed, or stated as unknown.
2. Test CL.TE with a `Content-Length` that covers a partial chunked body; look for a timeout
   on the inner request. Criterion: repeatable stall or desync.
3. Test TE.CL with the obverse: `Transfer-Encoding: chunked` and a short `Content-Length`.
   Criterion: inner request answered or stalls.
4. If both are rejected, try TE.TE obfuscation (`Transfer-Encoding: xchunked`, double headers,
   tab-prefixed, `chunked, chunked`). Criterion: one obfuscation the parsers disagree on.
5. Confirm with a poisoning probe: smuggle a request for a static path and see it answered to
   the next client. Criterion: poison visible on a follow-up request.
6. Escalate: bypass front-end ACLs, capture the next user's request, or poison the cache.
   Criterion: one impact demonstrated.

## Quick Reference

```
POST / HTTP/1.1
Host: target
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED
```

```
tab-prefix:  Transfer-Encoding: chunked
double:      Transfer-Encoding: chunked
             Transfer-Encoding: chunked
case:        Transfer-Encoding: Chunked
```

## Pitfalls

- Keep-alive is required; a fresh connection per request never desyncs.
- A stall is not proof. Confirm with a poison that survives the connection.
- A direct-to-IIS or direct-to-nginx hop has no second parser, so nothing desyncs. Test only
  when a proxy, CDN or load balancer sits in front; `Server:` and duplicate header behaviour
  are the tells.
- CDNs cache the poisoned response, which is a finding in itself but also hides the primitive.
- Some front ends normalize both headers and are immune; obfuscation then matters more than
  the classic pair.
- HTTP/2 downgrade desync needs a `h2c` upgrade or a TLS-ALPN client; a plain HTTP/1.1 test
  never reaches it.
- Timeouts get killed by short proxy idle limits; keep the smuggled prefix under a second
  where possible.

## Verification

- The poisoned path returns the smuggled content to a second, independent client.
- The desync repeats on three fresh connections.
- A front-end access-controlled path is reachable after the smuggle, proving impact.

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/05-mechanisms.md` | Parser mechanisms |
| `references/06-hunt.md` | Detection probes |
| `references/07-vulnerabilities.md` | Impact classes |
| `references/09-remediation-recommendations.md` | Fixes |

Split methodologies, load only the one you need:

`references/08-01-tools.md` tooling
`references/08-02-testing-techniques.md` testing
`references/08-03-defense-testing.md` defense testing
`references/08-04-real-world-exploitation-workflow.md` exploitation workflow
`references/08-05-modern-desync-variants.md` modern variants
`references/08-06-detection-bypass-techniques-advanced.md` detection bypass
`references/08-07-real-world-cves.md` CVEs
