- Pure brute-force subdomain enumeration using our own resolver list — good for internal engagements with no internet access
```bash
echo "ns1.target.com" > resolvers.txt
./subbrute.py target.com -s names.txt -r resolvers.txt
```
See [[Attacking DNS]]