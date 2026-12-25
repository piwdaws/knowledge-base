# How a request travels (URL to page)

## Phase 1: DNS (find the IP)
1. Browser cache
2. OS cache and `/etc/hosts`
3. OS sends one query to a **recursive resolver** (router forwards it, or e.g. 8.8.8.8)
4. Resolver asks a **root server** (`.`) and gets a referral to the `.com` TLD servers
5. Resolver asks the **TLD server** and gets a referral to the authoritative nameservers (`ns1.google.com`)
6. Resolver asks the **authoritative server** and gets the **A record** plus a **TTL**
7. Resolver caches it for the TTL, returns it to the OS, which caches it and hands it to the browser

- The **resolver** does the walking, not the browser.
- Referrals are never answers. Only the authoritative server answers.
- TTL: NS records are long (172800 s, 2 days) because delegations rarely change. A records are short (300 s) so IPs can change fast (load balancing, failover).
- Low TTL on a target often means CDN or load balancer.
- Practice: `dig +trace google.com`

## Phase 2: TCP (open the connection, port 443)
1. Client **SYN** (with starting sequence number)
2. Server **SYN-ACK** (acks client's number and sends its own)
3. Client **ACK**

- Purpose: both sides agree on starting sequence numbers, which TCP needs for ordering, loss detection and retransmission.
- No TLS data travels inside the TCP handshake. TLS starts after it completes.

## Phase 3: TLS, then HTTP
1. **ClientHello**: supported TLS versions, cipher suites, random value
2. **ServerHello**: chosen version and cipher suite, server random
3. **Certificate**: client checks CA signature, domain name, expiry
4. **Key exchange**: both derive the same shared secret without sending it
5. **Session keys**: symmetric keys derived from that secret
6. **Finished**: each side proves it derived the same keys
7. Encrypted **HTTP request**, then encrypted **HTTP response**, then the browser renders

- TLS solves three things: **confidentiality**, **authentication** (the certificate proves it's the real server), and **integrity**.
- Asymmetric crypto is used briefly to agree on a key, then fast symmetric crypto does the bulk.
- Burp Suite asks you to install its CA cert because of the authentication step.

## Common mistakes
- Merging TCP and TLS into one handshake
- Ending the story before the page loads
- Forgetting the OS cache and `/etc/hosts` (hosts-file edits are a CTF/redirect trick)