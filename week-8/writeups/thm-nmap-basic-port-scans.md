# TryHackMe: Nmap Basic Port Scans

**Room:** https://tryhackme.com/room/nmap01

**Goal:** Understand port states and the three core scan types (TCP Connect, TCP SYN, UDP), plus how to tune scope and speed.

**Commands used:**
```
nmap -sT MACHINE_IP                       # TCP Connect - completes handshake
sudo nmap -sS MACHINE_IP                  # TCP SYN - half-open, needs root
sudo nmap -sU --top-ports 10 MACHINE_IP   # UDP, top 10 ports
nmap -T4 -p- MACHINE_IP                   # all ports, aggressive timing
```

**Output:** Confirmed the six Nmap port states (open, closed, filtered, unfiltered, open|filtered, closed|filtered). UDP port 53 came back open, 161 closed, closed UDP gets an ICMP unreachable, open UDP often gets no response at all, which is the main point of UDP scanning.

**Screenshot:** 
![Room completed](../findings/thm-rooms/nmap-live-host-discovery.png)

**What I learned:**
- TCP Connect is noisier (full handshake, logged) but doesn't need root; SYN scan is the usual default once you have root.
- UDP scanning is slow and ambiguous by nature, absence of a response is not proof of "open."
- Timing templates (`-T0`-`-T5`) and `--min-rate`/`--max-rate` trade speed against accuracy and detectability.

### How this shows up in my lab
- `sudo nmap -sS -p- 192.168.98.133` is literally Task 1's command against Metasploitable 2, this room is the direct prep for that.