# Week 8: Network VAPT and Purple-Team Capstone

**Program:** DG Interns Hub Cybersecurity Internship 

**Intern:** Chukwu PraiseGod 

**Submission Date:** 13 December, 2026

## Summary

This week combined offensive and defensive work into one capstone: a full network penetration test against Metasploitable 2 (Nmap enumeration, OpenVAS vulnerability scanning, and controlled exploitation of the vsftpd and Samba backdoors with Metasploit), followed by a purple-team exercise using the Snort IDS and Splunk SIEM built in Weeks 3 and 4. 

Attacks were repeated against my own instrumented hosts (Ubuntu-Machine and a Windows VM) to see what each detection tool actually caught, including one Atomic Red Team test (T1059.003) for a live command-execution technique. 

Two real detection gaps were found and closed with new Snort and Splunk rules, both validated by re-running the attack and confirming the new alert fired. A third apparent gap (auditd) turned out to be a research mistake, not a real one, corrected and documented rather than hidden.

This is also the first week pairing exploitation with detection engineering end to end: attack - check telemetry - find the gap - write and validate a fix.

## Folder Structure

```
week-08-purple-team-capstone/
├── README.md
├── notes/                      9 question-answer files (PTES, Nmap/NSE, Metasploit, scanning vs exploitation, 
│                        Linux privesc concepts, password attacks, purple teaming, reporting, ATT&CK mapping)
├── writeups/                   5 TryHackMe room writeups (Nmap x3, Metasploit Introduction, Vulnversity)
├── findings/                   Task 1 (Nmap enum + CVE table), Task 2 (OpenVAS comparison), Task 3
│                        (exploitation evidence), Task 4 Pass 1 & 2 (Snort/auditd/Splunk/Sysmon findings)
├── detections/                 Task 5: new Snort rule (sid 1000005) and new Splunk alert, with validation evidence
├── cheat-sheet/                Task 6: 15-row detection coverage matrix
├── week8-report.pdf            Weekly Overview
├── week8-presentation.xslx     Weekly overview deck
└── capstone/         PDF report, slide deck, demo recording link
```

## Deliverables

- [x] Notes (9 files)
- [x] Writeups (5 TryHackMe rooms)
- [x] Findings (Tasks 1 - 4)
- [x] Detections (2 new rules - validated, Task 5)
- [x] Cheat Sheet / Coverage Matrix (Task 6)
- [x] Capstone PDF Report
- [x] Capstone Presentation Deck (PPTX)
- [x] Demo recording (OBS)
- [x] Weekly PDF Report 
- [x] Weekly Presentation Deck (PPTX)
- [x] LinkedIn posts

## Links

### LinkedIn

- **Concept post:** "What I learned by detecting my own attack" - https://lnkd.in/p/eY4GbJHY
    
- **Final post:** My 8-week journey summary with the capstone report and demo link - https://lnkd.in/p/eMz4Hk_q

### GitHub
- **Internship Root Repository:** [DG Interns Hub Cybersecurity Inernship Repository](https://github.com/chukwupg/dg-interns-hub-cybersecurity-internship)

- **Week 8 Repository:** [Week 8 Capstone](https://github.com/chukwupg/dg-interns-hub-cybersecurity-internship/tree/main/week-8)
