# TryHackMe: Nmap Live Host Discovery

**Room:** https://tryhackme.com/room/nmap01

**Goal:** Learn how Nmap identifies live hosts on a network (ARP, ICMP, TCP, UDP probes) before port scanning, and how to specify targets and subnets correctly.

**Commands used:**
```
sudo nmap -PR -sn 192.168.1.0/24      # ARP discovery (local subnet only)
sudo nmap -PE -sn 10.200.6.0/24       # ICMP Echo
sudo nmap -PS -sn 10.200.6.0/24       # TCP SYN ping
sudo nmap -PA -sn 10.200.6.0/24       # TCP ACK ping
sudo nmap -PU -sn 10.200.6.0/24       # UDP ping
nmap -sL 192.168.1.0/24               # list targets only, no scan
```

**Output:** ARP replies confirmed live hosts on the local segment; ICMP/TCP/UDP probes were needed as alternatives where ARP doesn't apply (different subnet) or where ICMP is filtered. Closed-port TCP/UDP responses (RST, ICMP unreachable) still proved a host was alive even with no open ports.

**Screenshot:** 
![Room completed](../findings/thm-rooms/nmap-live-host-discovery.png)

**What I learned:**
- Host discovery should always precede port scanning so you don't waste scan time on dead IPs.
- ARP only works on the local network segment; it can't cross routers.
- No response does not mean a host is offline, a firewall can silently drop ICMP while the host is still up.
- Privileged (`sudo`) vs unprivileged scanning changes which probes Nmap can actually send (raw SYN/ACK vs OS level connect).

### How this shows up in my lab
- `sudo nmap -PR -sn 192.168.98.0/24` from Kali (`192.168.98.130`) is my go-to first step before targeting Metasploitable 2 (`192.168.98.133`) or Ubuntu-Machine (`192.168.98.129`), both targetts are on the same host-only subnet, so ARP discovery applies directly.