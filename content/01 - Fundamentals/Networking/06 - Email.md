# Email

## Protocols
| Protocol | Job | Ports |
|---|---|---|
| SMTP | **sends** mail; finds the destination server via the domain's **MX record** | 25 (server to server), 587 / 465 (client submission, TLS) |
| POP3 | downloads mail to one device, removes it from the server by default | 110 (995 with TLS) |
| IMAP | mail stays on the server, syncs across devices | 143 (993 with TLS) |

IMAP suits phone plus laptop. POP3 suits single-device use.

## Spoofing
SMTP doesn't verify the `From` address, so anyone can claim to be `ceo@company.com`. It's the base of most phishing.

## The fix: three DNS records
- **SPF** (TXT record): lists the IPs allowed to send for the domain. The receiver checks the sending IP against it.
- **DKIM:** sender signs the message with a private key, the receiver verifies with the public key in the sender's DNS. Proves it wasn't altered and came from a server holding the key.
- **DMARC:** builds on SPF and DKIM. Requires **alignment** (the domain that passed must match the visible `From` domain), publishes a **policy** (`none`, `quarantine`, `reject`), and sends reports to the domain owner.

## SPF endings
Example: `v=spf1 include:_spf.mailhost.com ~all`
- `include:` also allow the IPs listed by that provider
- `-all` hardfail (reject unlisted senders)
- `~all` softfail (accept but mark suspicious)
- `?all` neutral
- `+all` allows everyone (worthless)

## Pentest checks
No DMARC, or SPF with `~all` / `?all` and no enforcing DMARC policy, means spoofed mail as that domain can land in inboxes. A standard phishing-assessment check.