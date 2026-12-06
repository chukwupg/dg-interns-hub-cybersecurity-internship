# Unprotected Admin Functionality

**Platform:** PortSwigger

**Category:** Access Control

**Status:** Solved

## Overview
Admin panel isn't linked anywhere in the UI, but its path is disclosed in `robots.txt`, and the panel itself enforces no authorization.

## Vulnerability
Security through obscurity: hiding a URL isn't access control. `robots.txt` only tells crawlers not to index a path, it doesn't restrict human access, and anyone can read the file.

## Exploitation
1. Requested `/robots.txt`, found a `Disallow: /administrator-panel` entry.
2. Navigated directly to `/administrator-panel`, loaded with no auth check.
3. Deleted `carlos` from the exposed panel.

## Impact
Unauthenticated access to full admin functionality (user deletion, etc.) for anyone who thinks to check `robots.txt`.

## Remediation
- Enforce server-side authorization on every admin endpoint, default-deny unless role is verified.
- Never rely on an unlinked or disallowed path as a security boundary.

## Lesson learnt
`robots.txt` is a crawler instruction file, not an access control mechanism, anything referenced in it should be assumed public.

## Evidence
![Lab Solved](../findings/completed-rooms-and-labs/unprotected-admin-functionality-1.png)

## References
- [PortSwigger - Unprotected Admin Functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)