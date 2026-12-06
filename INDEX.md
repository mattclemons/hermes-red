# Change index

Every skill carried over from claude-red, what was done to it, and the measurements behind
it. Percentages are against the upstream `SKILL.md`.

15 skills across two categories. `web/file-upload` was added after the field test, because the
lab's live application is an uploader and nothing in the original set covered it. `web/xss` and
`web/file-upload` share the uploaded-file delivery path, the deserialization skill carries the
ASP.NET ViewState tamper test, and `web/sqli-testing` notes direct DB access when the port is
reachable.

## Method

For each selected skill:

1. Frontmatter rewritten to Hermes form: `name`, one-sentence `description` under 60 chars,
   `version`, `author` crediting the original first, `license`, audited `platforms`,
   `metadata.hermes.tags`, `related_skills`, `upstream`.
2. Body replaced with a procedure: intro, When to Use with counter-triggers, Prerequisites,
   numbered steps each ending in a checkable completion criterion, Quick Reference, Pitfalls,
   Verification, references table.
3. Every upstream `##` section moved verbatim into `references/NN-<slug>.md`, with the
   original heading as the file title. Claude-only scaffolding (`## Metadata`,
   `## Description`, `## Trigger Phrases`, `## Instructions for Claude`,
   `## Full Methodology`, `## Shortcut`, and the duplicated `## Quick Workflow`) was dropped.
4. Reference files over 7k chars split again at their `###` boundaries, with sections under
   400 chars merged into the previous file so no stubs were left. Names shortened to
   `NN-MM-slug.md`.
5. A load budget line added above each table: read one or two references at a time.
6. Validated with the Hermes frontmatter validator, the skill linter, and a check that every
   reference token resolves.

Wording in `references/` is upstream's, including its em dashes and its heading casing.
The procedure layer is new prose.

## Files

| Destination | Upstream source | Upstream bytes | New SKILL.md | References |
|---|---|---|---|---|
| `security/active-directory-attacks` | `Skills/active-directory/offensive-active-directory/` | 13,783 | 5,748 | 11 |
| `security/netexec` | `Skills/active-directory/offensive-netexec/` | 24,593 | 5,429 | 22 |
| `security/windows-privesc` | `Skills/privesc/offensive-windows-privesc/` | 22,580 | 4,919 | 13 |
| `security/linux-privesc` | `Skills/privesc/offensive-linux-privesc/` | 19,032 | 4,695 | 15 |
| `security/container-escape` | `Skills/container/offensive-container-escape/` | 21,739 | 4,924 | 10 |
| `security/kubernetes-attacks` | `Skills/container/offensive-k8s-attacks/` | 27,489 | 5,261 | 12 |
| `security/lateral-movement` | `Skills/post-exploitation/offensive-lateral-movement/` | 16,265 | 4,549 | 9 |
| `security/persistence` | `Skills/post-exploitation/offensive-persistence/` | 23,558 | 5,095 | 12 |
| `security/mitigation-bypass` | `Skills/exploit-dev/offensive-mitigations/` | 58,906 | 6,495 | 38 |
| `web/sqli-testing` | `Skills/web/offensive-sqli/` | 9,846 | 4,469 | 11 |
| `web/ssrf` | `Skills/web/offensive-ssrf/` | 26,159 | 4,226 | 9 |
| `web/request-smuggling` | `Skills/web/offensive-request-smuggling/` | 22,160 | 4,162 | 11 |
| `web/insecure-deserialization` | `Skills/web/offensive-deserialization/` | 23,215 | 4,709 | 12 |
| `web/xss` | `Skills/web/offensive-xss/` | 25,132 | 3,918 | 6 |
| `web/file-upload` | `Skills/web/offensive-file-upload/` | 31,029 | 5,700 | 7 |
| **Total** | | **365,486** | **74,299** | **198** |

## Per-skill notes

