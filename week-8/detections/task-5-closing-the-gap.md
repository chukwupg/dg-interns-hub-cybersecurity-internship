# Task 5 - Closing the Gaps: New Detection Rules

## Rule 1 - Splunk: Suspicious cmd.exe Spawned by PowerShell (T1059.003)

**Problem identified:** The Atomic Red Team T1059.003 test (cmd.exe launched by PowerShell, running a batch script) was fully ingested by Splunk via Sysmon - but no alert existed to flag it. Only "SSH Bruteforce" and "New User Created" alerts existed from Week 4, neither covering process-creation activity.

**SPL search saved as alert:**
```spl
index=lab EventCode=1 Image="*\\cmd.exe" ParentImage="*\\powershell.exe"
```

**Alert config:** Cron schedule `*/5 * * * *`, time range `earliest=-5m latest=now`, trigger condition "Number of Results > 0".

**Logic:** cmd.exe being spawned by powershell.exe (rather than a normal interactive shell) is a recognized living-off-the-land pattern, this flags that specific parent-child relationship regardless of which script or command cmd.exe runs.

**Validation evidence:** Reran `Invoke-AtomicTest T1059.003 -TestNumbers 1` on 12 Dec. Alert "Suspicious cmd.exe spawned by PowerShell (T1059.003)" fired at 19:00:11 UTC, matching the new cmd.exe/powershell.exe process-creation event.

### Evidence
**Creating alert - Suspicious CMD process execution**
![Creating Splunk alert](../findings/purple-team-attack-and-detect/creating-alert-suspicious-cmd.png)

**Alert Created**
![Alert created](../findings/purple-team-attack-and-detect/suspicious-cmd-spawned-alert-created.png)

**Atomic Test rerun**
![Atomic test rerun](../findings/purple-team-attack-and-detect/atomic-test-rerun.png)

**Alert fired**
![Aler fired](../findings/purple-team-attack-and-detect/suspicious-cmd-process-execution-alert-fired.png)

**Alert Result**
![Atomic test result](../findings/purple-team-attack-and-detect/t1059-alert-result.png)

## Rule 2 - Snort: SSH Brute Force Threshold

**Problem identified:** The existing rule (sid 1000002, "SSH Connection Attempt") fires on every individual SSH connection, with no threshold, so it can't distinguish one normal login from a brute-force pattern. That's a precision gap, not a missing rule.

**Rule added to `local.rules`:**
```
alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute Force Attempt - Threshold Exceeded"; \
  flow:to_server,established; \
  detection_filter:track by_src, count 10, seconds 10; \
  classtype:attempted-recon; sid:1000005; rev:1;)
```

**Logic:** Suppresses the alert until 10+ connection attempts from the same source hit port 22 within a 10-second window, the actual signature of a brute-force tool, not just normal SSH usage.

**Validation evidence:** Reran Hydra (`hydra -l bob -P /tmp/wordlist.txt ssh://192.168.98.129`) on 12 Dec 22:52. New sid 1000005 fired repeatedly alongside the original sid 1000002:
```
12/12-22:52:36.156009 [] [1:1000005:1] "SSH Brute Force Attempt - Threshold Exceeded"
[] [Classification: Attempted Information Leak] [Priority: 2] {TCP}
192.168.98.130:49948 -> 192.168.98.129:22
```

### Evidence
**Added new SSH Brutforce rule to Local.Rules**
![Editing Local.Rules](../findings/purple-team-attack-and-detect/snort-ssh-bruteforce-rule-added.png)

**Snort SSH Brutforce rule validated**
![Snor rule validation](../findings/purple-team-attack-and-detect/snort-edited-local-rules-validated.png)

**Hydra SSH Brutforce retest**
![Hydra SSH bruteforce](../findings/purple-team-attack-and-detect/hydra-ssh-bruteforce-retest.png)

**New Snort SSH Brutforce rule firing (sid 1000005)**
![sid 1000005 firing](../findings/purple-team-attack-and-detect/new-snort-ssh-bruteforce-rule-firing.png)

## How this shows up in my lab
Both required new rules (one Snort, one Splunk) are written, applied, and validated with a real re-attack and a real fired alert, not just configured and assumed to work, the way Week 4's "New User Created" alert was left untested.