- LLMNR/NBT-NS/MDNS poisoner, answers "who has this name?" broadcasts on behalf of the network, capturing whoever asked

```bash
sudo responder -I <interface>
```
- Triggers when: a share name is mistyped, or anything else fails normal DNS/hosts lookup and falls back to a broadcast query
- Captured hashes land in `/usr/share/responder/logs/`
- Crack with `hashcat -m 5600` (NetNTLMv2), or relay instead with [[ntlmrelayx]] if cracking fails
- Multiple hashes for the same account ≠ different passwords — NTLMv2 randomizes a challenge each time, so the hash looks different but represents the same password

See [[Attacking SMB]] · [[Attacking SQL Database]]