# Week 7: Burp Suite Web Application Testing

**Program:** DG Interns Hub Cybersecurity Internship 

**Intern:** Chukwu PraiseGod 

**Submission date:** 06 December, 2026

## Summary
This week focused on manual web application testing using Burp Suite Community Editisson, targeting OWASP Juice Shop and DVWA in an isolated VMware lab (192.168.98.0/24). Work covered proxy interception, site mapping, manual vulnerability testing with Repeater/Intruder, directory discovery with ffuf, and a formal VAPT-style report.

## Folder structure

```text
Week 7/
├── Notes/                       8 theory Q&A files
├── Writeups/                    9 lab writeups (PortSwigger x8, THM x1)
├── Findings/
│   └── Burp Screenshots/        Proxy, Repeater, Intruder, site map, ffuf/gobuster screenshots
├── VAPT Report/                 12–15 page PDF + 8–10 slide deck
├── Cheat Sheet/                 HTTP header/status code cheat sheet
├── Week7-Summary-Report.pdf     weekly overview
├── Week7-Overview.pptx          weekly overview deck
└── README.md                    this file
```


## What I did
- Set up Burp Suite Community, FoxyProxy, and the Burp CA certificate; intercepted the DVWA login request.
- Mapped Juice Shop and DVWA manually (site map, endpoints, parameters, cookies, headers); TestPHP was unreachable during testing (documented as unavailable, substituted DVWA for the second site-map target).
- Confirmed 6 vulnerabilities across both targets using Repeater and Intruder, each scored with CVSS 3.1.
- Ran directory discovery with ffuf (SecLists wordlists) against Juice Shop and DVWA; filtered false positives from Juice Shop's single-page-app wildcard behavior; found an exposed `.git` folder on DVWA.
- Completed 8 PortSwigger labs (one extra beyond the required 2 access-control labs) and the TryHackMe Burp Suite: Repeater room.

## Key findings
| # | Target | Finding | CVSS 3.1 |
|---|---|---|---|
| 1 | Juice Shop | SQL injection → authentication bypass (admin takeover) | 9.1 Critical |
| 2 | Juice Shop | IDOR on basket endpoint | 7.1 High |
| 3 | Juice Shop | Admin config accessible without authentication | 5.3 Medium |
| 4 | DVWA | SQL injection (login ID parameter) | 6.5 Medium |
| 5 | DVWA | Reflected XSS | 5.7 Medium |
| 6 | DVWA | Predictable/weak session ID | 6.5 Medium |

Full details, evidence, and remediation guidance are in [Week7-VAPT-Report](./VAPT-report/Week7-VAPT-Report.pdf)

## Tools used
Burp Suite Community, FoxyProxy, ffuf, SecLists, PortSwigger Web Security Academy, TryHackMe.

## Notes
- TestPHP (the brief's third practice target) was unreachable from both the lab and host machine during testing; DVWA was used as a substitute for the second manual site-mapping target.
- All lab credentials, session tokens, and config secrets are redacted/blurred in published screenshots.
- Drafts were rewritten in my own words before submission; no flags, passwords, or room answers are included in any published file.

## LinkedIn
- Concept post: "Five things Burp Repeater teaches you about how websites trust user input" - https://lnkd.in/p/etnydnCT

- Weekly post: findings summary with MITRE ATT&CK mapping and CVSS scores, tagging DG Interns Hub - https://lnkd.in/p/egWUh4KH