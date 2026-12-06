---
name: sqli-testing
description: "Test SQL injection: detection, blind, OOB, WAF bypass."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [sqli, sql-injection, sqlmap, web, database]
    related_skills: [xss, ssrf, request-smuggling]
---

# SQL Injection Testing

Find and confirm SQL injection across parameters, JSON bodies, headers, GraphQL and
WebSocket frames, then exploit it to data, auth bypass or RCE within scope. Payload
detail per database and per filter is in `references/`.

## When to Use

- Any parameter or body field that reaches a database or an ORM.
- A blind timing or boolean signal that needs a reliable confirmation method.
- WAF-blocked injection where encoding and syntax substitution are needed.

Don't use for NoSQL-only stacks where a dedicated operator payload is needed, or for
injection into LDAP or XPath.

## Prerequisites

- A proxy (Burp or `mitmproxy`) and saved raw requests for `sqlmap -r`.
- The DBMS guess from error text or stack traces, and the scope's rate limit.
- A low-and-slow baseline so timing comparisons are meaningful.

## Procedure

1. Enumerate every input that reaches storage: query params, form fields, JSON keys, cookies,
   `X-Forwarded-*`, GraphQL variables, WebSocket payloads. Criterion: input map written out.
2. Probe with a benign quote and a boolean pair (`' AND 1=1-- -` vs `' AND 1=2-- -`), one
   input at a time. Criterion: an input whose response changes with the boolean.
3. Classify the channel: error-based, UNION, boolean blind, time blind, or out-of-band.
   Criterion: channel chosen and confirmed with a repeatable signal.
4. Establish the DBMS and comment syntax before writing payloads
   (`-- -`, `#`, `/**/`, `;`). Criterion: DBMS identified from errors or blind probes.
5. Confirm with a controlled extraction: one row, one column, one version string.
   Criterion: `@@version`/`version()` or equivalent returned.
6. Automate only after manual confirmation, with `--level`, `--risk` and `--threads` bounded
   by the rate limit. Criterion: `sqlmap -r req.txt --dbs` lists schemas.
7. Escalate within scope: data extraction, auth bypass, file read/write, or stacked-query RCE
   where the DBMS allows it. Criterion: one impact demonstrated.

If a database port is directly reachable (MSSQL 1433, MySQL 3306, PostgreSQL 5432), the DB
layer is testable without an injection: `impacket-mssqlclient <user>:<pass>@<host> -command
"SELECT IS_SRVROLEMEMBER('sysadmin')"`, then `xp_cmdshell` for RCE where the login is
sysadmin.

## Quick Reference

```
' AND 1=1-- -             ' AND 1=2-- -
' ORDER BY 5-- -          ' UNION SELECT NULL,NULL-- -
' AND SLEEP(5)-- -        ';WAITFOR DELAY '0:0:5'-- -
sqlmap -r req.txt --batch --dbs
sqlmap -r req.txt --batch -D <db> -T <tbl> --dump
sqlmap -r req.txt --os-shell
```

## Pitfalls

- `ORDER BY` column counts differ between the original and the injected query when the app
  adds its own projection; UNION padding fails for that reason.
- Time-based tests need a stable baseline; jitter of seconds invalidates a short `SLEEP`.
- Second-order injection only fires on a later page. Do not conclude "no injection" from the
  write response.
- `sqlmap --risk 3` issues `OR`-based payloads that mutate more rows. Confirm on a copy first.
- WAF 403s look like "not injectable". Vary case, comments, and encoding before giving up.
- MySQL `INTO OUTFILE` needs `FILE` and a writable `secure_file_priv` path.

## Verification

- The boolean pair returns different content lengths reproducibly, not just different text.
- A time-based signal repeats across three consecutive requests at the chosen sleep value.
- The extracted value matches something independently verifiable, such as the banner or a
  known user row.

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/01-detection.md` | Probes per input vector |
| `references/02-automation-workflow.md` | sqlmap and ghauri flows |
| `references/03-exploitation.md` | Extraction and escalation |
| `references/04-database-specific-exploitation.md` | MySQL, MSSQL, PG, Oracle |
| `references/05-nosql-and-graph-injection.md` | NoSQL, GraphQL |
| `references/06-waf-bypass-techniques.md` | Filter evasion |
| `references/07-cloud-specific-attack-paths.md` | Cloud DB paths |
| `references/08-orm-cve-tracking-2023-2025.md` | ORM CVEs |
| `references/09-quick-reference-cheatsheet.md` | Payload sheet |
| `references/10-detection-and-monitoring-queries.md` | Defender queries |
| `references/11-key-references.md` | External reading |
