# TryHackMe Writeup: Vulnversity

**Room:** https://tryhackme.com/room/vulnversity

**Goal**
Practice a full web exploitation chain: recon - directory enumeration - file upload exploitation - Linux privilege escalation via SUID.

**Commands**
```
nmap -sV MACHINE_IP
gobuster dir -u http://MACHINE_IP:3333 -w /path/to/wordlist
nc -lvnp 1234
find / -type f -perm -4000 2>/dev/null
```

**Screenshot**
![Room completed](../findings/thm-rooms/vulnversity.png)

**What I learned**
- Directory brute-forcing (Gobuster) found the file-upload page that wasn't linked anywhere on the visible site.
- The upload form only filtered by file extension, so renaming a PHP reverse shell to an allowed-looking extension got code execution.
- A reverse shell plus a Netcat listener turned a file upload bug into actual remote command access.
- `find / -perm -4000` is the standard first move for SUID-based privilege escalation, any unusual SUID binary is worth testing against GTFOBins-style abuse.
- This room is a good template for how I'll conceptually discuss Linux privesc in Notes Q5, even though I'm not exploiting privesc on Metasploitable 2 this week.