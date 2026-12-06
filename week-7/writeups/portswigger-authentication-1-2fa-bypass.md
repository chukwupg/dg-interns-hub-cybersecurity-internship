# 2FA Simple Bypass

**Platform:** PortSwigger

**Category:** Authentication  

**Status:** Solved

## Overview
App requires username/password then a 2FA code, but grants a usable session after step one, the 2FA page is cosmetic, not enforced server-side.

## Vulnerability
Session is fully authenticated the moment credentials are validated; the 2FA check is never actually verified on the server-side before protected pages respond.

## Exploitation
1. Logged in as `wiener:peter`, completed 2FA normally, noted the protected URL `/my-account`.
2. Logged out, logged in as `carlos:montoya`, accepted, then prompted for his 2FA code (which I don't have).
3. Instead of entering a code, manually navigated to `/my-account` directly.
4. Carlos's account page loaded, 2FA was never actually enforced.

## Impact
An attacker with stolen credentials (but no access to the second factor) can fully bypass MFA and reach protected account data.

## Remediation
- Keep a "partially authenticated" session state until the 2FA code is validated.
- Enforce the check server-side on every protected endpoint, not just by routing to a verification page.
- Regenerate session IDs on privilege change.

## Lesson Leanrt
2FA isn't secure just because a verification page exists, the server must actually gate access behind it. A page you can skip past isn't a control.

## Evidence 
![Lab solved](../findings/completed-rooms-and-labs/2fa-simple-bypass.png)

## References
- [PortSwigger – 2FA Simple Bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)