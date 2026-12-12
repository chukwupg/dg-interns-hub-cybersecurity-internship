# Q9: MITRE ATT&CK Mapping of the Capstone Attack Chain

| Attack Step | ATT&CK Technique | Detection Rule That Should Close the Gap |
|---|---|---|
| Nmap full port/service scan | T1046 - Network Service Discovery | Week 3 Snort rule (detection_filter-based, built for T1046) |
| vsftpd 2.3.4 backdoor exploitation | T1190 - Exploit Public-Facing Application | New Snort rule (Task 5) watching for the backdoor's known trigger pattern on port 21 |
| Samba usermap_script exploitation | T1190 - Exploit Public-Facing Application | New Snort/Wazuh rule (Task 5) targeting the Samba exploit traffic |
| SSH brute force | T1110 - Brute Force | Week 4 SIEM alert ("SSH Bruteforce" SPL search) |
| Atomic Red Team test | Atomic Test - T1059.003-1 Create and execute bash script | Sysmon/Wazuh rule matching that technique's telemetry |
| Post-exploitation `id`/`hostname` check | T1033 - System Owner/User Discovery | not currently covered - noted as a gap in the matrix |

## How this shows up in my lab
- This table is the skeleton for Task 6's full 15+-row coverage matrix, each row above expands into "Telemetry Source" and "Alert Seen? Y/N" columns once I've actually run the attacks and checked Snort/SIEM output.
