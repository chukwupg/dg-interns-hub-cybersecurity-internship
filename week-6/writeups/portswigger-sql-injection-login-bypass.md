# PortSwigger Writeup: SQL Injection Login Bypass (Apprentice)

- **Goal:** Log in as the `administrator` user by exploiting a SQL injection vulnerability in the login form.
- **Lab URL:** https://portswigger.net/web-security/sql-injection/lab-login-bypass
- **Method:** Intercepted the login request in Burp Suite and modified the `username` field to `administrator'--`. The trailing comment sequence truncates the rest of the SQL query, so the password check is never evaluated.
- **Payload:** `administrator'--`
- **Output:** Logged in directly as `administrator`, with no valid password required.
- **What I learned:** An injected comment sequence in the username field cut off the password check in the login query. Authentication built on concatenated SQL can be bypassed without knowing any credentials. Prepared statements prevent this class of attack.
- **Lab status:** Solved

## Evidence
![Solved confirmation](../findings/completed-rooms-and-labs/portswigger-sql-injection-login-bypass.png)
