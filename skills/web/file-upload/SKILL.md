---
name: file-upload
description: "Exploit file uploads: filter bypass, RCE, XSS, traversal."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [file-upload, rce, filter-bypass, xss, web]
    related_skills: [xss, sqli-testing, insecure-deserialization]
---

# File Upload Attacks

Take an upload endpoint from "it accepts a file" to execution, stored XSS or path traversal,
in the order that costs least: confirm what the server does with the file, then test the
filter, then the handler. Bypass detail and per-stack payloads in `references/`.

## When to Use

- Any endpoint that accepts a file and serves it back.
- A CMS, ticketing system, avatar uploader, import feature or document store.
- A multipart form with a server-side extension check you need to measure.

Don't use for uploads that are stored outside the webroot and never executed or served
(that is a data-handling review), or for client-side-only validation, which is a one-line
finding.

## Prerequisites

- A saved multipart request in a proxy, so parts, boundaries and any extra form fields are
  reproducible.
- Knowledge of the stack from the response headers (`Server`, `X-Powered-By`) and the
  extension filter.
- A callback listener for proving execution, and a headless browser for proving XSS.
- Framework tokens where required (ASP.NET `__VIEWSTATE` and `__EVENTVALIDATION`, CSRF
  tokens elsewhere), which usually need a fresh GET before each POST.

## Procedure

1. Baseline: upload a benign file of the accepted type and find where it lands and how it is
   served (status, `Content-Type`, path). Criterion: one retrievable URL for the upload.
2. Read the response semantics: does the label, redirect or JSON say success, and is the
   returned name the stored name. Criterion: the exact success signal recorded, since a
   silent failure is common.
3. Test the extension filter with an ordered ladder, stopping at the first accepted
   executable type: same-type, then alternate server-side types (`.aspx`, `.php`, `.jsp`,
   `.asp`), then case and double extensions (`.AspX`, `.php.jpg`, `.jpg.php`), then trailing
   characters (`.php.`, `.php%00.jpg`, `.php;.jpg`). Criterion: the filter's rule stated, or
   bypassed.
4. Test content-type and magic-byte checks separately from the extension check; many servers
   validate one. Criterion: each check listed as enforced or not.
5. If a script type is accepted, upload a canary that calls back and fetch it.
   Criterion: callback from the webserver's own egress.
6. If not, test what the server does with the file anyway: HTML or SVG served with a browser
   content type gives stored XSS, and a filename taking a path gives traversal.
   Criterion: one non-execution impact, or both ruled out.
7. Check response headers for `X-Content-Type-Options: nosniff` and any CSP before claiming
   XSS, and check whether the upload directory lists. Criterion: headers recorded.

## Quick Reference

```
curl -sS -F "file=@p.txt;filename=p.txt" https://t/upload
curl -sS -F "file=@p.aspx;filename=p.aspx;type=image/png" https://t/upload
curl -sS -F "file=@p.svg;filename=p.svg" https://t/upload
# ASP.NET: fresh tokens per request
P=$(curl -sS -c c http://t/f.aspx); VS=$(grep -o '__VIEWSTATE" value="[^"]*' <<<"$P" | cut -d'"' -f3)
curl -sS -b c -F "__VIEWSTATE=$VS" -F "__EVENTVALIDATION=$EV" -F "f=@p.aspx;filename=p.aspx" http://t/f.aspx
firefox --headless --screenshot /tmp/x.png http://t/upload/p.svg
```

Extension ladder and encoding tricks: `references/06-hunt-02-bypass-techniques.md`.

## Pitfalls

- Uploads often succeed with a 200 and the file is never written; the label or redirect is the
  real signal, not the status code.
- Framework event validation rejects posts without a current token. Fetch the page first and
  reuse the tokens in the same session.
- An accepted `.aspx` is not RCE until it is fetched and the app pool runs it; some directories
  serve everything as static, with `X-Powered-By` still present.
- `curl` never runs JavaScript, so upload XSS is unproven until a browser fetches the URL.
- `filename` is honoured during multipart upload but the server may rename from the extension
  or from a hash; re-read the success response for the stored name.
- A `Content-Type` you set is a claim. Servers that trust it will serve `.html` as
  `text/html` even under a different extension.
- Path traversal in the filename truncates at the first separator on some stacks and is
  silently stripped on others.

## Verification

- Execution: a callback arrives from the target's egress IP, or the page prints a command
  result (`whoami`).
- XSS: `firefox --headless` against the served URL with a listener on the callback port.
- Traversal: the file is retrievable from a path outside the upload directory.
- Re-upload a second file after a fresh page load to prove the filter rule, not a one-off.

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/05-mechanisms.md` | How upload handling leaks |
| `references/08-methodologies.md` | Per-stack technique |
| `references/09-remediation-recommendations.md` | Fixes |

Split references, load only what you need:

- `references/06-hunt-01-identifying-file-upload-vulnerabilities.md` finding the endpoint
- `references/06-hunt-02-bypass-techniques.md` filter bypass ladder
- `references/07-vulnerabilities-01-common-file-upload-vulnerability-patterns.md` patterns
- `references/07-vulnerabilities-02-impact-scenarios.md` impact scenarios
- `references/07-vulnerabilities-03-new-cves.md` recent CVEs
