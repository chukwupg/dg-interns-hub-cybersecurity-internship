# Task 6: Detection Coverage Matrix (Cheat Sheet)

| Attack Step | ATT&CK Technique | Telemetry Source | Alert Seen? | Detection Gap |
|---|---|---|---|---|
| Full Nmap scan of Metasploitable2 (192.168.98.133) | T1046 - Network Service Discovery | None (no IDS/agent on Metasploitable2 or its segment) | No | **Gap:** Metasploitable2 itself isn't monitored at all, only Ubuntu-Machine and the Windows VM have Snort/Splunk coverage |
| OpenVAS vulnerability scan of Metasploitable2 | T1595.002 - Vulnerability Scanning | None | No | **Gap:** same as above, no sensor on the target segment |
| vsftpd 2.3.4 backdoor exploitation | T1190 - Exploit Public-Facing Application | None | No | **Gap:** exploitation against Metasploitable2 is completely invisible to any telemetry source built this week |
| Samba usermap_script exploitation | T1190 - Exploit Public-Facing Application | None | No | **Gap:** same as above |
| Post-exploitation `id`/`hostname` (both exploits) | T1033 - System Owner/User Discovery | None | No | **Gap:** no host-level logging on Metasploitable2 to catch post-exploitation commands |
| Nmap SYN scan of Ubuntu-Machine | T1046 - Network Service Discovery | Snort (sid 1000004) | Yes | None |
| Nmap SYN scan of Ubuntu-Machine | T1046 - Network Service Discovery | Splunk (auth.log) | No | None, expected non-detection; a port scan doesn't touch SSH auth |
| SSH brute force (Hydra) vs Ubuntu-Machine | T1110 - Brute Force | Snort (sid 1000002, original) | Yes | **Gap (fixed):** fires per-connection with no threshold, not true brute-force detection |
| SSH brute force (Hydra) vs Ubuntu-Machine | T1110 - Brute Force | Snort (sid 1000005, new) | Yes | None, closed via Task 5, validated on rerun |
| SSH brute force (Hydra) vs Ubuntu-Machine | T1110 - Brute Force | auditd (`USER_AUTH`/`USER_LOGIN`) | Yes | None, `ausearch -k exec_log` alone missed it, but `ausearch -m USER_AUTH,USER_LOGIN -ts today` confirmed auditd's PAM integration captured every failed attempt. No rule gap. |
| SSH brute force (Hydra) vs Ubuntu-Machine | T1110 - Brute Force | Splunk ("SSH Bruteforce" alert) | Yes | None, fired and confirmed via Alerts tab |
| Atomic Red Team T1059.003 (cmd.exe via PowerShell) | T1059.003 - Windows Command Shell | Sysmon (Event ID 1, raw log) | N/A (logged, not an alert source) | None, correctly captured the full process chain |
| Atomic Red Team T1059.003 (cmd.exe via PowerShell) | T1059.003 - Windows Command Shell | Splunk (before new rule) | No | **Gap (fixed):** no rule existed for process-creation/command-execution patterns |
| Atomic Red Team T1059.003 (cmd.exe via PowerShell) | T1059.003 - Windows Command Shell | Splunk (new "Suspicious cmd.exe spawned by PowerShell" alert) | Yes | None, closed via Task 5, validated on rerun |
| Meterpreter session (vsftpd exploit) | T1071 - Application Layer Protocol (C2 channel) | None | No | **Gap:** no network monitoring on the segment where the Meterpreter callback occurred |

## How this shows up in my lab
The single biggest pattern in this matrix: every gap tied to Metasploitable2 itself isn't a rule-writing problem, it's architectural. Snort and Splunk's forwarders only exist on Ubuntu-Machine and the Windows VM; the actual exploitation target was never wired into any telemetry pipeline this week. The two gaps that *could* be closed with a rule (Snort SSH threshold, Splunk process-execution) were closed and validated in Task 5. 

This distinction - "no sensor exists here" vs. "a sensor exists but the rule is wrong" - is worth calling out explicitly in the capstone report's lessons-learned section.