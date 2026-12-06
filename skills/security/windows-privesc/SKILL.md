---
name: windows-privesc
description: "Escalate on Windows: tokens, services, DLL, UAC abuse."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [windows, privesc, tokens, uac, seimpersonate]
    related_skills: [netexec, lateral-movement, persistence]
---

# Windows Privilege Escalation

Enumerate and escalate from a low-privilege Windows shell to SYSTEM or local admin on an
authorized host. The order below is deliberate: cheap and quiet enumeration first, then
token and service abuse, then patch-dependent exploits. Per-vector detail and payload
syntax are in `references/`.

## When to Use

- Interactive or semi-interactive shell on a Windows host, without admin rights.
- You have `SeImpersonatePrivilege` and need a Potato-family path.
- UAC stands between you and an already-admin user's context.

Don't use for domain-wide escalation (see `active-directory-attacks`) or for persistence
after you have SYSTEM (see `persistence`).

## Prerequisites

- A shell with a working upload path, and `whoami /priv`, `whoami /groups` readable.
- An HTTP or SMB listener on the attack host for payload delivery.
- Build and patch level (`systeminfo`) so the Potato variant and CVE choice are correct.

## Procedure

1. Enumerate. `whoami /priv`, `whoami /groups`, `systeminfo`, installed software, service
   ACLs, unquoted paths, and writable directories. Criterion: privilege list, patch level,
   and at least one service or path anomaly recorded.
2. Check token privileges before anything else. `SeImpersonatePrivilege`,
   `SeAssignPrimaryTokenPrivilege`, `SeBackupPrivilege`, `SeDebugPrivilege` each map to a
   distinct family. Criterion: which token path is available, or none.
3. Attack the token path. GodPotato/SigmaPotato on modern builds, JuicyPotato on older
   ones, PrintSpoofer for spooler. Criterion: `whoami` returns `nt authority\system`.
4. If no token privilege, work services: `accesschk`/`icacls` for weak service ACLs,
   unquoted service paths, writable service binaries, `AlwaysInstallElevated`.
   Criterion: a service you can modify and restart.
5. DLL hijacking where a privileged process loads from a writable directory. Match the
   architecture and the missing DLL name exactly. Criterion: DLL loads on process start.
6. UAC bypass only if the user is already in the Administrators group. Criterion:
   high-integrity shell for that user.
7. Patch-dependent kernel or component exploits last, matched to the patch level from
   step 1. Criterion: SYSTEM, or the exploit documented as non-working for that build.

## Quick Reference

```
whoami /priv
whoami /groups
systeminfo | findstr /B /C:"OS Name" /C:"OS Version" /C:"System Type"
wmic service get name,pathname,startmode | findstr /i /v "C:\\Windows\\"
powershell -c "Get-CimInstance Win32_Service | ? {$_.PathName -notmatch 'C:\\Windows'} | select Name,PathName,StartMode"
accesschk.exe -uwcqv "Authenticated Users" * /accepteula
GodPotato.exe -cmd "cmd /c whoami"
PrintSpoofer.exe -i -c cmd
icacls "C:\Program Files\<app>" /q /c
```

## Pitfalls

- JuicyPotato fails on Windows 10 1809+/Server 2019+; use GodPotato or SigmaPotato there.
- `SeImpersonatePrivilege` present on the account but stripped from the token in some
  service contexts. Check the live token, not the account.
- Unquoted service paths only matter when the parent directory is writable.
- `AlwaysInstallElevated` needs both HKCU and HKLM values set to 1 to work.
- 32-bit payloads on 64-bit hosts land in the wrong process; match architecture.
- Defender eats unsigned Potato binaries. Check real-time protection before delivery.
- A remote-exec channel (WinRM, `nxc -x`) lands in session 0 as the authenticating user, so
  token privileges reflect that account, and anything needing an interactive desktop will
  not show one.
- `wmic` output is UTF-16LE over `wmiexec` and arrives full of null bytes, so `| findstr`
  matching fails on it. Prefer `powershell -c "Get-CimInstance Win32_Service | ..."`.
- Verification has to use an artifact, not stdout: with an async channel the command output is
  lost. Run the payload so it creates a file, then check the file's owner
  (`(Get-Acl f).Owner`) is `NT AUTHORITY\SYSTEM`.
- GodPotato works on Windows 11 22H2 with Defender real-time on. Its
  `UnmarshalObject: 0x80070776` line is noise if `CurrentUser` still reports SYSTEM.
- WinRM 5985 is often closed on hardened builds; `nxc -x` (wmiexec) and psexec remain.

## Verification

- `whoami /priv` in the new context shows the elevated token, and `whoami /groups` shows
  `High Mandatory Level` for UAC paths.
- A file write to `C:\Windows\System32` succeeds from the escalated shell.
- Re-run the exploit after a reboot for service-based paths to confirm it is a real
  misconfiguration, not a one-off.

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/01-automated-enumeration.md` | WinPEAS, PowerUp, Seatbelt |
| `references/02-token-impersonation.md` | Potato family, PrintSpoofer |
| `references/03-service-misconfigurations.md` | Weak service ACLs and paths |
| `references/04-alwaysinstallelevated.md` | MSI path |
| `references/05-dll-hijacking.md` | Hijack and search order |
| `references/06-uac-bypass.md` | UAC bypasses |
| `references/07-scheduled-task-abuse.md` | Task abuse |
| `references/08-registry-autoruns.md` | Autorun keys |
| `references/09-printnightmare-cve-2021-34527.md` | PrintNightmare |
| `references/10-credential-harvesting.md` | Local secret harvesting |
| `references/11-detection-defender-view.md` | Defender telemetry |
| `references/12-engagement-cheatsheet.md` | Command sheet |
| `references/13-key-references.md` | External reading |
