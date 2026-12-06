# Unprotected Admin Functionality with Unpredictable URL

**Platform:** PortSwigger

**Category:** Access Control

**Status:** Solved

## Overview
Admin panel uses a hard-to-guess URL instead of a predictable one like `/admin`, but the path is still disclosed in client-side JavaScript delivered to every visitor.

## Vulnerability
Same root cause as the `robots.txt` lab, obscurity instead of enforcement. An unpredictable path is not a secret once it's shipped to the browser.

## Exploitation
1. Viewed the homepage's page source / JS and found a reference to the admin panel's path, conditionally rendered as a link but present in the script regardless.
2. Navigated directly to the discovered path, the exact endpoint wasn't retained in my notes, but the discovery method (inspecting client-side JS for a hidden route) is the material point.
3. Panel loaded with no authorization check; deleted `carlos`.

## Impact
Same as other access-control labs: full admin access without any valid credentials, just by reading client-delivered code.

## Remediation
- Enforce server-side authorization regardless of how obscure the URL is.
- Audit client-side JS/HTML for leaked internal routes before shipping.

## Lesson Learnt
Discovering a URL and being authorized to use it are two separate things, a server that can't tell the difference is the actual vulnerability, not the route name.

## Evidence
![Lab Solved](../findings/completed-rooms-and-labs/unprotected-admin-functionality-2.png)

## References
- [PortSwigger - Unprotected Admin Functionality with Unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)