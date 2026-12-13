# Task 2: Vulnerability Scan Comparison (Greenbone/OpenVAS vs Manual Enumeration using Nmap)

**Scanner:** Greenbone/OpenVAS Community 

**Target:** 192.168.98.133 

**Date:** 11 Dec 2026

**Result:** 63 findings across 18 ports, 31 distinct CVEs, severity range 10.0 (Critical) down to 2.1 (Low)

## Where OpenVAS agreed with my manual table
- vsftpd backdoor (CVE-2011-2523, 9.8) 
- Samba usermap_script (CVE-2007-2447, 6.0)
- Distccd RCE (CVE-2004-2687, 9.3)
- Java RMI (CVE-2011-3556, 7.5)
- The Ingreslock backdoor on 1524 (flagged 10.0 as "Possible Backdoor: Ingreslock") 

All matched my manual Nmap-based findings.

## Where OpenVAS found things my manual table missed
- **PostgreSQL Default Credentials** (9.0) and an active **rexec/rlogin/rsh** check; these need actual login attempts or deeper probing that a banner-only Nmap scan doesn't do.
- **TWiki, phpMyAdmin, jQuery** web-app CVEs on port 80; found by fingerprinting the actual web app behind Apache, something `-sV`/`-sC` alone doesn't dig into.
- **DRb (port 8787)** - flagged Critical (10.0) by OpenVAS; my manual table only had it as a maybe.

## Likely false positives / needs manual verification
- **UnrealIRCd Authentication Spoofing (CVE-2016-7144, 8.1)** - this CVE is from 2016 and applies to a newer UnrealIRCd branch. 

    The actual, well-documented vulnerability in *this* Metasploitable2 build is the 2010 trojaned-source backdoor (CVE-2010-2075), which OpenVAS did not surface directly. 
    
    This is a good example of a scanner matching the wrong CVE to the right service based on version-string heuristics. The real exploit path (direct backdoor trigger string on the IRC port) is different from what the scan report implies.

    ![UnrealIRCd](../findings/enumeration/false-positive-cve-2016-7144.png)

- **rexec/rlogin/rsh findings (CVE-1999-0618/0651, rated 7.5 - 10.0 Critical)** - these CVE IDs are generic placeholders meaning "this inherently risky service is present," not a specific technical flaw. OpenVAS's severity rating overstates them as if they were exploitable bugs; the real risk is the service's cleartext, trust-based design, which is better described qualitatively than with a CVSS score.

- **QWikiwiki, awiki, EasyPHP Webserver findings on port 80** - manually browsed http://192.168.98.133/ annd none of these services exist of the target host. Metasploitable2 only shipped DVWA, Mutillidae, TWiki, phpMyAdmin, and WebDAV, which confirmed these three to be signature false matches against the same Apache/PHP stack.

    ![Meta2 web services](../findings/enumeration/meta2-web-services.png)

## How this shows up in my lab
- The comparison above is exactly what Q4 (scanner false positives, authenticated vs unauthenticated scanning) is asking me to discuss, using my own two scans of 192.168.98.133 as the worked example.

## Evidence

**Feed Status - Synchronized and Current**
![Feed sync](../findings/enumeration/gvm-feed-status.png)

**OpenVas Dashboard**
![OpenVas Dashboard](../findings/enumeration/openvas-dashboard.png)

**Creating Scan Target - Metasokitable 2 (192.168.98.133)**
![Scan Target](../findings/enumeration/creating-scan-target.png)

**Creating Scan Task**
![New scan task](../findings/enumeration/creating-new-scan-task.png)

**Metasploitable 2 Vulnerability Scan Completed**
![Meta2 Scan Completed](../findings/enumeration/openvas-scan-completed.png)

**Scan Result**
![Scan result](../findings/enumeration/openvas-scan-result.png)

**Scan Result - Ports**
![Scan result](../findings/enumeration/openvas-scan-result-ports.png)

**Scan Result- CVEs**
![Scan result](../findings/enumeration/openvas-scan-result-cves.png)