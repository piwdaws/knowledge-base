# LDAP, Active Directory and Kerberos

## LDAP
- **Protocol** for querying and modifying a **directory** (a lookup-optimized database, like a phonebook organized as a tree)
- Ports: **389** (plain), **636** (LDAPS, TLS), **3268 / 3269** (AD Global Catalog)
- Port 389 in an nmap scan is a strong hint of a domain controller

## Active Directory (AD)
- Microsoft's **directory service**: users, groups, computers, policies for a Windows network
- LDAP is **one protocol used to talk to it** (mostly lookups; a "bind" can also verify a username/password)
- AD authentication mainly uses **Kerberos**

## Anonymous bind
Query with no login. If allowed, it can reveal users, groups, computers, password policy, and the **description** field (admins sometimes leave passwords there). This is the **enumeration** stage: collect valid usernames and high-value groups (e.g. Domain Admins) before attacking. Many modern domains restrict it, so when it works it's a finding. Same pattern as an SMB null session.

## Kerberos
- Port **88**. Three parties: **client**, **KDC** (on the domain controller, has the **AS** and **TGS**), and the **service server**
- Flow:
  1. Client authenticates to the **AS** and gets a **TGT** (Ticket Granting Ticket)
  2. Client presents the TGT to the **TGS** and gets a **service ticket** for one service (file share, printer, ...)
  3. Client presents the service ticket to the service
- Why the TGT: the password is verified once and never sent over the network. The cached TGT (about 10 hours) proves identity for everything afterwards.
- Tickets are encrypted with keys derived from passwords, so they can be cracked **offline** (no lockouts, no alerts on the target).

## Attack preview 
- **Kerberoasting:** any authenticated domain user can request service tickets for service accounts, then crack the encrypted part offline
- **AS-REP roasting:** similar offline cracking against accounts with Kerberos pre-authentication disabled