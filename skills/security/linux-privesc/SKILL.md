---
name: linux-privesc
description: "Escalate on Linux: SUID, capabilities, sudo, cron abuse."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [linux, privesc, suid, sudo, capabilities]
    related_skills: [container-escape, netexec, persistence]
---

# Linux Privilege Escalation

Take a low-privilege Linux shell to root on an authorized host. Work the cheap checks in
order and stop at the first real finding; most engagements resolve on SUID, sudo or a
writable root-owned unit long before a kernel exploit. Vector detail in `references/`.

## When to Use

- Shell as a non-root user on a Linux host in scope.
- A container shell where the goal is the host (pair with `container-escape`).
- A lab where the escalation path is the exercise.

Don't use for Windows hosts or for privilege escalation inside Kubernetes RBAC
(`kubernetes-attacks` covers cluster-side).

## Prerequisites

- Shell access and a writable directory (`/tmp`, `/dev/shm`).
- Outbound path for tool transfer, or the tooling already staged.
- Kernel and distro version (`uname -a`, `/etc/os-release`) for exploit selection.

## Procedure

1. Baseline: `id`, `sudo -l`, `uname -a`, `/etc/os-release`, `cat /proc/self/status` for
   capability masks. Criterion: groups, sudo rules, kernel, and effective caps recorded.
2. Run an automated sweep only as an index, not as the answer: linpeas with `-q` on noisy
   hosts. Read the red lines yourself. Criterion: each red finding verified by hand.
3. Check SUID/SGID and file capabilities: `find / -perm -4000 -type f 2>/dev/null` and
   `getcap -r / 2>/dev/null`. Criterion: every GTFOBins-mapped binary named.
4. Check sudo: rules from step 1, sudo version for the CVE-2021-3156 class, and any
   `NOPASSWD` entry pointing at a scriptable binary. Criterion: a sudo path or `unknown`.
5. Check scheduled work and units: `/etc/cron*`, user crontabs, `systemctl list-timers`,
   writable unit files or scripts run by root. Criterion: a root-run file you can write.
6. Check local files and services: world-writable `/etc/passwd`, `no_root_squash` NFS
   exports, socket files, `docker` group membership, weak `systemd` `ExecStart` paths.
   Criterion: one usable vector.
7. Only if 3 through 6 fail, evaluate kernel exploits against the exact version, never
   blind-fire. Criterion: root, or each candidate CVE ruled out with the reason.

## Quick Reference

```
id; sudo -l; uname -a; cat /etc/os-release
find / -perm -4000 -type f 2>/dev/null
getcap -r / 2>/dev/null
ls -la /etc/cron* /var/spool/cron/crontabs 2>/dev/null
cat /etc/exports; showmount -e <host>
env | grep -i ld_preload
```

## Pitfalls

- linpeas output is long and full of noise; treating every red line as a finding wastes the
  engagement. Verify before exploiting.
- A `NOPASSWD` sudo rule on a binary that has no shell escape is still a finding only if the
  binary is writable or takes a file argument.
- `no_root_squash` needs the export mounted from the attacker host; the export alone is not root.
- Kernel exploits panic older kernels. Snapshot or note the recovery path first.
- `docker` group membership is root-equivalent; do not treat it as a soft finding.
- Cron files edited on disk may not reload; wait for the interval or use a timer.

## Verification

- `id` returns `uid=0` in the escalated shell.
- `cat /etc/shadow` succeeds without sudo.
- For cron paths, confirm the modified file is the one root executes (`pspy`, or the
  unit's `ExecStart`), not a decoy with the same name.

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/01-automated-enumeration.md` | linpeas, pspy |
| `references/02-suid-sgid-binary-abuse.md` | SUID escapes |
| `references/03-linux-capabilities-exploitation.md` | File capabilities |
| `references/04-sudo-misconfigurations.md` | Sudo abuse |
| `references/05-cron-job-abuse.md` | Cron and timers |
| `references/06-writable-etc-passwd.md` | passwd rewrite |
| `references/07-nfs-no-root-squash-exploitation.md` | NFS |
| `references/08-kernel-exploits.md` | Kernel CVEs |
| `references/09-docker-group-escape.md` | docker group |
| `references/10-ld-preload-and-ld-library-path-hijacking.md` | LD_PRELOAD |
| `references/11-service-misconfigurations.md` | Service units |
| `references/12-sensitive-file-enumeration.md` | Credential files |
| `references/13-detection-defender-view.md` | Auditd telemetry |
| `references/14-engagement-cheatsheet.md` | Command sheet |
| `references/15-key-references.md` | External reading |
