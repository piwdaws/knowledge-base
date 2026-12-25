# What we know
- The lab got blind SQL Injection vulnerability
- The app use tracking cookie to `perform SQL query`
- Since the query is executed synchronously, it is possible to trigger conditional time delays to infer information
- Contain a different table named `users` with column named `username` and `password`
- We need to exploit and get the `administrator`password
- Check [[SQL Injection Cheat Sheet]] unconditional time delay

# Checking timebased SQL injection

- Start your burpsuite and intercept the main page traffic by reloading the page
- Send the intercept traffic to Repeater

![[Screenshot 2026-12-17 at 11.22.31 AM.png]]

- We discover the trackingID. Change its value into 

```bash
# x' to close the query early
# We use + as space substitute because of URL encoding
# The query means runs conditional check when 1=1 (True) go to sleep for 10 sec if not True go sleep for 0 sec
# -- then we comment the rest of the query
x'%3BSELECT+CASE+WHEN+(1=1)+THEN+pg_sleep(10)ELSE+pg_sleep(0)+END--;

```

![[Screenshot 2026-12-17 at 11.30.12 AM.png]]

- Click Send. If the request got delay to load. We confirmed our payload is working and confirmed the SQL injection time based.