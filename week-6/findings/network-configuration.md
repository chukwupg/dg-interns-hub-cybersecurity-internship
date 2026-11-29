# Lab Network Configuration and Isolation

## Topology
| Role | Host | IP | Network |
|---|---|---|---|
| Attacker | Kali | 192.168.98.130 | Host-only, 192.168.98.0/24 |
| Target 1 | Ubuntu running DVWA | 192.168.98.129 | Host-only, 192.168.98.0/24 |
| Target 2 | Metasploitable 2 | 192.168.98.133 | Host-only, 192.168.98.0/24 |

DNS server: 192.168.98.1. Mask: 255.255.255.0. Metasploitable broadcast: 192.168.98.255.

**Evidence:**
![IP](../findings/network-configuration/meta2-ip.png)

## Verification (nmap -sV from Kali)
- DVWA: ports 22, 53, 80, 139, 445 open (Apache 2.4.66 on 80).
- Metasploitable 2: 23 open ports, including FTP, SSH, telnet, HTTP, MySQL, PostgreSQL, VNC.

**Evidence:**
![nmap scan result](../findings/network-configuration/nmap-sV.png)

## Isolation from the internet
- VMware adapter for both targets: Host-only (Custom VMnet3)
- `ping -c 3 8.8.8.8` from DVWA: `ping: connect:Network is unreachable `
- `ping -c 3 8.8.8.8` from Metasploitable 2: `ping: connect:Network is unreachable` 
- Conclusion: targets cannot reach the internet

**Evidence:**
![Network Isolated](../findings/network-configuration/network-isolated-dvwa.png)
![Network Isolated](../findings/network-configuration/network-isolated-meta2.png)

## Safety
Both targets are deliberately vulnerable and only reachable inside the lab network. They are never bridged or NATed while running.