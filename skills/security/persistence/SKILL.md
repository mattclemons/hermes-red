---
name: persistence
description: "Establish persistence on Windows and Linux hosts."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [persistence, autoruns, scheduled-tasks, cron, ad-persistence]
    related_skills: [windows-privesc, linux-privesc, lateral-movement]
---

# Persistence

Pick, install and document a persistence mechanism that survives reboot on an authorized
host, matched to the privilege level and the detection appetite of the client. Mechanism
detail and exact commands in `references/`.

## When to Use

- SYSTEM/admin or root is established and the RoE wants access across reboots.
- A red team exercise needs a durable foothold rather than a one-shot shell.
- You need to re-enter after a cleanup window without re-exploiting.

Don't use when the finding is only the initial access and persistence is out of scope, or
for C2 implant deployment specifics (that is the C2 framework's job).

## Prerequisites

- Elevated shell on the host, or a user-level mechanism if only user rights exist.
- Payload staged and able to execute from the target path (architecture, execution policy,
  interpreter availability checked).
- A list of mechanisms already in use by the client, so you do not duplicate and are easy to
  remove.

## Procedure

1. Choose by privilege and stealth: user-level registry Run / Startup folder / systemd user
   unit is quiet and survives as the user; service, WMI subscription or systemd system unit
   needs root/admin and is louder. Criterion: mechanism chosen and its trigger named.
2. Verify the payload executes manually from the final path before installing anything.
   Criterion: payload runs from the target path by hand.
3. Install the mechanism, then restart the relevant trigger (`sc start`, task run,
   `systemctl daemon-reload`) rather than rebooting where possible.
   Criterion: the trigger fires and the payload runs.
4. Prove survival: restart the service/unit, log off and on, or reboot if the RoE allows.
   Criterion: execution observed after the trigger event, not just after install.
5. Check for a detection gap: does the artifact stay after the payload's own cleanup, and
   does the client's EDR baseline cover it. Criterion: one sentence on expected detectability.
6. Write removal steps for every artifact: key path, file path, service name, task name.
   Criterion: removal list complete enough to undo the whole chain.

Windows mechanisms and Linux mechanisms: the table at the end of this file.

## Quick Reference

```
reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v Upd /t REG_SZ /d "C:\p.exe" /f
schtasks /create /tn Upd /tr "C:\p.exe" /sc onlogon /ru SYSTEM /f
sc create Upd binPath= "C:\p.exe" start= auto && sc start Upd
wmic /namespace:\\root\subscription PATH __EventFilter CREATE ...
echo "*/15 * * * * root /opt/p.sh" > /etc/cron.d/upd
systemctl enable --now upd.service
echo 'export LD_PRELOAD=/opt/lib.so' >> /etc/ld.so.preload
```

## Pitfalls

- A payload that needs the user's interactive session dies in a service context in session 0.
- `Run` keys fire at logon, not boot; a host that reboots without a logon never triggers it.
- WMI subscriptions survive but fail silently after a WMI repository repair.
- `systemctl enable` on a unit with a relative path works until the working directory changes;
  use absolute paths.
- `/etc/ld.so.preload` breaks every binary if the library is wrong or missing. Test with
  `LD_PRELOAD=` before editing the file.
- Cron on Debian needs a file in `/etc/cron.d/` to name the user and end with a newline.
- Golden Tickets survive `krbtgt` rotation; registry keys do not survive a reimage.
- A service whose `binPath` exits immediately (`cmd /c ...`) is created fine and then sits in
  STOPPED. Use a long-running binary or a wrapper loop for a durable service.
- A `cmd.exe /c` service accepts the start and then fails with error 1053 (no SCM handshake),
  even though the child process does run. Use nssm, srvany or a real service binary when the
  service has to be managed or survive a reboot as RUNNING.
- `onlogon` never fires on a reboot without a logon. Prove reboot survival with `onstart`, and
  check the task's Last Run Time and Last Result 0, not merely that the task still exists.
- `HKCU` written over a remote-exec channel lands in the authenticating account's hive in
  session 0, not the interactive user's. Use `HKLM` for a machine-wide autorun.

## Verification

- Trigger the event (`sc stop/start`, `systemctl restart`, `schtasks /run`) and observe
  execution in `Get-Process`, `ps`, or a payload-side callback.
- Reboot once if permitted, then re-check.
- Confirm the artifact is present with its expected permissions (`icacls`, `ls -l`).

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/01-windows-registry-autostart.md` | Registry Run keys |
| `references/02-windows-scheduled-tasks.md` | Scheduled tasks |
| `references/03-windows-wmi-event-subscriptions.md` | WMI subscriptions |
| `references/04-windows-dll-hijacking-and-com-hijacking.md` | DLL/COM hijack |
| `references/05-windows-service-and-ssp-persistence.md` | Services, SSP |
| `references/06-windows-active-directory-persistence.md` | AD persistence |
| `references/07-linux-cron-at-and-systemd-persistence.md` | Cron, at, systemd |
| `references/08-linux-shell-ssh-and-authentication-persistence.md` | Shell, SSH, PAM |
| `references/09-linux-ld-preload-kernel-modules-and-web-shells.md` | LD_PRELOAD, LKM, web shells |
| `references/10-detection-defender-view.md` | Detection |
| `references/11-engagement-cheatsheet.md` | Command sheet |
| `references/12-key-references.md` | External reading |
