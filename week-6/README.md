# Week 6: Web Security and VAPT Basics

**Program:** DG Interns Hub Cybersecurity Internship 

**Intern:** Chukwu PraiseGod 

**Submission date:** 29 November, 2026

## Summary

This week focused on web application security and VAPT methodology using DVWA and Metasploitable 2 in my isolated home lab (192.168.98.0/24). I combined automated scanning with OWASP ZAP and manual exploitation to confirm all 6 required vulnerability classes in DVWA: SQL injection, reflected XSS, stored XSS, OS command injection, unrestricted file upload, and weak authentication (brute force).

At DVWA Security = Low, every vulnerability was confirmed with a working payload and evidence - notably a UNION-based SQLi that extracted the database version and name, and a file upload that gave full command execution as `www-data`. Retesting at Medium showed that DVWA's input filtering blocks specific keywords and separators rather than fixing the underlying flaw: an `<img onerror=...>` payload bypassed the XSS filter, and a `|` separator bypassed the command injection filter.

ZAP's automated scan returned 35 alerts and correctly flagged SQL injection and both XSS types, but it missed the file upload and brute-force vulnerabilities entirely, both were found only through manual testing. This gap between automated and manual testing became the core theme of the week, carried through the theory notes, the VAPT report, and the LinkedIn concept post.

I also completed 2 PortSwigger SQL injection labs (login bypass, UNION-based Oracle version extraction) and the TryHackMe SQL Injection room (100%), scored 3 key findings with CVSS v3.1, and produced an 8-10 page VAPT report and an 8-slide presentation summarizing the engagement.

## Folder Structure
```
Week 6
├── Notes/                      (9 files, Q1-Q9 theory answers)
├── Writeups/                   (2 PortSwigger SQLi labs, THM SQL Injection room)
├── Findings/                   (screenshots and notes)
├── Payloads/
│    └── payloads.txt
├── VAPT Report/                (8-10 page report, 8-slide presentation)
├── Cheat Sheet/
│    └── cheat-sheet.md
├── [week6]-report.pdf
├── [week6]-presentation.pptx
└── README.md                    (this file)
```

## What I did
- Deployed DVWA (Ubuntu) and Metasploitable 2 on an isolated host-only network; confirmed with `nmap -sV` and proved no internet reachability on either target.
- Ran an OWASP ZAP spider and active scan against DVWA (35 alerts: 6 High, 12 Medium, 10 Low, 7 Informational); triaged the top 5 and noted what the scanner missed.
- Manually confirmed 6 vulnerability classes at DVWA Security = Low: SQL injection, reflected XSS, stored XSS, command injection, unrestricted file upload, brute force.
- Repeated key tests at Medium: confirmed filter bypasses for reflected XSS (`<img onerror>`) and command injection (`|` separator); SQLi at Medium changed its failure mode but a clean bypass wasn't confirmed in the time available.
- Scored 3 findings with CVSS v3.1 using the FIRST calculator.
- Completed 2 PortSwigger SQL injection labs and the TryHackMe SQL Injection room (100%).
- Wrote theory notes (Q1-Q9), a cheat sheet, the VAPT report and presentation.

## LinkedIn
- Concept post: "Why a scanner alone is not enough: automated vs manual testing", 5 points in my own words: https://lnkd.in/p/e7YtTPsq

- Weekly post: one finding with its screenshot and fix, tagging DG Interns Hub: https://lnkd.in/p/ee4bZW8v

## How this maps to the brief
All required deliverables (Notes, Writeups, Findings, Payloads, VAPT Report, Cheat Sheet, PDF, PPTX) are in the folders above.

## Note
- `payloads.txt` and findings contain proof-of-concept data only, reproduced in my own isolated lab.