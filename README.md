# Doomsday: 1 — VulnHub CTF Writeup

## Name and Class
Ain Hana L01 b03

## Target
Target 1: 192.168.56.105 (Doomsday CTF Control Server)
Target 2: 192.168.56.107 (Doomsday CTF Doomsday Server — firewalled, not directly reachable from the host as intended by the lab design)
Platform: VirtualBox, Host-only Network (192.168.56.0/24)
Attacker machine: Kali Linux (192.168.56.102)

## Methodology
Nmap for port scanning and service enumeration, Gobuster for directory enumeration, manual SQL Injection testing, John the Ripper for password cracking (MD5 hashes and ZIP archive encryption), POP3 mailbox enumeration, PDF/binary analysis, and web source code disclosure via SQL injection.

## Step 1: Reconnaissance
Confirmed the target was alive with ping, then ran a full port and service scan.

Command:
`nmap -sC -sV -p- 192.168.56.105`

Result:
- Port 22: SSH (OpenSSH 7.9p1, Debian)
- Port 80: HTTP (Apache 2.4.38) — page titled "The Stheno Corporation"
- Port 110: POP3 ("POP3 server ready")
- Port 30109: unknown custom service, responded with "Verison Out Of Date" to arbitrary input

![nmap scan](01_nmap_scan.png)

Attempted to reach the second target, 192.168.56.107, but it was unreachable from the attacker machine (100% packet loss on ping). This matches the lab's documentation, which states this is intended behaviour due to firewall rules.

## Step 2: Web Enumeration
Visited http://192.168.56.105 and inspected the page source. The page displayed a countdown timer themed around a "Doomsday Device." The page source revealed a `/resources/` directory containing `countdown.js`, `FONT.otf`, and `LED.ttf`. Reviewing `countdown.js` confirmed the countdown logic runs entirely client-side (a hidden input field holds the remaining seconds, decremented by JavaScript), with no server-side validation.

Ran Gobuster to enumerate hidden directories:
`gobuster dir -u http://192.168.56.105 -w /usr/share/wordlists/dirb/common.txt -x php,txt,html`

Result: discovered `/login`, `/phpmyadmin`, `/flag.php`, `/resources`, and `/javascript`. `flag.php` returned "CTF has not been completed yet, keep going and check back here later."

![gabuster](02_gabuster.png)

## Step 3: SQL Injection — Authentication Bypass
The login form at `/login/` (POST to `index.php`, fields `username` and `password`) was vulnerable to classic SQL Injection. Submitting the payload below in the Username field bypassed authentication entirely:

`admin' OR '1'='1`

This logged in as an account with Account Type: Administrator, which exposed a "Query Email" search function (POST field `qUser`) not available to lower-privilege accounts.

![sqli_login_bypass](03_sqli_login_bypass.png)

## Step 4: UNION-Based SQL Injection — Data Extraction
The "Query Email" function on the Administrator account was vulnerable to UNION-based SQL Injection, allowing extraction of arbitrary data from the backend MySQL database.

Confirmed the query returned exactly one column:
`admin' UNION SELECT 1-- -`

Extracted the current database name:
`admin' UNION SELECT database()-- -`
Result: `users`

Extracted the table name:
`admin' UNION SELECT group_concat(table_name) FROM information_schema.tables WHERE table_schema='users'-- -`
Result: `users`

Extracted column names:
`admin' UNION SELECT group_concat(column_name) FROM information_schema.columns WHERE table_name='users'-- -`
Result: `USER, CURRENT_CONNECTIONS, TOTAL_CONNECTIONS, username, password, accountType, email`

Extracted all usernames and password hashes in one query:
`admin' UNION SELECT group_concat(username,0x3a,password SEPARATOR 0x0a) FROM users-- -`

This returned 8 username:MD5-hash pairs (SOP, ella, cory, robert, jason, james, christopher, admin).

