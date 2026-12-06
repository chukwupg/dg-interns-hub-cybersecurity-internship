# User Role Controlled by Request Parameter

**Platform:** PortSwigger

**Category:** Access Control

**Status:** Solved

## Overview
Admin status is determined by a plain cookie (`Admin=false/true`) the client holds and can edit.

## Vulnerability
Server trusts a client-controlled cookie for an authorization decision instead of checking role server-side.

## Exploitation
1. Tried `/admin` directly - denied.
2. Intercepted the login response for `wiener:peter` and saw `Set-Cookie: Admin=false`.
3. Edited the response in-flight to `Admin=true`, forwarded it.
4. Navigated to `/admin` - access granted. Deleted `carlos` from the admin panel as PoC.

## Impact
Any authenticated user can escalate to admin by editing one cookie value, full vertical privilege escalation.

## Remediation
- Never use a client-readable/writable cookie to carry privilege level.
- Store role in server-side session state, checked independently on every privileged request.

## Lesson learnt
A cookie the server issues isn't automatically trustworthy once it's sitting in the browser, anything client-side can be edited, so privilege decisions must live entirely on the server.

## Evidence 
![Lab solved](../findings/completed-rooms-and-labs/user-role-controlled-by-request-parameter.png)

## References
- [PortSwigger - User Role Controlled by Request Parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)