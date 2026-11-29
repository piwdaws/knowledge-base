- "PsExec" isn't one tool, it's a technique (remote command execution over SMB via a deployed service) with several implementations:

| Implementation                          | Notes                                                                                  |
| --------------------------------------- | -------------------------------------------------------------------------------------- |
| Sysinternals PsExec.exe                 | the original, Windows-native                                                           |
| `impacket-psexec`                       | Python version, see [[Impacket Command Execution]]                                     |
| `impacket-smbexec` / `impacket-atexec`  | same idea, different execution method (no writable share needed / uses Task Scheduler) |
| NetExec `-x`/`--exec-method smbexec`    | same thing built into nxc                                                              |
| Metasploit `exploit/windows/smb/psexec` | Ruby version                                                                           |

- All need admin creds on the target, and leave an `ADMIN$`-deployed binary or scheduled task as a trace
- Pick `smbexec`/`atexec` style over `psexec` when the target has no writable share available