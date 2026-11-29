- Like smbclient but shows PERMISSIONS for each share (read/write/no access) up front

```bash
smbmap -H <ip>                           # list shares + perms
smbmap -H <ip> -r <share>                # browse a share recursively
smbmap -H <ip> --download "share\file"
smbmap -H <ip> --upload local.txt "share\test.txt"
```
See [[Attacking SMB]]