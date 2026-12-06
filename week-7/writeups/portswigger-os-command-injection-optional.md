# OS Command Injection

**Platform:** PortSwigger

**Category:** OS Command Injection

**Status:** Solved

## Overview
App checks product stock by passing a `storeID` parameter straight into a server-side shell command, unsanitized.

## Vulnerability
No separation between user input and the executed command, shell metacharacters in `storeID` change what actually runs.

## Exploitation
1. Intercepted the stock-check request; found `storeID` passed into a shell command server-side.
2. Changed `storeID=1` to `storeID=1|whoami`.
3. Forwarded the request, response included the output of `whoami`, confirming arbitrary command execution.

## Impact
Full OS command execution in the context of the app's process, potentially file access, data exfiltration, lateral movement, depending on account privileges.

## Remediation
- Avoid shelling out from application code; use native APIs instead.
- If unavoidable, pass arguments to the executable directly (never build a shell string) and strictly validate input (e.g. store IDs must be integers).
- Run the process under a least-privilege account; monitor for unexpected child processes.

## Key takeaway
A single pipe character turned a "check stock" feature into arbitrary command execution, command injection often needs no exotic payload, just an unescaped shell metacharacter.

## References
- [PortSwigger - OS Command Injection: Simple Case](https://portswigger.net/web-security/os-command-injection/lab-simple)
- [CWE-78](https://cwe.mitre.org/data/definitions/78.html)