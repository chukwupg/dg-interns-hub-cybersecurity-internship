# Task 4 (Pass 2) - Purple-Team Detection: Splunk + Sysmon + Windows Event Log

**Attacker:** Kali (192.168.98.130) / Atomic Red Team (Windows VM)

**SIEM:** splunk-vm, `lab` index

## Attack Step 1: Nmap SYN Port Scan (repeated)
- **Timestamp:** 12 Dec 2026, 16:26 WAT
- **Telemetry checked:** Splunk (`index=lab sourcetype=linux_secure`)
- **Result:** No auth.log entries, expected and already documented in Week 4 (a SYN scan doesn't touch SSH auth)
- **Gap:** None - this is correct, expected non-detection
- **Screenshot:**
    ![Nmap output](../findings/purple-team-attack-and-detect/pass-2-nmap-syn-scan.png)

## Attack Step 2: SSH Brute Force (repeated, Hydra, 20 passwords, 0 valid)
- **Timestamp:** 12 Dec 2026, 16:27:56-16:28:07 WAT
- **Telemetry:** Splunk, `/var/log/auth.log` (sourcetype `linux_secure`)
- **Evidence:** repeated `Failed password for bob from 192.168.98.130` / `PAM authentication failure` entries, e.g.:

    ```
    2026-12-12T16:28:04.714+01:00 Ubuntu-Machine sshd-session[5312]: Failed password for bob from 192.168.98.130 port 56908 ssh2
    ```
- **Existing rule fired?** **Yes**, the "SSH Bruteforce" alert (search: `index=lab source="/var/log/auth.log" "Failed password" | rex field=_raw "from (?<src_ip>\d+\.\d+\.\d+\.\d+)" | stats count by src_ip, host | where count >= 5`) fired for real this time, confirmed via the Alerts tab. This closes the retest gap left open in Week 4.
- **Gap:** None, all event captured and alert fired.

### Screenshots

**Hydra SSH Bruteforce Attack**
![Bruteforce](../findings/purple-team-attack-and-detect/pass-2-hydra-ssh-bruteforce.png)

**Splunk Event**
![Splunk log/events](../findings/purple-team-attack-and-detect/ssh-bruteforce-log-plunk.png)

**SSH Bruteforce Alert Fired**
![Splunk alert](../findings/purple-team-attack-and-detect/ssh-bruteforce-alert-fired.png)

**SSH Bruteforce Alert**
![Splunk alert](../findings/purple-team-attack-and-detect/ssh-bruteforce-alert.png)

**SSH Bruteforce Alert triggered result**
![Alert triggered result](../findings/purple-team-attack-and-detect/ssh-bruteforce-alert-triggered-result.png)

## Attack Step 3: Atomic Red Team T1059.003 Test #1 (Create and Execute Batch Script)

### Telemetry source #1
- **Technique:** T1059.003 - Windows Command Shell
- **Timestamp:** 12 Dec 2026, 17:31:50-17:35:41 (5 Sysmon events covering prereq check, script creation, execution)
- **Telemetry source: Sysmon (Windows VM, Event ID 1):**

    ```
    Image: C:\Windows\System32\cmd.exe
    CommandLine: C:\Windows\system32\cmd.exe /c ""C:\AtomicRedTeam\ExternalPayloads\T1059.003_script.bat" "
    ParentImage: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
    ```
    **Confirms the correct cmd.exe-as-child chain for T1059.003, after an earlier attempt showed the wrong parent process**

### Telemetry source #2

- **Telemetry source: Splunk (`lab` index):** all 5 events ingested correctly from the Windows forwarder
- **Existing rule fired?** **No, confirmed detection gap.** Only two alerts exist in Splunk ("SSH Bruteforce" and "New User Created"), neither of which covers process-creation/command-execution activity. This is the gap Task 5's new rule needs to close.

### Screenshots 
**Atomic test**
![Atomic test](../findings/purple-team-attack-and-detect/running-atomic-test.png) 

**Telemtry source #1 - Sysmon Event ID 1**
![Sysmon EID 1](../findings/purple-team-attack-and-detect/atomic-test-t1059.png)

**Telemetry source #2 - Splunk**
![Splunk SPL search](../findings/purple-team-attack-and-detect/atomic-test-splunk-log.png)

## Detection Gap Summary (full picture across both passes)

| Attack Step | Telemetry Source | Alert Seen? | Gap |
|---|---|---|---|
| Nmap SYN scan | Snort (sid 1000004) | Yes | None |
| Nmap SYN scan | Splunk (auth.log) | No | None, which is expected, not a real gap |
| SSH brute force | Snort (sid 1000002) | Yes | **Gap (precision, not absence):** fires on every connection attempt with no threshold. Closed in Task 5 with new threshold-based rule sid 1000005. |
| SSH brute force | auditd (`USER_AUTH`/`USER_LOGIN`) | Yes | None, no rule gap; see Pass 1 note |
| SSH brute force | Splunk ("SSH Bruteforce" alert) | Yes | None |
| Atomic T1059.003 | Sysmon/Splunk (raw events) | N/A (logged, not alerted) | - |
| Atomic T1059.003 | Splunk (alerting) | No | **Gap:** no rule watched process-creation/cmd.exe execution. Closed in Task 5 with new "Suspicious cmd.exe spawned by PowerShell" alert. |

## How this shows up in my lab

**Two real, honestly-found gaps to close in Task 5:** 
1) auditd's execve-only scope missing SSH brute-force attempts
2) Splunk having no detection for suspicious command-shell execution despite ingesting the telemetry fine. 

Both are legitimate candidates - no need to invent a scenario.