![union_injection](04_union_injection.png)

## Step 5: Password Cracking (MD5 Hashes)
Used John the Ripper with the rockyou.txt wordlist against all 8 extracted hashes.

Command:
`john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt all_hashes.txt`

Result: one password was recovered — `dexter`. Confirmed by hashing the candidate manually (`echo -n "dexter" | md5sum`) and matching it to the hash belonging to user **robert**.

Credentials obtained: `robert : dexter`

![john_crack](05_john_crack.png)

## Step 6: Authenticated Web Access
Logged into `/login/` using `robert:dexter`. This account had Account Type: Software Engineer, with access to a "Download Stheno Development Package" button, linking to a randomly-named directory (`/login/A4YzJuxf6RxxNQF9/SthenoDev.zip`). Downloaded the package (SthenoDev.zip, ~47MB).

![web_login_robert](06_web_login_robert.png)

## Step 7: POP3 Mailbox Enumeration
With valid credentials (`robert:dexter`), authenticated to the POP3 service on port 110 and retrieved all 8 messages in the mailbox.

Commands:
```
nc 192.168.56.105 110
USER robert
PASS dexter
RETR 1
RETR 2
...
RETR 8
```

Key findings from the mailbox:
- A door code was disclosed: `7589`
- A temporary login password for robert was disclosed: `E3!fBv$3`
- The password for SthenoDev.zip was disclosed in plaintext: `5Ve4QVgqrtmCbBfwWDh6QyTz3baLf6`

![pop3_messages](07a_pop3_messages.png)
![pop3_messages](07b_pop3_messages.png)

## Step 8: Extracting the Password-Protected ZIP
SthenoDev.zip was AES-encrypted and password-protected. Rather than brute-forcing it (which was attempted first with John the Ripper and did not complete within a feasible timeframe), the password disclosed via POP3 enumeration (Step 7) was used directly.

Command:
`7z x SthenoDev.zip -o./SthenoDev_extracted`
(password: the one recovered from the mailbox)

Result: three files extracted — `Project Atlas.pdf`, `STHENODEV.mp4`, and `SthenoDevTool` (an ELF 64-bit executable).

![zip_extraction](08_zip_extraction.png)

## Step 9: Analysis of Project Atlas.pdf
The PDF documented the fictional "Project Atlas" — the architecture of an embedded flight-control system comprising three components: an LLC (Low-Level Controller), a Main Controller, and a CES (Customer Entertainment System). It detailed a file-based interface (via the fstream library) exposing sensor/actuator endpoints such as CLOCK, FLIGHTPLAN, RQTHURST, RQX/RQY/RQZ, and TEMPRQ — implying the Main Controller could potentially be manipulated through this interface. It also referenced a "Stheno Development Environment" accessible via the SthenoDevTool binary, and a code-push process requiring admin review.

![pdf_atlas](09_pdf_atlas.png)

## Step 10: Binary Analysis of SthenoDevTool
Ran the binary to inspect its usage:
`./SthenoDevTool` → Usage: `devTool [mode] [ip]`, with modes `-s` (Server) and `-c` (Client).

Running client mode against the target (`-c 192.168.56.105`) returned a hardcoded-looking message: "Sorry but connecting with the client has been disabled until further notice - admin: Success."

Used `strings` on the binary to investigate further:
`strings SthenoDevTool | grep -i -E "ip|port|192.168|pass|admin|enable|disable"`

This revealed references to an approval system ("Account Approved By Admin" / "Account Not Approved By Admin"), a `users.txt`-based authentication file (format `username:password`), and admin contact details (`admin@stheno.org`).

Running the tool in server mode (`-s`) on the attacker machine auto-generated a `users.txt` file with a default account (`default:123456789+0`). Adding a custom entry (`robert:E3!fBv$3`, using the temporary password from Step 7) and reconnecting with client mode against this local server still produced the same "disabled" message, and server-side logs showed the connection was registered ("Initialising Client Class...", "CALLED my client is: 4"), confirming the client does reach the network layer, but the "disabled" response appears to be returned unconditionally regardless of credentials supplied.

