---
name: netexec
description: "Drive NetExec (nxc) across SMB, LDAP, WinRM, MSSQL, SSH."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [netexec, nxc, smb, ldap, enumeration]
    related_skills: [active-directory-attacks, lateral-movement, linux-privesc]
---

# NetExec

Command-level reference for NetExec, the crackmapexec successor: protocol modules,
authentication modes, enumeration and credential-dumping flags. Read this file to pick
the protocol and the flag; read `references/<protocol>.md` for the full option set on
that protocol before composing an unusual command.

## When to Use

- Host or domain enumeration where SMB, LDAP, WinRM, MSSQL, SSH, RDP, VNC, FTP or NFS
  is in scope.
- Validating credentials across a subnet, spraying within a lockout budget, or pulling
  SAM/LSA/NTDS/DPAPI.
- Checking SMB signing, SMBv1, delegation, and other pre-relay preconditions.

Don't use for exploitation that needs a full framework (impacket, Metasploit) unless nxc
has the specific module; don't use for host-local enumeration once you have a session.

## Prerequisites

- `pipx install netexec`, or `nxc` already on the attack host. Check with `nxc --version`.
- Target list, protocol, and credentials or `-u '' -p ''` for null sessions.
- Current lockout policy before any spray (`nxc ldap <dc> -u <u> -p <p> --pass-pol`).

## Procedure

1. Confirm the binary and version; protocol support varies by build. Criterion: `nxc --version`
   returns, and `nxc <proto> --help` lists the module you intend to use.
2. Map live hosts and protocol exposure: `nxc smb <cidr>` (no creds) for OS, hostname,
   domain, signing, SMBv1. Criterion: host list with signing state recorded.
3. Authenticate: single pair, hash (`-H`), local auth (`--local-auth`), or Kerberos (`-k
   --use-kcache`). Criterion: `[+]` on the intended protocol, `(Pwn3d!)` where it applies.
4. Enumerate within scope: `--shares --sessions --loggedon-users --users --groups
   --computers --pass-pol`. Criterion: each target classified as readable or not.
5. Dump credentials where allowed: `--sam`, `--lsa`, `--ntds` (DC with DA), `--dpapi`.
   Criterion: hashes written to a file for offline cracking.
6. Feed results into exploitation, relay preconditions, or lateral movement. Criterion:
   every hit either used or explicitly deferred.

Full per-protocol flags: the table at the end of this file.

## Quick Reference

```
nxc smb <cidr>                                   # host map, signing state
nxc smb <t> -u <u> -p <p> -d <dom> --shares      # share access
nxc smb <t> -u <u> -H <nthash> --local-auth      # pass-the-hash, local account
nxc ldap <dc> -u <u> -p <p> --users --groups     # domain enumeration
nxc ldap <dc> -u <u> -p <p> --kerberoasting out.txt
nxc winrm <t> -u <u> -p <p> -x whoami            # remote exec over WinRM
nxc mssql <t> -u <u> -p <p> --local-auth -q "select @@version"
nxc smb <t> -u <u> -p <p> --sam --lsa            # dump local secrets
nxc smb <dc> -u <u> -p <p> --ntds                # dump NTDS.dit
```

## Pitfalls

- Without `--no-bruteforce`, `-u users.txt -p pass.txt` runs the full product of users and
  passwords; with it, entries pair by line number.
- `--continue-on-success` is off by default, so spraying stops at the first valid pair.
- `--local-auth` is required for local accounts, otherwise nxc tries the domain and reports
  a false negative.
- `(Pwn3d!)` means admin on that host, not domain admin. Track which is which.
- NTDS dumping over SMB is slow and loud; prefer a DC you already own and off-hours.
- Kerberos mode needs a synced clock and a ccache; `-k` without `--use-kcache` fails opaquely.

## Verification

- Re-run the exact working command with `--verbose` to confirm the success line is real.
- For dumps, confirm output file size and that the hash column is populated, not truncated.
- For `--ntds`, check the `krbtgt` entry is present before declaring full compromise.

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/00-global-syntax-and-options.md` | Global flags |
| `references/01-authentication.md` | Auth and Kerberos modes |
| `references/02-password-spraying-and-brute-force.md` | Spray patterns |
| `references/04-ldap-protocol.md` | LDAP |
| `references/05-winrm-protocol.md` | WinRM |
| `references/06-wmi-protocol.md` | WMI |
| `references/07-mssql-protocol.md` | MSSQL |
| `references/08-ssh-protocol.md` | SSH |
| `references/09-rdp-protocol.md` | RDP |
| `references/10-vnc-protocol.md` | VNC |
| `references/11-ftp-protocol.md` | FTP |
| `references/12-nfs-protocol.md` | NFS |
| `references/13-modules-system.md` | Module loading |
| `references/14-logging-and-audit-mode.md` | Logging |
| `references/15-pentest-scenario-example-chained-workflows.md` | Chained example |
| `references/16-quick-reference-flag-cheatsheet.md` | Flag sheet |

SMB in pieces, load only the one you need:

`references/03-01-network-discovery.md` network discovery
`references/03-02-enumeration.md` enumeration
`references/03-03-command-execution.md` command execution
`references/03-04-credential-dumping-via-smb.md` credential dumping
`references/03-05-vulnerability-scanning.md` vulnerability checks
`references/03-06-miscellaneous-smb.md` misc
