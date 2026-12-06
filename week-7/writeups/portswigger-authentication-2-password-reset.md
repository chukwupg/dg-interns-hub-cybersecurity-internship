# Password Reset Broken Logic

**Platform:** PortSwigger

**Category:** Authentication  

**Status:** Solved

## Overview
Password-reset flow fails to validate the reset token at the point of actually changing the password, and trusts a client-supplied username field for whose password gets changed.

## Vulnerability
Two combined flaws: (1) reset token isn't checked on the final submit request, (2) the account to update is taken from a hidden form field the client controls.

## Exploitation
1. Requested a password reset for my own account (`wiener`), opened the reset link, and captured the final `POST /forgot-password?temp-forgot-password-token=...` request in Repeater.
2. Removed the token value from the URL and body and resent, the password change still succeeded (token not actually checked).
3. Repeated the reset request, then in Repeater: stripped the token again, **changed `username=wiener` to `username=carlos`**, and set a new password.
4. Logged in as `carlos` with the new password, succeeded.

## Impact
Full account takeover of any user without needing their email or reset token, just by resetting your own and retargeting the request.

## Remediation
- Validate the reset token server-side on the final submit, not just on page load.
- Bind the token to a specific account server-side; never take the target account from a client-supplied field.
- Expire/invalidate tokens after single use.

## Lesson Leanrt
A hidden form field is still just a value the client can edit, it carries zero trust by itself. Authorization decisions need server-side binding, not client-supplied identifiers.

# Evidence 
![Lab Solved](../findings/completed-rooms-and-labs/password-reset-broken-logic.png)

## References
- [PortSwigger - Password Reset Broken Logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)
- [CWE-640](https://cwe.mitre.org/data/definitions/640.html)