Further `strings` analysis of the challenge-response sequence revealed an interactive menu embedded in the binary (Login / Create Account / Disconnect), suggesting a fuller protocol exists but was not successfully reached in this build, consistent with the binary's own disclosed warning: "THIS IS A W.I.P BUILD EXPECT ISSUES AND REPORT BUGS TO admin@stheno.org"

Attempted further investigation with `strace`/`ltrace` to trace exact network payloads, but neither tool was available on the attacker machine and could not be installed due to no internet access on the isolated host-only network. Also searched the binary for environment-variable overrides or debug/bypass flags; none were found.

![sthenodevtool_binary](10_sthenodevtool_binary.png)

## Step 11: Source Code Disclosure via SQL Injection
Leveraged the same UNION-based injection with MySQL's `LOAD_FILE()` function to read the web application's own PHP source code directly from the Administrator account's "Query Email" function:

`admin' UNION SELECT LOAD_FILE('/var/www/html/login/index.php')-- -`

This succeeded and disclosed the full PHP source, revealing:
- The authentication logic (MD5-hashed password comparison against the `users` table)
- The account-type routing logic (accountType -1 = SOP, 1 = Admin, 2 = Developer, with SQL-driven conditional display)
- Confirmation that `qUser` is the injectable parameter used throughout Steps 3–4

Attempted to escalate this file-read primitive to a file-write primitive (to drop a PHP webshell via `INTO OUTFILE`) to attempt a pivot toward 192.168.56.107, but this was unsuccessful — `@@secure_file_priv` returned NULL, and `INTO OUTFILE` attempts (to both `/var/www/html/` and `/tmp/`) consistently failed, indicating file-write via MySQL was disabled at the server configuration level even though `LOAD_FILE()` (read) still functioned.

![loadlife_sourcecode](11_loadfile_sourcecode.png)

## Flag
Not obtained within the time available for this submission. The investigation reached a point of strong access (database enumeration, cracked credentials, mailbox compromise, source code disclosure) but did not identify the final pivot required to reach 192.168.56.107 or trigger the "disable the doomsday device" condition described in the challenge brief.

## Limitations and Analysis
This box proved considerably more involved than a typical single-vulnerability CTF target. Several technical obstacles were encountered:

1. Password cracking via `hashcat` repeatedly caused the attacker VM to become unresponsive, likely due to OpenCL/GPU driver issues inside a VirtualBox guest. This was mitigated by switching to `john` (John the Ripper), which does not rely on GPU acceleration and proved stable, though considerably slower for the ZIP archive's PBKDF2-based encryption — this is why the mailbox-disclosed password was used instead of a brute-force result.

2. The custom `SthenoDevTool` binary and its associated protocol on port 30109 appear to be a partially-implemented ("W.I.P.") feature based on the binary's own debug strings. Despite confirming genuine network-level client-server communication (via server-side connection logs), the expected Login/Create Account menu was never successfully reached interactively, and the "disabled" response appeared to be unconditional rather than credential-dependent.

3. SQL Injection via `LOAD_FILE()` succeeded for reading files, demonstrating the database account had the `FILE` privilege, but `INTO OUTFILE` writes were blocked, preventing an easy pivot to a PHP webshell and full remote code execution on 192.168.56.105 — and therefore access toward the firewalled 192.168.56.107 target.

4. The second target machine (192.168.56.107) was never directly reached, consistent with the lab's stated design, but no successful pivot path through 192.168.56.105 was found within the time available.

Overall, the engagement demonstrated a full exploitation chain from initial reconnaissance through authentication bypass, privilege-driven data exfiltration, credential cracking, mailbox compromise, and source code disclosure — but fell short of full compromise and flag retrieval.
