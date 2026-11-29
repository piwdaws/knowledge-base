- Relays a captured NTLM auth attempt to ANOTHER host instead of cracking it — useful when Responder/forced-auth gets us a hash we can't crack

```bash
impacket-ntlmrelayx --no-http-server -smb2support -t <target-ip>
```
- Turn Responder's own SMB server OFF first (`SMB = Off` in its config) so this can bind port 445
- By default dumps the target's SAM hashes; add `-c '<command>'` to run a command (e.g. a reverse shell payload) instead

See [[Attacking SMB]] · [[Pass The Certificate]] (same tool, used there for the ADCS relay path)