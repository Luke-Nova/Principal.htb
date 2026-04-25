# Principal.htb
HackTheBox Principal machine walkthrough — network scanning, directory enumeration and web application analysis

# Principal.htb — HackTheBox Walkthrough

**By:** Victor Gideon  
**Target IP:** 10.129.242.86  
**Platform:** HackTheBox  

---

## What is this project?
This is a penetration test (ethical hacking exercise) on a HackTheBox machine called Principal.
The goal was to find security weaknesses and gain access to the machine by identifying 
open ports, hidden web pages, and vulnerabilities in the web application.

---

## Tools Used
- **Nmap** — network scanner to find open ports
- **Gobuster** — directory brute forcing to find hidden pages
- **ffuf** — deeper web fuzzing
- **curl** — fetching web content from the terminal
- **grep** — searching through files for specific information
- **Burp Suite** — intercepting and analyzing web requests
- **Python3** — running the exploit script

---

## How did I attack it?

**Step 1 — Reconnaissance**  
Used Nmap to scan the machine and discovered two open ports: SSH (port 22) 
and a web application (port 8080). The scan also revealed the server was running 
pac4j-jwt version 6.0.3.

**Step 2 — Finding Hidden Pages**  
Used Gobuster and ffuf to brute-force directories and discovered a dashboard 
page and a JavaScript file at /static/js/app.js.

**Step 3 — Reading the JavaScript**  
Used curl and grep to analyze the JavaScript file and found the /api/auth/jwks 
endpoint which exposes the server's public encryption key.

**Step 4 — Bypassing Login**  
The server was vulnerable to CVE-2026-29000 — a flaw in pac4j-jwt v6.0.3 where 
an unsigned inner JWT is trusted if wrapped in a valid JWE envelope. I used the 
server's own public key to create a forged token claiming admin identity. 
The server accepted it without verifying the signature.

**Step 5 — Finding the Password**  
With admin access, I queried the /api/settings endpoint which leaked a plaintext 
password stored in the application configuration.

**Step 6 — SSH Access & Flag**  
Used the discovered password to SSH into the machine as the svc-deploy user 
and retrieved the flag.

---

## What I Found

| | |
|---|---|
| **Vulnerability** | CVE-2026-29000 — pac4j-jwt v6.0.3 signature bypass |
| **Password Found** | D3pl0y_$$H_Now42! |
| **Flag** | e715ef4f9197f9be15aebf6087caafb5 |

---

## What Should Be Fixed?
- Update pac4j-jwt to the latest patched version
- Never store passwords in API accessible configuration
- Hide framework version from HTTP response headers
- Restrict sensitive API endpoints from authenticated users
