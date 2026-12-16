- SQLi = we can mess with the SQL query the app sends to its database, by injecting our own input into it
- Impact: read data we shouldn't see, modify/delete data, sometimes escalate to compromising the server itself, or DoS

---
## How to Detect It
- Submit a single quote `'` first, see if it throws an error or breaks the page (classic first test)
- Try payloads that evaluate to the same value vs a different value, compare the responses
- Boolean test: `OR 1=1` vs `OR 1=2`, compare responses (true condition usually returns more/different data)
- Time-based: a payload that makes the query sleep/delay, measure response time instead of content (useful when the page shows nothing different, aka blind SQLi)
- OAST (out-of-band): payload triggers a DNS/HTTP callback to our own server — useful when neither the response nor timing shows anything (fully blind)

---
## Where SQLi Can Happen (not just the obvious WHERE clause)
- `WHERE` clause of a `SELECT` (most common, the one everyone checks first)
- `UPDATE` statements — in the values being set OR the `WHERE` clause
- `INSERT` statements — in the values being inserted
- `SELECT` — inside the table/column name itself, or inside `ORDER BY`
- Worth remembering: don't only test search boxes/login forms, test EVERY input, since the query might be built in a place we don't expect

---
## Example: Retrieving Hidden Data (comment trick)
- App builds this query from a URL param:
	- [https://site.com/products?category=Gifts](https://site.com/products?category=Gifts)  
	-> SELECT * FROM products WHERE category = 'Gifts' AND released = 1
- `released = 1` is hiding unreleased products from us

**Comment out the rest of the query** — `--` is a SQL comment, everything after it gets ignored
- [https://site.com/products?category=Gifts'--](https://site.com/products?category=Gifts%27--)  
-> SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
- `AND released = 1` is now commented out, so unreleased products show too

**Pull everything, even categories we don't know exist**
- `1=1` is always true, so the OR makes the whole WHERE clause match every row

---
## Careful with `OR 1=1`
- If the same injectable input gets reused elsewhere in the app for an `UPDATE` or `DELETE` query (not just `SELECT`), `OR 1=1` there means "match every row" — could wipe/overwrite data we didn't mean to touch. Test read-only payloads first, be careful before assuming a payload is "safe" just because it looked harmless on a SELECT.