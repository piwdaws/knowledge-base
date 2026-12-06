- Fast web fuzzer, used for directory/file/vhost/parameter discovery

```bash
ffuf -w <wordlist>:FUZZ -u http://<target>/FUZZ
```
- `-w file:KEYWORD` — assigns a wordlist to a placeholder keyword, use that keyword anywhere in the URL/headers/POST data
- `-recursion` / `-recursion-depth <n>` — auto-fuzz newly found directories, always cap the depth
- `-e .ext` — append an extension to every wordlist entry
- `-mc` / `-fc` — match or filter by HTTP status code
- `-fs` — filter out responses of a given size (useful for hiding a noisy default "not found" page that returns 200)
- `-H`, `-X`, `-b`, `-d` — add headers, change HTTP method, send cookies, send POST data
- `-v` — show full URLs (needed once recursion is on, otherwise hits are hard to trace)
- `-o <file>` — save output
- `-X POST -d 'FUZZ=key'` — fuzz POST body data instead of the URL (pair with `-H 'Content-Type: application/x-www-form-urlencoded'` for PHP targets)

See [[Web Fuzzing with Ffuf]] 