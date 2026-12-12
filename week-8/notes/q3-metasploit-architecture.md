# Q3: Metasploit Architecture

## Module Types

| Module Type | Purpose |
|---|---|
| Exploit | Code that takes advantage of a specific vulnerability to gain code execution |
| Auxiliary | Non-exploit actions; scanners, fuzzers, DoS, enumeration (doesn't give a shell) |
| Payload | The code delivered once an exploit succeeds (e.g. a reverse shell, Meterpreter) |
| Post | Runs after access is gained; privilege escalation checks, credential harvesting, pivoting |
| NOP/Encoder | Supporting modules that help payloads evade basic signature detection (not used here) |

## msfconsole workflow

1. `search <service/cve>` find a matching exploit module.
2. `use <module path>` load it.
3. `show options` / `set RHOSTS`, `set LHOST`, etc. configure target and listener.
4. `set payload <payload>` choose what runs after exploitation (e.g. Meterpreter).
5. `check` (if supported) verify the target looks vulnerable before firing.
6. `run` / `exploit` launch it.
7. Interact with the resulting session (shell or Meterpreter).

## What Meterpreter is
An advanced, in-memory payload that gives a richer post-exploitation interface than a plain shell: file transfer, process listing, privilege escalation helpers, pivoting, and scripting, without writing to disk the way a traditional payload might.

### How this shows up in my lab
Against Metasploitable 2 (`192.168.98.133`) I used `exploit/unix/ftp/vsftpd_234_backdoor` and `exploit/multi/samba/usermap_script`. 

`exploit/unix/ftp/vsftpd_234_backdoor` opened a meterpreter shell which I later converted to native shell using the `shell` command to allow me run `id` and `hostname`. 

`exploit/multi/samba/usermap_script` opened straight into a native shell when I set the `PAYLOAD cmd/unix/reverse`. 