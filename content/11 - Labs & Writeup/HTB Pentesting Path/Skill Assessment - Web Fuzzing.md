# What we know 

![[Screenshot 2026-12-06 at 2.17.14 PM.png]]

# Refer all here [[Web Fuzzing with Ffuf]]

![[Screenshot 2026-12-07 at 1.11.24 AM.png]]

- When you start the machine you got this like its ip:port 
- We wont be the same but it looks like this.
- If you try to visit the page most likely you cant. So before anything. Add this to our `/etc/hosts`

```bash
sudo nano /etc/hosts

154.57.164.81   academy.htb
```


---
# Question 1
`Run a sub-domain/vhost fuzzing scan on '*.academy.htb' for the IP shown above. What are all the sub-domains you can identify? (Only write the sub-domain name)`

- So we need to find a sub-domain or vhost. 
- Do take note the wordlist location might be differ from mine. if you dont know where is yours. Just use `locate`
- Just to shorten it. I tried Fuzz for subdomain. I find nothing so straight to the point. It was Vhost Fuzzing

```bash
locate subdomains-top1million-5000.txt
/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:43197/ -H "Host: FUZZ.academy.htb" -fs 985

# Example output

test                    [Status: 200, Size: 0, Words: 1, Lines: 1, Duration: 297ms]
archive                 [Status: 200, Size: 0, Words: 1, Lines: 1, Duration: 217ms]
faculty                 [Status: 200, Size: 0, Words: 1, Lines: 1, Duration: 217ms]
```
- Now we add these vhost into our `etc/hosts`

```bash
sudo nano /etc/hosts

154.57.164.81   academy.htb archive.academy.htb test.academy.htb faculty.academy.htb
```

---
# Question 2 
`Before you run your page fuzzing scan, you should first run an extension fuzzing scan. What are the different extensions accepted by the domains?`

- Now we need to find extension for this question
- Most webpage use index as extension so we will try to fuzz using index as a file

```bash
locate web-extensions.txt 
/usr/share/seclists/Discovery/Web-Content/web-extensions.txt

ffuf -w /usr/share/seclists/Discovery/Web-Content/web-extensions.txt -u http://archive.academy.htb:43197/indexFUZZ 

ffuf -w /usr/share/seclists/Discovery/Web-Content/web-extensions.txt -u http://test.academy.htb:43197/indexFUZZ 

ffuf -w /usr/share/seclists/Discovery/Web-Content/web-extensions.txt -u http://faculty.academy.htb:43197/indexFUZZ 
```

- This one you need to test all 3 vhost. To see all the answer

---
# Question 3
`One of the pages you will identify should say 'You don't have access!'. What is the full page URL?`

- For this we need to find a page that say 'You don't have access!'
- Now our problem is we dont know the page name and dont even know its directories.
- So we need to do `recursion`
- Once we find something, we need to look inside of it and try that directories also

```bash
locate DirBuster-2007_directory-list-2.3-small.txt
/usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-small.txt

ffuf -w /usr/share/dirbuster/wordlists/directory-list-2.3-small.txt:FUZZ -u http://faculty.academy.htb:43197/FUZZ -e .php7,.php,.phps -recursion -recursion-depth 1 -fw 1 -fc 403

# fw and fc just a filter i apply to remove noise. fw remove everything that give only 1 word and fc remove everything with 403 code response

# Example Output
courses                 [Status: 301, Size: 337, Words: 20, Lines: 10, Duration: 201ms]
[INFO] Adding a new job to the queue: http://faculty.academy.htb:43197/courses/FUZZ

[INFO] Starting queued job on target: http://faculty.academy.htb:43197/courses/FUZZ

linux-security.php7     [Status: 200, Size: 774, Words: 223, Lines: 53, Duration: 211ms]
```

- This one i already test all the vhost so to make it easier. I just show the one that we need.
- To test if its the one or not. we can visit it http://faculty.academy.htb:43197/courses/linux-security.php7
- If it say you dont have access then you got it

---
# Question 4
`In the page from the previous question, you should be able to find multiple parameters that are accepted by the page. What are they?`

- Now we need to find the multiple parameters accepted by the page
- We need to do parameter Fuzzing for this

```bash
locate burp-parameter-names.txt                                           
/usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt

ffuf -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://faculty.academy.htb:42700/courses/linux-security.php7 -X POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded' -fs 774

# We specify the request we want which is POST
# -d we define the POST payload data is
# -H then we add the required HTTP header for our POST request

# Example output

user                    [Status: 200, Size: 780, Words: 223, Lines: 53, Duration: 164ms]
username                [Status: 200, Size: 781, Words: 223, Lines: 53, Duration: 167ms]
:: Progress: [6453/6453] :: Job [1/1] :: 240 req/sec :: Duration: [0:00:28] :: Errors: 0 ::
```

---
# Question 5
`Try fuzzing the parameters you identified for working values. One of them should return a flag. What is the content of the flag?`

- For starter we need to find the key first. 
- We can use `rockyou.txt` for this
- Then we can curl to look at it

```bash
locate rockyou.txt
/usr/share/seclists/Passwords/Leaked-Databases/rockyou.txt.tar.gz
/usr/share/wordlists/rockyou.txt

ffuf -w /usr/share/wordlists/rockyou.txt:FUZZ -u http://faculty.academy.htb:42700/courses/linux-security.php7 -X POST -d 'username=FUZZ' -H 'Content-Type: application/x-www-form-urlencoded' -fs 781

# Example Output
harry                   [Status: 200, Size: 773, Words: 218, Lines: 53, Duration: 182ms]

curl http://faculty.academy.htb:42700/courses/linux-security.php7 -X POST -d 'username=harry' -H 'Content-Type: application/x-www-form-urlencoded'
```
