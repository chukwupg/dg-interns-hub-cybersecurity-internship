# Q7: Purple Teaming - Red Findings and Blue Detections

How red-team findings become blue-team detections, and what a detection coverage matrix shows

## How it works
1. **Red team** performs an attack step (e.g. a port scan, a brute force, an exploit) and records exactly what it did and when.
2. **Blue team** (or the same person, wearing the blue hat) checks every available telemetry source, IDS (Snort), SIEM (Splunk/Wazuh), host logs (Sysmon, auditd, Windows Event Log), to see whether that step was captured.
3. Any step that *wasn't* captured, or didn't trigger an existing alert, becomes a **detection gap**.
4. New rules/alerts are written specifically to close each gap, then the attack is re-run to validate the new rule actually fires.
5. This loop (attack - check telemetry - find gap - write rule - re-validate) is the core of purple teaming, it turns offensive findings directly into defensive coverage instead of the two teams working in isolation.

## What a detection coverage matrix shows
A table mapping each attack step to the ATT&CK technique it represents, which telemetry source(s) should see it, whether an alert actually fired, and what the gap is, if the alert did not fire. It gives a single view of where detection is strong and where it's blind, exactly what I built in task 6.

## How this shows up in my lab
- Red hat: Kali (`192.168.98.130`) running Nmap scans, SSH brute force, and an Atomic Red Team test against Ubuntu-Machine (`192.168.98.129`) and the Windows VM (`192.168.98.131`).
- Blue hat: Snort (on Ubuntu-Machine) + splunk-vm (Week 4 SIEM) + auditd + Sysmon, checked after each attack step.
- My coverage matrix (Task 6 cheat sheet) is this exact loop written down with 15+ rows.