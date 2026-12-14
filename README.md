# DG Interns Hub: Cybersecurity Internship

My weekly labs, notes, writeups and reports from the **DG Interns Hub** cybersecurity internship. Each week has its own folder with a README that lists everything inside it.

**Intern:** CHUKWU PRAISEGOD

**Internship Duration:** 15/10/2026 - 15/12/2026 (2 Months) 

**Links:** [LinkedIn](https://www.linkedin.com/in/chukwupg) · [Portfolio](https://chukwupg.github.io) · [Substack](https://chukwupg.substack.com)

## Progress

| Week | Focus | Folder | Status | LinkedIn post | 
|---|---|---|---|---|
| 1 | Lab setup, Linux and networking foundations | [week-1](/week-1/) | Completed | https://lnkd.in/p/eTaysRtg |
| 2 | Network Traffic Analysis, Nmap and Windows Logging | [week-2](/week-2/) | Completed | https://lnkd.in/p/eUiz8ewE |
| 3 | Endpoint logging: Sysmon, auditd and Snort | [week-3](week-3/) | Completed | https://lnkd.in/p/eviXVv_D |
| 4 | SIEM in practice: Splunk, Wazuh, log ingestion | [week-4](/week-4/)| Completed | https://lnkd.in/p/e2SesuJN |
| 5 | Phishing, malware triage, threat intelligence and incident response | [week-5](week-5/) | Completed | https://lnkd.in/p/eK8Zs4Yz |
| 6 | Web Security & VAPT Basics (DVWA, Metasploitable 2, Burp/ZAP) | [week-6](/week-6/) | Completed | https://lnkd.in/p/ee4bZW8v |
| 7 | Web Application Testing | [week-7](/week-7/) | Completed | https://lnkd.in/p/egWUh4KH
| 8 | **Capstone:** Network VAPT & Purple-Team Capstone | [week-8](/week-8/) | Completed | https://lnkd.in/p/eMz4Hk_q |


## Repository structure

```
dg-interns-hub-cybersecurity-internship/
├── README.md
├── week-1             
├── week-2
├── week-3
├── week-4
├── week-5
├── week-6
├── week-7                
└── week-8          (capstone)         
```

Each weekly folder has its own `README.md` that shows that week's structure and deliverables.

## What I've covered so far
- **Week 1:** VirtualBox home lab (Kali, Ubuntu, Windows), Linux administration and permissions, networking foundations, OverTheWire Bandit 0 to 10, 8 TryHackMe rooms.
- **Week 2:** Read TCP handshakes and Nmap scans in Wireshark, and traced Windows logons, account changes and log clearing in Event Viewer and PowerShell, all in an isolated lab.
- **Week 3:** Endpoint telemetry with Sysmon (Windows) and auditd (Linux), and Snort 3 rules mapped to MITRE ATT&CK T1046.
- **Week 4:** Built a working SIEM pipeline in Splunk (log ingestion, SPL detections, scheduled alerts, dashboarding) and documented Wazuh architecture and a custom correlation rule.
- **Week 5:** phishing header analysis, sandbox report reading, ATT&CK Navigator mapping, Atomic Red Team detection testing and incident reporting
- **Week 6:** Web application security fundamentals and VAPT methodology; OWASP Top 10, SQLi, XSS, command injection, file upload, CVSS v3.1 scoring, and the gap between automated scanning and manual testing (DVWA, Metasploitable 2, Burp/ZAP, PortSwigger, TryHackMe)
- **Week 7:** Manual web application testing with Burp Suite Community; proxy interception, Repeater, Intruder, directory discovery with ffuf, and CVSS 3.1-scored VAPT reporting.
- **Week 8 (Capstone):** Network penetration testing (Nmap, OpenVAS, Metasploit) combined with purple-team detection engineering (Snort, Splunk, Sysmon, and Auditd); attack, detect, close the gap, validate.

## Ground rules
- Free tools only.
- Notes and writeups are mine.
- No passwords, flags or room answers are published.
- All testing is done only in my own isolated lab.
