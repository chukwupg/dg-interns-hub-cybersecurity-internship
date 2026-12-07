# Week 7 Cheat Sheet: HTTP Header or Status Code - Security Meaning - What to Test

| Header/Status Code | Security Meaning | What to Test |
|---|---|---|
| `200 OK` | Request succeeded | Compare response length/content across payloads to spot behavior changes |
| `302 Found` (redirect) | Often follows login/logout | Check what URL it redirects to; test for open redirect via manipulated `Location` |
| `403 Forbidden` | Authenticated but denied | Confirm it's enforced server-side, not just hidden in the UI |
| `404 Not Found` | Resource doesn't exist | Use as a baseline, some apps return 200 for everything (SPA wildcard), breaking this assumption |
| `500 Internal Server Error` | Unhandled exception | Check if the body leaks a stack trace, SQL query, or file path |
| `Server` | Discloses server software/version | Note the exact version; check for known CVEs against it |
| `X-Powered-By` | Discloses backend framework | Same as above, fingerprinting for known vulnerabilities |
| `Set-Cookie` (no `HttpOnly`) | Cookie readable by JavaScript | Test if XSS on the same origin can exfiltrate the cookie |
| `Set-Cookie` (no `Secure`) | Cookie sent over plain HTTP | Check if the site also serves HTTPS, if so, the cookie can leak over HTTP |
| `Set-Cookie` (no `SameSite`) | Cookie sent cross-site | Test CSRF, can a third-party page trigger an authenticated action? |
| `Access-Control-Allow-Origin: *` | Any origin can read the response via JS | Check if the response contains session-specific or sensitive data |
| `Content-Security-Policy` (absent) | No restriction on script sources | Test whether injected `<script>` payloads execute |
| `X-Frame-Options` (absent) | Page can be framed by any site | Test for clickjacking via an iframe |
| `X-Content-Type-Options` (absent) | Browser may MIME-sniff content | Check if an upload endpoint can be used to serve executable content as something else |
| `X-XSS-Protection: 0` | Browser's legacy XSS filter disabled | Confirms reflected XSS payloads won't be blocked by this header |
| `Cache-Control: no-store` (absent on sensitive pages) | Sensitive pages may be cached | Check if a shared/browser cache stores logged-in pages after logout |
| `WWW-Authenticate` | Signals the auth scheme in use | Note the scheme (Basic/Digest/Bearer) for auth-bypass testing |