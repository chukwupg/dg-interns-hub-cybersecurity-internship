# Task 1: Metasploitable 2 Full Enumeration and Suspected CVEs

**Tool used:** Nmap

**Command:** `nmap -sV -sC -p- -oN meta2-allports.txt 192.168.98.133`

**Date:** 9 Dec 2026 

**Target:** 192.168.98.133 

**Result:** 36 open TCP ports

| Port | Service | Version | Suspected CVE(s) | MSF module? |
|---|---|---|---|---|
| 21 | ftp | vsftpd 2.3.4 | CVE-2011-2523 (backdoored source tarball) | Yes - `exploit/unix/ftp/vsftpd_234_backdoor` |
| 22 | ssh | OpenSSH 4.7p1 Debian | No RCE CVE; weak/legacy ciphers only | No - auxiliary login/brute-force scanner only |
| 23 | telnet | Linux telnetd | No CVE; cleartext auth by design | No |
| 25 | smtp | Postfix smtpd | Generic STARTTLS plaintext-injection class issue (no specific exploit) | No |
| 53 | domain | ISC BIND 9.4.2 | CVE-2008-1447 (DNS cache poisoning/Kaminsky vulnerability); CVE-2009-0696 (DNS dynamic update DoS, check Ubuntu package revision) | No module identified |
| 80 | http | Apache 2.2.8 (Ubuntu) + bundled apps (TWiki, phpMyAdmin, and others) | App-level: PHP < 5.3.13 (CVE-2012-1823 etc.), TWiki (CVE-2008-5304/5305), phpMyAdmin XSS (CVE-2010-4480) | Partial - `exploit/unix/webapp/twiki_history` exists for some TWiki CVEs; `exploit/multi/http/php_cgi_arg_injection` targets CVE-2012-1823 if PHP CGI is enabled. Neither module's applicability to this exact installation is confirmed. |
| 111 | rpcbind | RPC #100000 | No direct CVE/exploit | No |
| 139/445 | netbios-ssn | Samba smbd 3.0.20-Debian | CVE-2007-2447 (usermap_script) | Yes - `exploit/multi/samba/usermap_script` |
| 512 | exec | rexec | CVE-1999-0618 (generic "service running" flag, not a technical bug) | No |
| 513 | login | rlogin | CVE-1999-0651 (same generic class) | No |
| 514 | shell | tcpwrapped (rsh) | CVE-1999-0651 (cleartext trust-based auth) | No |
| 1099 | java-rmi | GNU Classpath grmiregistry | CVE-2011-3556 | Yes - `exploit/multi/misc/java_rmi_server` |
| 1524 | bindshell | "Metasploitable root shell" | No CVE - intentional pre-planted backdoor (Ingreslock) | N/A - direct `nc 192.168.98.133 1524` drops into a root shell |
| 2049 | nfs | 2-4 | No direct exploit; info disclosure risk | No |
| 2121 | ftp | ProFTPD 1.3.1 | CVE-2009-0542 (conditional mod_sql SQL injection); CVE-2009-0543 (conditional NLS/mod_sql SQL injection). CVE-2008-4242 is reported upstream but Ubuntu identifies its packaged version as not affected. | No dedicated MSF exploit module identified for these specific CVEs; auxiliary FTP login scanners are available. |
| 3306 | mysql | MySQL 5.0.51a-3ubuntu5 | No RCE CVE; default/blank root credential is the real risk | No - auxiliary login scanner |
| 3632 | distccd | distccd v1 (GNU 4.2.4) | CVE-2004-2687 | Yes - `exploit/unix/misc/distcc_exec` |
| 5432 | postgresql | PostgreSQL 8.3.0-8.3.7 | Default credentials (postgres/postgres) is the real risk, not a CVE | No - auxiliary login scanner |
| 5900 | vnc | protocol 3.3 | Weak/no-password VNC auth | No direct exploit - `auxiliary/scanner/vnc/vnc_login` for brute force |
| 6000 | X11 | access denied | Can't confirm | - |
| 6667/6697 | irc | UnrealIRCd | CVE-2010-2075 (trojaned source code - this is the real, well-known Metasploitable2 backdoor; note it's a different issue than what OpenVAS flagged, see Task 2) | Yes - `exploit/unix/irc/unreal_ircd_3281_backdoor` |
| 8009 | ajp13 | Apache JServ Protocol v1.3 | CVE-2020-1938 (Ghostcat) is not confirmed applicable to the detected Tomcat 5.5 version; documented affected versions include Tomcat 6.x, 7.x, 8.5.x and 9.x. | Yes - `auxiliary/admin/http/tomcat_ghostcat` (CVE-2020-1938; applicability to this installation not established) |
| 8180 | http | Apache Tomcat/Coyote 5.5 | Default manager credentials, if valid | `exploit/multi/http/tomcat_mgr_upload` (needs working creds) |
| 8787 | drb | Ruby DRb RMI (Ruby 1.8) | CVE-2011-5330 (Distributed Ruby 1.8 syscall-handling vulnerability associated with remote code execution) | Yes - `exploit/linux/misc/drb_remote_codeexec` |

## How this shows up in my lab
- This is the live enumeration of my own Metasploitable2 VM (192.168.98.133, VMnet3 host-only) from Kali, the table above is what feeds Task 3's exploitation (vsftpd backdoor + Samba usermap_script) and Q9's ATT&CK mapping.

## Evidence
![Metasploitable 2 Nmap Output](../findings/enumeration/meta2-nmap-output-1.png)

![Metasploitable 2 Nmap Output](../findings/enumeration/meta2-nmap-output-2.png)

![Metasploitable 2 Nmap Output](../findings/enumeration/meta2-nmap-output-3.png)

## References

These are the sources for CVEs not found inn my enumeration and vulnerability scan report. 

BIND CVE-2008-1447 - https://ubuntu.com/security/CVE-2008-1447 

BIND CVE-2009-0696 - https://ubuntu.com/security/notices/USN-808-1

ProFTPD CVE-2009-0542 - https://security-tracker.debian.org/tracker/CVE-2009-0542 
ProFTPD CVE-2009-0543 - https://nvd.nist.gov/vuln/detail/CVE-2009-0543

ProFTPD CVE-2008-4242 - https://ubuntu.com/security/CVE-2008-4242

Tomcat Ghostcat - https://tomcat.apache.org/security-5.html

Ghostcat Metasploit module - https://www.rapid7.com/db/modules/auxiliary/admin/http/tomcat_ghostcat/ 

DRb CVE-2011-5330 - https://nvd.nist.gov/vuln/detail/CVE-2011-5330 

DRb remote code execution - https://vuldb.com/?id.201153 

Tomcat Manager upload module - https://www.rapid7.com/db/modules/exploit/multi/http/tomcat_mgr_upload/ 

