---
name: mitigation-bypass
description: "Bypass ASLR, CFG, CET, VBS and other exploit mitigations."
version: 0.1.0
author: SnailSploit / Kai Aizen (original), Hermes Agent (rework)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    upstream: https://github.com/SnailSploit/claude-red
    tags: [mitigations, aslr, cfg, cet, windows, exploit-dev]
    related_skills: [windows-privesc, linux-privesc, container-escape]
---

# Mitigation Bypass

Reference for reading a target's hardening state and picking the bypass class that applies:
ASLR, DEP, CFG, CET/XFG, ACG, VBS/HVCI, RELRO, canaries, seccomp, SMEP/SMAP, KASLR. Each
mitigation, how it is detected and which techniques defeat it, is in `references/`.

## When to Use

- Triaging a crash or a primitive against a hardened target and deciding if it is exploitable.
- Reading a `checksec` or `!vprot` result and mapping it to a bypass.
- Planning an exploit chain where a mitigation blocks the obvious path.

Don't use for a crash that only needs root-cause analysis, or for web-layer WAF bypass.

## Prerequisites

- The binary or module and its mitigation state (`checksec --file=`, `winchecksec`, or the
  loader's own flags).
- A debugger that reports the live rather than on-disk state (WinDbg `!vprot`, gdb mappings),
  because per-process policy can differ.
- The OS build, since VBS, CET and XFG availability is version-gated.

## Procedure

1. Establish the real mitigation set from process state, not the file header alone.
   Criterion: per-mitigation yes/no list from a live process.
2. Classify by what the mitigation actually blocks: address prediction (ASLR/KASLR),
   execution of data (DEP/NX), control transfer targets (CFG/CET/XFG), kernel-to-user
   execution (SMEP/SMAP), syscall surface (seccomp), or page permissions (ACG).
   Criterion: each active mitigation mapped to its blocked primitive.
3. Prefer mitigation-agnostic primitives first: logic bugs, arbitrary read/write, data-only
   attacks, and existing-code reuse inside an already-randomized module.
   Criterion: one primitive that survives the whole mitigation list, or none.
4. If a bypass is required, take the cheapest applicable class: info leak before ROP, ROP/JOP
   before shellcode, `VirtualProtect`/`NtProtectVirtualMemory` before page-table games.
   Criterion: bypass named with its precondition (for example a leak, or a writable callback).
5. Validate the chain's constraint alignment (stack, segment, CFG bitmap, shadow stack) and
   the target build for which the gadget set was chosen. Criterion: chain reproduces on the
   matching build.
6. Note which mitigations remain unbypassed and what the chain depends on, so the writeup
   does not overclaim. Criterion: residual risk per mitigation stated.

## Quick Reference

```
checksec --file=./target
winchecksec.exe target.exe
windbg: !vprot <addr>; !vpro reg
grep -E 'smep|smap|kaslr' /proc/cpuinfo /proc/cmdline
cat /proc/sys/kernel/randomize_va_space
seccomp-tools dump ./target
```

## Pitfalls

- On-disk headers under-report: process policy, ACG and dynamic DEP overrides do not appear
  in a file check. Always confirm in the live process.
- CFG only checks indirect call targets; a jmp-based or data-only chain ignores it entirely.
- CET shadow stack breaks classic ROP; the chain has to disable CET first or use SCS-aware
  gadgets.
- ASLR entropy varies by platform and can be near-zero in some loaders and fork-server setups.
- `VirtualProtect` is itself blocked by ACG; check ACG before planning a `VirtualProtect` chain.
- KASLR is not a mitigation against a kernel infoleak, and most kernel chains start with one.

## Verification

- The chain runs from a clean start of the target, not from a debugger-suspended state that
  skipped the policy setup.
- The bypass holds with the mitigation confirmed active at crash time.
- Removing the chain's leak step makes it fail, proving the leak is doing the work.

## References

_Read only the references the current step needs, one or two at a time._

| File | Topic |
|---|---|
| `references/06-memory-safety-initiatives.md` | Rust, CHERI, hardware initiatives |
| `references/07-virtualization-based-security-enhancements.md` | VBS, HVCI |
| `references/08-11-24h2.md` | Loader changes |
| `references/10-heap-protections.md` | Heap hardening |
| `references/11-randomization-techniques.md` | ASLR and KASLR |
| `references/12-side-channel-attack-mitigations.md` | Spectre class |
| `references/13-dynamic-analysis-and-detection-tools.md` | Analysis tooling |
| `references/14-windows-defender-security-features.md` | Defender features |
| `references/15-file-system-and-data-protections.md` | FS protections |
| `references/17-hardware-assisted-security-features.md` | CET, MPK, PAC |
| `references/18-diagrams.md` | Diagrams |

Split references, load only the mechanism you need:

`references/05-01-kernel-address-space-layout-randomization-kaslr.md` KASLR
`references/05-02-kernel-page-table-isolation-kpti.md` KPTI
`references/05-03-supervisor-mode-access-prevention-smap.md` SMAP
`references/05-04-supervisor-mode-execution-protection-smep.md` SMEP
`references/05-05-memory-integrity-core-isolation.md` memory integrity
`references/05-06-memory-tagging-extension-mte.md` MTE
`references/05-07-intel-linear-address-masking-lam.md` LAM
`references/05-08-memory-sealing.md` memory sealing
`references/05-09-memory-protection-keys-mpk.md` MPK
`references/05-10-protection-keys-for-supervisor-pks.md` supervisor PKS
`references/09-01-data-execution-prevention-dep.md` DEP
`references/09-02-control-flow-integrity-cfi.md` CFI
`references/09-03-kcfi.md` kCFI
`references/09-04-control-flow-guard-cfg.md` CFG
`references/09-05-stack-canaries.md` canaries
`references/09-06-stack-clash-protection.md` stack clash
`references/09-07-hardware-enforced-stack-protection.md` shadow stack
`references/09-08-pointer-authentication-arm64.md` PAC
`references/09-09-intel-control-flow-enforcement-technology-cet.md` CET
`references/09-10-intel-indirect-branch-tracking-ibt.md` IBT
`references/09-11-shadow-call-stack-scs.md` SCS
`references/09-12-guarded-control-stack-gcs.md` GCS
`references/09-13-structured-exception-handling-overwrite-protection.md` SEHOP
`references/09-14-exploit-address-table-filtering-eaf-and-eaf.md` EAF/EAF+
`references/16-01-strict-syscall-filtering-seccomp.md` seccomp
`references/16-02-container-security-mitigations.md` container mitigations
`references/16-03-patchguard-kpp.md` PatchGuard
