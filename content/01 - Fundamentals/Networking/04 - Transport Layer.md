# Transport layer

## TCP teardown
1. FIN (side A)
2. ACK (side B)
3. FIN (side B)
4. ACK (side A)

Middle two often merge into FIN-ACK. Either side can start. After the last ACK, the closing side sits in **TIME_WAIT** (about 1-2 min) so old packets expire and a lost final ACK can be re-answered.

## FIN vs RST
- **FIN**: graceful close
- **RST**: abrupt abort, no ack needed, unsent data lost. Also the reply from a closed port.

## UDP
No handshake, no guaranteed delivery, no ordering, no retransmission, no congestion control. Fast and low overhead. Used by DNS, DHCP, video calls.

## Connections
A connection is identified by 4 values: **source IP, source port, destination IP, destination port.** The source port is a random **ephemeral port** (usually above 32768), which is how two tabs to the same site stay separate. Firewalls track state the same way.

## Port states (SYN scan, `nmap -sS`)
| Reply to SYN | State |
|---|---|
| SYN-ACK | **open** |
| RST | **closed** |
| nothing | **filtered** (probably firewall; nmap retries) |

A SYN scan never completes the handshake (client sends RST after the SYN-ACK). Modern IDS flags this easily, so don't count on it for stealth.

## Common ports
| Port | Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 88 | Kerberos |
| 110 | POP3 |
| 139 | NetBIOS session (legacy SMB) |
| 143 | IMAP |
| 443 | HTTPS |
| 445 | SMB |
| 3389 | RDP |

139 + 445 open together usually means Windows with SMB exposed.