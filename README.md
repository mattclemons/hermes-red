# hermes-red

Offensive security skills for Hermes Agent, reworked from claude-red so that Hermes loads
them lazily and cheaply.

Upstream: https://github.com/SnailSploit/claude-red by SnailSploit / Kai Aizen, MIT.
See `CREDITS.md`. Every skill here derives from an upstream `SKILL.md`; the procedure layer
was rewritten for Hermes and the detail moved into `references/`.

## What changed and why

Upstream targets the Claude skills system. It works there because Claude indexes a long
description and accepts a 60k-character single file. Hermes renders the description in the
system prompt (untruncated) and serves a whole file on load, so the same shape costs tokens
twice: once always, once per load.

This package fixes both ends. Descriptions are one sentence under 60 chars. Bodies are
procedures of 3.9k to 5.7k chars with the bulk split into small reference files, largest 7.1k.
Full per-file detail is in `INDEX.md`.

Across the 15 skills: SKILL.md bytes fell from 365,486 to 74,299 (20.3%), the always-on
index cost is 1,158 bytes total, and no single fetch exceeds about 7k chars.

## Layout

```
skills/<category>/<skill>/SKILL.md        procedure, always cheap to load
skills/<category>/<skill>/references/     depth, loaded one file at a time
```

Two categories: `security/` for internal, AD, host and cluster work, `web/` for
application-layer findings.

## Install

Hermes reads `~/.hermes/skills/`:

```
cp -r skills/* ~/.hermes/skills/
```

Or keep the tree where it is and point Hermes at it in `config.yaml`:

```yaml
skills:
  external_dirs:
    - /path/to/hermes-red/skills
```

New skills appear at the next session start, not mid-session.

## Requirements

- Hermes Agent. The frontmatter uses `metadata.hermes.upstream`, which older builds ignore
  harmlessly.
- The tooling each skill names in `## Prerequisites`, typically on a Linux attack host
  (impacket, netexec, bloodhound-python, certipy, hashcat, chisel, sqlmap, ysoserial).
- `platforms:` gating keeps the Linux-only skills off macOS and Windows hosts and the
  attacker-side Windows skills off Windows.

## Scope and limits

These are methodologies, not turnkey exploits. Command syntax drifts with tool releases and
the CVE tables are a snapshot, so treat anything version-specific as a lead to verify.
Nothing here is a substitute for a scoping document.

## License

MIT. Upstream copyright is retained in `LICENSE`; the rework is offered under the same
terms.
