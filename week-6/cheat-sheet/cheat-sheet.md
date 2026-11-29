# Vulnerability - Test Payload or Technique - Tool - Fix

| Vulnerability | Test Payload or Technique | Tool | Fix |
|---|---|---|---|
| SQL Injection (error-based) | `'` | Browser / Burp / ZAP | Prepared statements / parameterized queries |
| SQL Injection (UNION-based) | `1' UNION SELECT version(), database()-- -` | Browser / Burp | Prepared statements; least-privilege DB account |
| SQL Injection (auth bypass) | `administrator'--` in username field | Burp | Prepared statements |
| SQL Injection (column count) | `' ORDER BY 2-- -` | Burp | Prepared statements |
| Reflected XSS | `<script>alert(1)</script>` | Browser / ZAP | Output encoding for HTML context, CSP |
| XSS filter bypass | `<img src=x onerror=alert(1)>` | Browser | Output encoding (not keyword blocklists), CSP |
| Stored XSS | `<script>alert(document.cookie)</script>` in a stored field | Browser / ZAP | Output encoding at render time, input validation, CSP |
| Command Injection | `127.0.0.1; whoami` | Browser / DevTools | Avoid shell calls; allow-list input; use language APIs instead of `shell_exec` |
| Command Injection filter bypass | `127.0.0.1 \| whoami` | Browser | Avoid the shell entirely rather than blacklisting separators |
| Unrestricted File Upload | `shell.php` containing `<?php system($_GET["cmd"]); ?>` | Browser | Validate file content/type, disable script execution in upload directory |
| Brute Force (web login) | Wordlist attack against a login form | Hydra | Account lockout, rate limiting, CAPTCHA, MFA |
| Missing security headers | Passive scan of response headers | OWASP ZAP | Add CSP, X-Content-Type-Options, X-Frame-Options |
| Cookie flaws | Inspect Set-Cookie header | OWASP ZAP / DevTools | Set HttpOnly, Secure, SameSite flags |
| Service/version enumeration | `nmap -sV <target>` | Nmap | Patch management, disable unused services |