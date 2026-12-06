# Detection / Defender View

Understand what defenders look for so you can assess detection risk.

| Technique | Primary Detection | Event IDs / Logs |
|-----------|------------------|------------------|
| Pass-the-Hash | NTLM logon with type 3, no preceding type 10 | 4624 (logon type 3, 9) |
| Pass-the-Ticket | TGT request with RC4 when AES is default | 4768, 4769 |
| NTLM Relay | Machine account authenticating to unusual services | 4624, NTLM audit logs |
| PsExec | Service creation, ADMIN$ share access | 7045, 5145 |
| WMI | WMI process creation, temp file on ADMIN$ | WMI-Activity, 4688 |
| WinRM | WSMan connection, PowerShell remoting logs | Microsoft-Windows-WinRM |
| DCOM | DistributedCOM errors, RPC traffic | 10016, 4688 |
| RDP Hijack | Session reconnect without logon | 4778, 4779 |
| Chisel/Ligolo | Unusual outbound connections, TUN interface | Netflow, Sysmon 3 |

Key defender controls you will encounter:
- **SMB signing enforcement** blocks relay attacks entirely.
- **Credential Guard** prevents LSASS hash extraction on modern Windows.
- **Windows Defender Credential Guard** protects Kerberos tickets in memory.
- **LAPS** makes local admin hashes unique per host, limiting PtH scope.
- **Tiered administration** restricts where privileged accounts can log on.
- **Network segmentation** limits lateral reachability.
- **Sysmon** with proper configuration captures process creation, network connections, and named pipe events that reveal most techniques here.

---
