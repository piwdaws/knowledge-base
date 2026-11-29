- Swiss Army Knife for SMTP — sends a crafted email manually, useful for testing/abusing open relays
```bash
swaks --from spoofed@target.com --to victim@target.com --header 'Subject: X' --body 'message' --server <ip>
```
See [[Attacking Email Services]]