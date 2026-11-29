| # | Alert / Severity | URL and parameter | True or false positive | OWASP 2021 |
|---|---|---|---|---|
| 1 | SQL Injection / High (confidence Low) | GET /DVWA/vulnerabilities/sqli/ , param `id` (ZAP sent a single quote) | True Positive | A03 Injection |
| 2 | Cross Site Scripting (Reflected) / High | GET /DVWA/vulnerabilities/xss_r/ , param `name` | True Positive | A03 Injection |
| 3 | Cross Site Scripting (Persistent) / High | GET /DVWA/vulnerabilities/xss_s/  | True Positive | A03 Injection |
| 4 | Remote OS Command Injection (+ Time Based) / High | POST /DVWA/vulnerabilities/exec/ | True Positive | A03 Injection |
| 5 | Path Traversal / High | GET /DVWA/vulnerabilities/fi/ , param `page` (value `/etc/passwd`) | True Positive | A01 Broken Access Control |