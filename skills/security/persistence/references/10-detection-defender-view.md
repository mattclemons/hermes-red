# Detection / Defender View

| Technique | Primary Detection | Key Indicators |
|-----------|------------------|----------------|
| Registry Run keys | Sysmon 13 (RegistryValueSet) | New values in Run/RunOnce paths |
| Scheduled tasks | Event 4698 (task created) | Tasks in non-standard paths, SYSTEM context |
| WMI subscriptions | Sysmon 19/20/21 | New permanent event consumers |
| DLL hijacking | Sysmon 7 (ImageLoad) | DLLs loaded from unusual directories |
| COM hijacking | Registry monitoring | HKCU InprocServer32 overrides |
| Service creation | Event 7045, 4697 | New services with suspicious binpaths |
| SSP DLL | Event 4622 | New security packages in LSA config |
| Golden/Silver tickets | Event 4768/4769 | TGTs with abnormal lifetime or encryption |
| DCShadow | Replication metadata changes | Rogue DC registration (SPNs) |
| Cron/systemd | File integrity monitoring | New cron entries, new unit files |
| SSH keys | authorized_keys monitoring | New keys, modified AuthorizedKeysFile |
| PAM modules | File integrity monitoring | Modified pam.d configs, new .so files |
| LD_PRELOAD | Check /etc/ld.so.preload | Unexpected entries in preload or env |
| Kernel modules | lsmod, kmod monitoring | Unknown modules, modified /etc/modules |
| Web shells | WAF, file integrity, YARA | Small PHP/JSP files with exec functions |

Key defender controls:
- **AppLocker/WDAC** restricts which executables and DLLs can run.
- **Credential Guard** blocks SSP DLL injection and LSASS credential harvesting.
- **Protected Users group** prevents NTLM and caching for sensitive accounts.
- **AIDE/OSSEC** detects file integrity changes on Linux systems.
- **auditd** rules capture file creation in cron directories and module loading.
- **Autoruns** (Sysinternals) enumerates all autostart locations on Windows.

---
