# Core protocols

## DNS record types
| Record | Holds |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | alias to another name (never an IP) |
| MX | mail server plus priority (lower number tried first) |
| NS | authoritative nameservers for the zone |
| TXT | free text, used for SPF/DKIM and domain verification |

- CNAME benefit: change the A record once and every alias follows.
- **Subdomain takeover**: a CNAME still pointing at a service the company no longer owns can be claimed by an attacker. The URL is genuinely the company's domain, so users trust it. Check for dangling CNAMEs during recon.

## DHCP (DORA)
1. **Discover** (client broadcast)
2. **Offer** (server proposes an IP)
3. **Request** (client broadcast, so other servers know which offer was taken)
4. **Acknowledge**

- First frame: source IP `0.0.0.0`, dest `255.255.255.255`, dest MAC `ff:ff:ff:ff:ff:ff`, **UDP 68 to 67**. UDP because the client has no address yet.
- Hands out IP, subnet mask, default gateway, DNS server, lease time.
- **Rogue DHCP**: no authentication, and the client takes the first offer. Attacker sets themselves as **gateway** (MITM) and **DNS** (redirect to fake sites). DHCP starvation empties the real server's pool. Defense: **DHCP snooping** on switches.

## SSH
- Fixes Telnet's plaintext problem (confidentiality, plus server authentication and integrity).
- **Host key prompt**: verifies the **server's** identity, protecting against MITM. Saved in `~/.ssh/known_hosts`.
- "REMOTE HOST IDENTIFICATION HAS CHANGED" means either the server was rebuilt (new host key) or someone is intercepting. Verify through another channel, don't just delete the line.
- **Key login**: private key stays on the client and is never sent. The server holds the public key and verifies a signed challenge.
- Pentest: `~/.ssh/` on a compromised host (private keys, known_hosts) can lead to other machines.

## FTP
- Two connections: **control** (port 21, commands and replies) and **data** (file contents, listings).
- **Active mode**: server opens the data connection (from port 20). **Passive mode**: client opens it to a high port the server announces. Passive is default now because firewalls and NAT block active.
- Main weakness: **plaintext** credentials and data. Fixes: SFTP (over SSH), FTPS (FTP over TLS).
- **Anonymous login** (username `anonymous`): anyone reads exposed files, and if writes are allowed, can upload (web shell risk). Check with nmap `ftp-anon`.

## SMB
- File and printer sharing, mainly Windows (Samba on Linux). Port **445** (SMB over TCP), **139** (legacy, over NetBIOS).
- **Shares** are exposed folders. Enumerate them for credentials in files, writable shares, and org structure.
- **Null session** = empty username and password. If allowed, an attacker can often enumerate users, groups, share names and password policy. File access still depends on each share's permissions.
- Attack chain: null session, then usernames and password policy, then **password spraying** (policy tells you the lockout threshold), then valid login, then lateral movement.
- Tools to look up: `smbclient`, `smb-enum-shares`, [[Enum4linux-ng]], [[Nmap]] 

