- Automates VRFY/EXPN/RCPT username enumeration against SMTP
```bash
smtp-user-enum -M RCPT -U userlist.txt -D target.htb -t <ip>
```
- `-M` = mode (VRFY/EXPN/RCPT), `-D` = domain (needed for some modes), `-t` = target
See [[Attacking Email Services]]