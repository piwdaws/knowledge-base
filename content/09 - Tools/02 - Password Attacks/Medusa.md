- Login brute-force tool, similar role to Hydra, supports FTP among other protocols

```bash
medusa -u <user> -P <wordlist> -h <ip> -M ftp
medusa -U <userlist> -P <wordlist> -h <ip> -M ftp
```
- `-u` = single username, `-U` = file of usernames
- `-P` = password wordlist file
- `-M` = module/protocol to attack (ftp, ssh, etc)
- `-h` = target host