- SQLi = we can interfere with the SQL query an app sends to its database, through input we control
- Impact: read data we shouldn't (other users' data, passwords, PII), modify/delete data, sometimes escalate to compromising the server itself or cause a DoS

## How to Detect It (test every input, not just obvious ones)
- Submit a single quote `'` first — error or anomaly is the first sign
- Try input that evaluates to the SAME value vs a DIFFERENT value, compare responses
- Boolean test: `OR 1=1` vs `OR 1=2`, compare responses
- Time-based: payload that delays the query, measure response time (for when nothing visibly changes)
- OAST (out-of-band): payload triggers a DNS/HTTP callback to our own server (for when NEITHER content nor timing shows anything — fully blind)
- Burp Scanner finds most of these automatically, worth running first before manual testing

## Where SQLi Can Occur
- `WHERE` clause of a `SELECT` (most common — most testers only check this)
- `UPDATE` — in the updated values OR the `WHERE` clause
- `INSERT` — in the inserted values
- `SELECT` — inside the table/column name itself, or inside `ORDER BY`
- Test every input, since the vulnerable query might not be where we'd expect

## The Techniques
- [[SQL Injection — Retrieving Hidden Data]] — basic comment trick on a visible query
- [[SQL Injection — Auth Bypass]] — same trick, applied to a login check
- [[SQL Injection — UNION Attacks]] — pull data from OTHER tables, when results show in the response
- [[SQL Injection — Examining the Database]] — find DB type/version, list tables/columns (do this BEFORE UNION attacks if we don't know table names)
- [[SQL Injection — Blind]] — when results/errors never show in the response at all
- [[SQL Injection — Second-Order]] — the payload is stored first, triggers later, elsewhere
- [[SQL Injection — Filter Bypass via Encoding]] — getting past a WAF/filter that blocks obvious keywords

## Careful with `OR 1=1`
- If the same injectable input gets reused elsewhere for an `UPDATE`/`DELETE` query, `OR 1=1` there means "match every row" — could wipe/overwrite data. Test with read-only payloads first.

## Prevention (reference — good to know, not the focus of these notes)
- Parameterized queries ("prepared statements") fix almost all of this — user input is bound as DATA, never concatenated into the query string
- Doesn't work for table/column names or `ORDER BY` — those need allowlisting instead
- Must be a hardcoded query string every time — never "it's probably safe so I'll concatenate this one"