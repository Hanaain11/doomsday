# Doomsday: 1 — VulnHub CTF Writeup

## Name and Class
Hana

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

[Insert nmap screenshot here]

Attempted to reach the second target, 192.168.56.107, but it was unreachable from the attacker machine (100% packet loss on ping). This matches the lab's documentation, which states this is intended behaviour due to firewall rules.

## Step 2: Web Enumeration
Visited http://192.168.56.105 and inspected the page source. The page displayed a countdown timer themed around a "Doomsday Device." The page source revealed a `/resources/` directory containing `countdown.js`, `FONT.otf`, and `LED.ttf`. Reviewing `countdown.js` confirmed the countdown logic runs entirely client-side (a hidden input field holds the remaining seconds,
