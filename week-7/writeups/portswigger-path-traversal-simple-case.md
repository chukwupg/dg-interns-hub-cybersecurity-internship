# File Path Traversal

**Platform:** PortSwigger

**Category:** Path Traversal

**Status:** Solved

## Overview
App retrieves product images using a client-supplied `filename` parameter, appended directly to a server-side directory path with no validation.

## Vulnerability
`../` sequences in the filename let the request walk outside the intended image directory to arbitrary filesystem locations.

## Exploitation
1. Intercepted an image request using the `filename` parameter.
2. Replaced the filename with `../../../etc/passwd`.
3. Forwarded the request, the server returned the contents of `/etc/passwd` instead of an image.

## Impact
Arbitrary file read on the server, depending on permissions, could expose config files, credentials, API keys, or source code.

## Remediation
- Don't accept raw filenames from the client; use an internal ID/allowlist instead.
- Canonicalize the resolved path server-side and verify it stays within the intended directory.
- Run the app under a least-privilege OS account.

## Key takeaway
Reading `/etc/passwd` isn't really "about passwords" modern Linux keeps hashes in `/etc/shadow`. The real point is proving unrestricted file read outside the app's intended sandbox.

## References
- [PortSwigger - File Path Traversal: Simple Case](https://portswigger.net/web-security/file-path-traversal/lab-simple)
- [CWE-22](https://cwe.mitre.org/data/definitions/22.html)