`security/active-directory-attacks`: renamed off the `offensive-` prefix. Upstream is a
checklist by phase; the rework orders it enumeration to DCSync with stop conditions, and adds
the prerequisites that make Kerberos work (clock sync, credential type, noise budget).

`security/netexec`: was 856 lines of flags. Compressed to lifecycle (version, map, auth,
enumerate, dump), one protocol per reference. The SMB file was split into six, the largest
fetch down from 8,393 chars to 2,572.

`security/windows-privesc` and `security/linux-privesc`: upstream already had a quick
workflow. Renamed, reordered so the cheapest check comes first, and added the failure modes
that waste time (JuicyPotato on modern builds, `nopasswd` on non-scriptable binaries, kernel
exploits before enumeration).

`security/container-escape` and `security/kubernetes-attacks`: the phase structure was kept
and turned into ordered branches with preconditions. K8s gained a note that namespace-scoped
`can-i --list` misses cluster scope.

`security/lateral-movement` and `security/persistence`: both had a workflow section that
became the procedure. Persistence gained a removal-steps requirement and the mechanism
chosen by privilege level.

`security/mitigation-bypass`: upstream was 1,354 lines of reference with no order of work.
Now triage first (live process state, not file headers), then the cheapest surviving
primitive, with residual risk recorded. The 58k body became 38 files; the control-flow and
memory-isolation groups were split per mitigation.

`web/sqli-testing`: upstream was already close to a procedure. Trimmed the detection bloat,
made each step a confirmation gate, and moved the database payloads out.

`web/ssrf`, `web/request-smuggling`, `web/xss`, `web/insecure-deserialization`: all four used
the same `Mechanisms / Hunt / Bypass / Vulnerabilities / Methodologies` book structure. The
rework keeps those files as references and puts prove, classify, bypass, escalate in the
skill body, with a named check at each gate.

`web/file-upload`: added after the field test, when the lab's live app turned out to be an
unrestricted uploader. The procedure is the extension ladder: baseline, success signal, filter
ladder, content-type check, then execution or the XSS/traversal fallback. The two largest
upstream sections were split, so the bypass ladder is its own file.

## Dropped

- `## Metadata`, `## Description`, `## Trigger Phrases`, `## Instructions for Claude`,
  `## Full Methodology`, `## Shortcut`, `## Quick Workflow`. Their content is either in the
  frontmatter, in the When to Use section, or duplicated in the procedure.
- The upstream index files (`README.md`, `MINDMAP.md`, `claude-skills.json`). The Hermes
  skill index does that job.
- `install.sh`. It targets `~/.claude/skills`, which Hermes does not read.
- 65 skills outside this selection, including the four largest (up to 568k chars) and the
  course-style duplicates.

## Field test (2026-12-06, GOAD lab 10.3.10.x)

Run against the sevenkingdoms.local / north.sevenkingdoms.local forest on 10.3.10.10 to
10.3.10.23, from a Kali host, to check the commands as written rather than as intended.

Worked unchanged: `nxc smb`/`ldap` enumeration, `--pass-pol`, `--shares`,
`--gen-relay-list`, `--kerberoasting`, `impacket-GetUserSPNs`, `impacket-dacledit` DCSync
grant, `impacket-secretsdump -just-dc-user`, `schtasks` create/query/delete, `sc create`/
`delete`, `reg add`/`delete`, the linux-privesc enumeration block.

Drift found and fixed:

- `bloodhound-python -dc <ip>` fails; it needs the DC FQDN plus `-ns <dc-ip>`, and `--zip`
  to produce the archive the criterion assumes. Step 3 and the Quick Reference corrected.
- `certipy` is `certipy-ad` on current Kali packages. Step 7 and the Quick Reference corrected.
- `-just-dc-user krbtgt` raised ERROR_DS_NAME_ERROR_NOT_UNIQUE; the qualified form
  `<NETBIOS>/krbtgt` works. Step 8, the Quick Reference and a pitfall corrected.
