# Q2: Nmap NSE and Service/Version Enumeration - Suspected Vulnerabilities

## How scan output becomes a vulnerability list - Metasploitable 2 Case Study

1. Run `nmap -sV -sC -p- <target>` to get open ports, service names, version banners, and default NSE script output (some NSE scripts flag known CVEs directly, e.g. `vuln` category scripts).
2. For each open port, record: port, service, version string.
3. Take the exact version string and cross-reference it against known CVEs (searchsploit, CVE databases, vendor advisories), a version banner is a lead, not proof.
4. Mark whether a Metasploit module exists for that CVE (`search <service>` inside msfconsole).
5. Confirm manually (or using an automated vulnerability scanner) before treating it as a real finding. Banners can be wrong, patched-but-unchanged, or backported.

## Example: Metasploitable 2 vsftpd

- Nmap output: `21/tcp open ftp vsftpd 2.3.4`
- This exact version string is publicly known to contain an intentionally backdoored release (not a coding flaw but a compromised source tarball from 2011).
- Suspected CVE: **CVE-2011-2523**
- Metasploit module: `exploit/unix/ftp/vsftpd_234_backdoor` - confirmed a module exists before I attempt exploitation.

## How this shows up in my lab
`nmap -sV -sC -p- 192.168.98.133` from Kali is the actual command I run for Task 1; the vsftpd 2.3.4 banner is the entry that becomes my first exploitation target.