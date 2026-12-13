# Task 4 (Pass 1) - Purple-Team Detection: Snort + auditd

**Attacker:** Kali (192.168.98.130) 

**Target and Sensor:** Ubuntu-Machine (192.168.98.129, Snort IDS on ens34)

## Attack Step 1: Nmap SYN Port Scan
- **Timestamp:** 12 Dec 2026, 11:38:18
- **Telemetry source:** Snort (console/alert_fast log)
- **Alert:**
    ```bash
    12/12-11:38:18.623096 [] [1:1000004:1] "MITRE T1046 - Nmap SYN Port Scan Detected"
    [] [Classification: Attempted Information Leak] [Priority: 2] {TCP}
    192.168.98.130:56632 -> 192.168.98.129:43407
    ```
- **Observation:**  fired repeatedly, one alert per port probed, confirmed across dozens of destination ports.
- **Existing rule fired?** Yes - Week 3's T1046 detection_filter rule (sid 1000004)

### Screenshots

**Nmap Syn Port Scan**
![Nmap Output](../findings/purple-team-attack-and-detect/pass-1-nmap-syn-scan.png)

**Snort alert triggered (Nmap Syn Port Scan)**
![Snort alert triggered](../findings/purple-team-attack-and-detect/snort-nmap-syn-scan-alert.png)

## Attack Step 2: SSH Brute Force (Hydra)

### Telemetry Source #1
- **Timestamp:** 12 Dec 2026, 11:48:30
- **Telemetry source checked #1:** Snort (console/alert_fast log)
- **Alert:**
    ```bash
    12/12-11:48:30.103037 [] [1:1000002:1] "SSH Connection Attempt"
    [] [Priority: 0] {TCP} 192.168.98.130:39574 -> 192.168.98.129:22
    ```
- **Observation:** fired repeatedly, one per connection attempt, this rule wasn't explicitly logged in my Week 3 notes but is clearly active on this box.
- **Existing rule fired?** Yes, "SSH Connection Attempt" rule (sid 1000002)
    
### Telemetry Source #2
- **Timestamp:** 12 Dec 2026, 11:48:30
- **Telemetry source checked #2:** auditd (`ausearch -k exec_log`)
- **Result:** No entries for 12 Dec. Last recorded event was from 15 Nov (an unrelated `systemd-ssh-issue` execution, key `exec_log`).
- **Existing rule fired?** **Yes - No real gap.** `ausearch -m USER_AUTH,USER_LOGIN -ts today` shows auditd's built-in PAM integration captured every failed attempt (`acct="bob" ... res=failed`) all along.

### Screenshots

**Hydra SSH Bruteforce Attack**
![SSH Bruteforce Attack](../findings/purple-team-attack-and-detect/pass-1-hydra-ssh-bruteforce.png)

**Snort alerts triggered (SSH bruteforce attack)**
![Snort alert triggered](../findings/purple-team-attack-and-detect/snort-hydra-ssh-bruteforce.png)

**Auditd - SSH Bruteforce alert**
![Auditd log](../findings/purple-team-attack-and-detect/auditd-ssh-bruteforce.png)

## Detection Gap Summary (feeds Task 5 and Task 6)

| Attack Step | Telemetry Source | Alert Seen? | Gap |
|---|---|---|---|
| Nmap SYN scan | Snort (sid 1000004) | Yes | None |
| SSH brute force | Snort (sid 1000002) | Yes | **Gap (precision, not absence):** fires on every individual connection attempt with no threshold — doesn't distinguish a normal login from a brute-force pattern. Closed in Task 5 with new threshold-based rule sid 1000005. |
| SSH brute force | auditd (`USER_AUTH`/`USER_LOGIN`) | Yes | None, `ausearch -k exec_log` alone missed it, but `ausearch -m USER_AUTH,USER_LOGIN -ts today` confirmed auditd's PAM integration captured every failed attempt. No rule gap. |

## How this shows up in my lab
Snort fully covered both attack steps on its own; the real gap here is on the host-logging side. The auditd blind spot is a strong detection gap, which I will be building on for Task 5 (closing a real gap) rather than needing to invent one at this stage.

Despite setting up promiscuous mode, I did not fully utilize it at this stage of the project because I used the same Ubuntu machine as both target and IDS sensor (Snort and auditd), which mirrors the [Week 3](/week-3/) setup. This was due to my host machine only having 8GB of RAM and other limited system resources (CPU and storage).

I also developed a 2-phase attack and detection plan (Pass 1 and Pass 2) in order to manage RAM and system resources effectively across VMs.

## Appendix

**Setting up Promiscous Mode 1**
![Promiscous mode 1](../findings/purple-team-attack-and-detect/ubuntu-vmx-promiscous-mode.png)

![Promiscous mode 2](../findings/purple-team-attack-and-detect/ids-promisc-mode-set.png)

**Snort config - Targets added (Ubuntu, Windows 10 VM, and Metasploitable 2)**
![Snort config](../findings/purple-team-attack-and-detect/snort-config-targets-added.png)