- The step 2 command claimed the lockout policy but did not request it; `--pass-pol` added.
- `impacket-getTGT` ignores `KRB5CCNAME` for its output path and writes `<user>.ccache` to the
  working directory. Documented in lateral-movement.
- `sc create` with `cmd /c` succeeds and then leaves the service STOPPED, and `HKCU` over a
  remote-exec channel writes the session 0 account's hive. Both added to persistence pitfalls.
- Reference 03 was PowerView-only. Added the impacket and bloodyAD equivalents, since the
  test host was Linux.
- Domain mismatch on a multi-domain forest returns STATUS_TRUSTED_RELATIONSHIP_FAILURE, which
  looks like a bad password. Added as a pitfall.

Not exercised: containers and Kubernetes (nothing running in the lab) and mitigation-bypass
(no binary to work against, and the two Windows hosts are fully patched stock builds).

The web application on 10.3.10.22 (IIS 10, ASP.NET uploader on `/Default.aspx`) was tested
after that first pass. Uploads work only with a current `__VIEWSTATE` and `__EVENTVALIDATION`;
`/upload/<name>` is public. `.aspx` executes as `iis apppool\defaultapppool`, `.html` and
`.svg` are served with browser content types and no CSP or nosniff, so a headless browser
fired the callback. A tampered ViewState returns 200 and silently drops the postback,
confirming the default MAC. MSSQL 1433 accepted the `sa` credential from the GOAD config and
`xp_cmdshell` ran as `north\sql_svc`. Nothing injects on `Default.aspx`, so the SQLi skill
applied only at the DB layer.

That test produced the file-upload skill and the patches in xss (uploaded-file vector,
headless-browser proof), insecure-deserialization (ViewState tamper test, key source),
sqli-testing (direct DB path) and request-smuggling (no proxy, no desync).

Second pass against 10.3.10.136, the Win11 22H2 standalone host, after it was powered on:

- All local admin, and the account token carries `SeImpersonatePrivilege`, `SeDebugPrivilege`
  and `SeBackupPrivilege`.
- GodPotato (NET4) delivered and run with Defender real-time protection enabled; it found a
  SYSTEM token and the artifact it created was owned by `NT AUTHORITY\SYSTEM`. The
  `UnmarshalObject: 0x80070776` line is noise.
- WinRM 5985 was closed, so wmiexec via `nxc -x` was the only channel, which is also why the
  SYSTEM check had to use a file owner: async WMI discards stdout.
- `wmic` returns UTF-16LE through that channel and `findstr` cannot match it; a PowerShell
  `Get-CimInstance` line was added next to it.
- `sc create` with `cmd.exe /c` ran the process but returned SCM error 1053, and after a
  reboot the service was registered and STOPPED. An `onstart` scheduled task survived the
  reboot with Last Result 0 and ran as SYSTEM. The `onlogon` task needed a logon that never
  came.
- Test artifacts (tasks, service, Run key, binaries) were removed afterwards.

## Not fixed

- CVE tables are a snapshot (the ORM list, ESC paths, PrintNightmare). They date.
- NetExec flags drift between releases; check `nxc <proto> --help` when a command fails.
- Upstream payload lists were kept verbatim, so some obsolete entries survive for
  completeness rather than currency.
- No tests are shipped. The skills were validated with the Hermes validator and linter, not
  exercised against a live target.

## Re-verify

```bash
python -c "
import pathlib,re,sys
sys.path.insert(0,'/opt/hermes')
import tools.skill_manager_tool as smt
from tools.skill_linter import lint_skill
for f in pathlib.Path('skills').rglob('SKILL.md'):
    c=f.read_text(); assert not smt._validate_frontmatter(c,new_skill=True), f
    assert not [x for x in lint_skill(f) if x.severity!='info'], f
    for m in re.findall(r'references/([0-9a-z\-.]+\.md)', c):
        assert (f.parent/'references'/m).exists(), (f,m)
print('ok')
"
```
