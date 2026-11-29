- Automates SMB null-session enumeration using nmblookup, net, rpcclient and smbclient in one scan

```bash
./enum4linux-ng.py <ip> -A -C
```
- Pulls: workgroup/domain name, users, OS info, groups, shares, password policy
See [[Attacking SMB]]