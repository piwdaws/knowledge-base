- Goal: find directories/files/pages that aren't linked anywhere on the site, by trying a big wordlist against the URL
- `FUZZ` is just a placeholder keyword — put it wherever in the URL you want the wordlist to be tried

---
## Directory Fuzzing
```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://<target>/FUZZ
```
- A 200/301/302/403 hit = something real exists there, even an empty-looking page (no 404 means it's not nothing)
- `-t 200` goes faster but risks DoSing the target or our own connection — don't crank threads up on someone else's box without reason

---
## Finding the Extension (before page fuzzing)
- Guessing from server type (Apache→.php, IIS→.aspx) isn't reliable, fuzz for it instead
- Fuzz the extension on a file we're confident exists (`index.*`)
```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://<target>/blog/indexFUZZ
```
- The wordlist already includes the dot, so don't add one yourself before FUZZ
- A 200 response on a real extension (e.g. `.php`) confirms what the site runs on

---
## Page Fuzzing (once extension is known)
```bash
ffuf -w directory-list-2.3-small.txt:FUZZ -u http://<target>/blog/FUZZ.php
```
- Same wordlist as directory fuzzing works fine here, just appended with the extension

---
## Recursive Fuzzing (automate directory → subdirectory → file, all in one command)
```bash
ffuf -w directory-list-2.3-small.txt:FUZZ -u http://<target>/FUZZ -recursion -recursion-depth 1 -e .php -v
```
- `-recursion` = when a new directory is found, automatically fuzz inside it too
- `-recursion-depth 1` = only go one level deep (main dir → its direct subdirs, not sub-sub-dirs) — **always set a depth**, an unbounded recursive scan on a deep site tree can run forever
- `-e .php` = append this extension automatically, so files get caught in the same pass as directories
- `-v` = show full URLs in output, otherwise hard to tell which file belongs to which directory
- Takes much longer and sends way more requests (wordlist effectively tried twice: with and without the extension) — worth it only once you have a sense of the site's structure; for a quick first pass, plain directory fuzzing is faster

See [[VHost Enumeration]] for using ffuf/gobuster against virtual hosts instead of paths — same tool, different fuzzing target.

---
## Sub-domain Fuzzing (public DNS)
- Put FUZZ where the subdomain goes in the URL itself
```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.inlanefreight.com/
```
- Only finds subdomains with a PUBLIC DNS record — a `.htb` lab domain or an internal-only subdomain won't show up this way, even if it exists, because ffuf is really asking public DNS, not the server

---
## VHost Fuzzing (find subdomains with NO public DNS record, same IP)
- A VHost = a different site served off the SAME IP, told apart only by the `Host:` header in the request — may or may not have public DNS
- Fuzz the `Host:` header itself instead of the URL:
```bash
ffuf -w subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:PORT/ -H 'Host: FUZZ.academy.htb'
```
- **Every result will show 200**, because the URL itself is always valid — we're not testing if the request works, we're testing if the RESPONSE CONTENT changes (a real VHost serves a different page)
- Find the "wrong answer" baseline size first (test one random/fake name), then filter it out:
```bash
ffuf -w subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:PORT/ -H 'Host: FUZZ.academy.htb' -fs 900
```
- Whatever's left after filtering = genuinely different VHosts
- Don't forget to add any VHost we confirm to `/etc/hosts` before visiting it in a browser
- Once we land a new VHost, recursive-scan it like any other site — it's a separate target with its own structure

---
## Parameter Fuzzing — GET
- Fuzz the parameter NAME, not value, when a page looks blocked/empty with no obvious reason (no login, no cookie — maybe it needs a specific param)
```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://target/admin.php?FUZZ=key -fs <baseline-size>
```
- Again, filter out the common/default response size first, same idea as VHost fuzzing

---
## Parameter Fuzzing — POST
- POST data isn't in the URL, so fuzz the `-d` body instead, and set the method + content-type:
```bash
ffuf -w burp-parameter-names.txt:FUZZ -u http://target/admin.php -X POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded' -fs <baseline-size>
```
- PHP only accepts `application/x-www-form-urlencoded` for POST data, set that header or PHP won't parse it
- Once we find a real parameter name, test it manually with curl to see the actual error/response:
```bash
curl http://target/admin.php -X POST -d 'id=key' -H 'Content-Type: application/x-www-form-urlencoded'
```

---
## Value Fuzzing (once we know the parameter name, now guess its value)
- No premade wordlist usually fits a custom parameter — build one ourselves
- Guessable pattern (e.g. `id` is probably numeric/sequential):
```bash
for i in $(seq 1 1000); do echo $i >> ids.txt; done
```
```bash
ffuf -w ids.txt:FUZZ -u http://target/admin.php -X POST -d 'id=FUZZ' -H 'Content-Type: application/x-www-form-urlencoded' -fs <baseline-size>
```
- Same filtering approach throughout this whole fuzzing chain: find the "normal/wrong" response first, filter it out, whatever survives is the lead worth checking manually

**Why fuzzing parameters matters beyond just finding them**: an unpublished parameter found this way is usually less tested/secured than the "official" ones — treat it as a prime target for injection, IDOR, etc. in other modules, not just a box to tick off here.