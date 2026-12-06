# Findings: Burp Suite Web Application Testing - Juice Shop and DVWA

Targets tested in isolated lab (192.168.98.0/24):
- OWASP Juice Shop - http://192.168.98.129:3000
- DVWA - http://192.168.98.129/DVWA/

---

## Finding 1: Authentication Bypass via SQL Injection (Juice Shop)

| Field | Detail |
|---|---|
| Severity | Critical |
| CVSS 3.1 | 9.1  `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Affected URL/Parameter | `POST /rest/user/login` - `email` parameter |
| Vulnerability Type | SQL Injection to Broken Authentication |

**Description**
The login endpoint builds its database query using unsanitized user input. Submitting a SQL injection payload in the email field bypasses the password check entirely and authenticates as the first matching account.

**Proof of Concept**
1. Navigate to the Juice Shop login page.
2. In the email field, enter: `' OR 1=1-- -`
3. In the password field, enter: `letmein`
4. Submit the form.

### Evidence
- Result: logged in as `admin@juice-sh.op` without knowing the real admin password.

**Repeater request/response**
![Juiceshop SQLi](../findings/juiceshop-and-testphp/juiceshop-repeater-sqli.png)
![Login admin solved](../findings/juiceshop-and-testphp/juiceshop-login-admin.png)

**Impact**
Full administrative account takeover without valid credentials. From the admin account, user data was viewable and other users' feedback could be deleted (see Observations below).

**Observations**
- From the admin session, `/administration` exposed other registered users' data.
- Admin privileges allowed deleting other users' feedback entries.

**Remediation**
- Use parameterized queries or an ORM with bound parameters, never concatenate user input into SQL statements.
- Enforce strong, hashed password storage and rate-limit login attempts.
- Add logging/alerting for authentication anomalies (e.g. SQL metacharacters in login fields).

**References**
- OWASP Top 10: A03:2021 - Injection
- CWE-89: SQL Injection

---

## Finding 2: Insecure Direct Object Reference on Basket Endpoint (Juice Shop)

| Field | Detail |
|---|---|
| Severity | High |
| CVSS 3.1 | 7.1  `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:N` |
| Affected URL/Parameter | `GET /rest/basket/{id}` - `id` path parameter |
| Vulnerability Type | Insecure Direct Object Reference / Broken Access Control |

**Description**
The basket endpoint does not verify that the requesting (authenticated) user owns the basket ID being requested. Changing the numeric ID in the URL returns another user's basket data, and the same lack of ownership check allows modification via an intercepted request.

**Proof of Concept**
1. Log in as a normal user and open your own basket (e.g. `GET /rest/basket/1`).
2. Send the request to Repeater.
3. Change the `id` to another value (e.g. `5`).
4. Resend, response returns `200 OK` with a different user's basket contents.
5. Intercept a modifying request (add/remove item) and redirect it at another user's basket ID, confirmed the modification succeeded.

### Evidence

**Repeater id=1 response**
![Juiceshop IDOR B1](../findings/juiceshop-and-testphp/juiceshop-idor-basket-1.png)

**Repeater id=5 response**
![Juiceshop IDOR B5](../findings/juiceshop-and-testphp/juiceshop-idor-basket-5.png)

**Impact**
Any authenticated user can view and modify another user's shopping basket, exposing their selected products and allowing tampering with their order.

**Remediation**
- Enforce server-side ownership checks: verify the basket ID belongs to the session's authenticated user before returning or modifying data.
- Consider using non-sequential, unguessable identifiers (UUIDs) in addition to access control checks.

**References**
- OWASP Top 10: A01:2021 - Broken Access Control
- CWE-639: Authorization Bypass Through User-Controlled Key

---

## Finding 3: Sensitive Configuration Accessible Without Authentication (Juice Shop)

| Field | Detail |
|---|---|
| Severity | Medium |
| CVSS 3.1 | 5.3  `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` |
| Affected URL/Parameter | `GET /rest/admin/application-configuration` |
| Vulnerability Type | Broken Access Control / Sensitive Information Disclosure |

**Description**
The application configuration endpoint, which is intended for administrative use, returns a full configuration object, including security-related parameters, without requiring any session cookie or authentication token.

**Proof of Concept**
1. Send `GET /rest/admin/application-configuration` to Repeater.
2. Remove the session cookie (`PHPSESSID`/session token) from the request, leaving only non-session cookies.
3. Resend, response returns `200 OK` with the full configuration body.

### Evidence

**Request/response with session cookie**
![Session cookies intact](../findings/juiceshop-and-testphp/juiceshop-config-with-cookie.png)

**Request/response with session cookie removed**
![Session cookies intact](../findings/juiceshop-and-testphp/juiceshop-config-without-cookie.png)

**Data Observed**
- Application configuration settings
- Security-related parameters
- Feature flags and environment details

**Impact**
Exposure of internal configuration to unauthenticated users increases the attack surface and could aid further targeted exploitation if combined with other findings.

**Remediation**
- Require valid administrative authentication and authorization checks on all `/admin/*` endpoints.
- Avoid exposing internal configuration details via any publicly reachable endpoint.

**References**
- OWASP Top 10: A01:2021 - Broken Access Control
- CWE-306: Missing Authentication for Critical Function

**Secondary note:** While testing the search feature (`GET /rest/products/search?q=`) for reflected XSS, a crafted `<iframe>` payload caused a `500 Internal Server Error` disclosing the raw SQL query and a SQLite syntax error, confirming the search parameter is vulnerable to SQL injection (error-based, schema disclosure only - `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`, 5.3). Not pursued as a standalone finding due to overlap with Finding 1; documented here for completeness. 
---

## Finding 4: SQL Injection in Login ID Parameter (DVWA)

| Field | Detail |
|---|---|
| Severity | Medium |
| CVSS 3.1 | 6.5  `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` |
| Affected URL/Parameter | `/DVWA/vulnerabilities/sqli/`  `id` parameter |
| Vulnerability Type | SQL Injection |
| Security Level Tested | Low |

**Description**
The SQL Injection page accepts a user ID and returns matching user records. The `id` parameter is not sanitized, allowing injection of SQL logic that returns all rows in the underlying table rather than a single matching record.

**Proof of Concept**
1. Log in to DVWA, set security level to Low.
2. Submit User ID: `1' OR '1'='1`
3. Response returns all user records instead of one.
4. Sent to Intruder with `id` as the payload position, Sniper attack, payload list: `1`, `1' OR '1'='1`, `' OR 1=1-- -`, `1' AND '1'='2`.
5. Intruder results showed varying response lengths across payloads, confirming different query behavior per payload (longer responses for payloads returning multiple rows).

### Evidence

**Proxy**
![DVWA SQLi](../findings/juiceshop-and-testphp/dvwa-proxy-sqli-normal.png)

**Repeater ID parameter modification `1' OR '1'='1`**
![DVWA SQLi Repeater](../findings/juiceshop-and-testphp/dvwa-repeater-sqli-attack.png)

**Sniper attack result showing column length**
![DVWA SQLi Sniper attack](../findings/juiceshop-and-testphp/dvwa-sniper-attack-sqli.png)

**Impact**
An authenticated low-privilege user can extract the full contents of the backend user table, exposing all application usernames and associated data.

**Remediation**
- Use parameterized queries/prepared statements for all database access.
- Apply input validation and least-privilege database accounts.

**References**
- OWASP Top 10: A03:2021 - Injection
- CWE-89: SQL Injection

---

## Finding 5: Reflected Cross-Site Scripting (DVWA)

| Field | Detail |
|---|---|
| Severity | Medium |
| CVSS 3.1 | 5.7  `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:N/A:N` |
| Affected URL/Parameter | `/DVWA/vulnerabilities/xss_r/`  `name` parameter |
| Vulnerability Type | Reflected Cross-Site Scripting |
| Security Level Tested | Low |

**Description**
The reflected XSS page echoes the `name` parameter directly into the page without encoding or sanitization, allowing injected script/markup to execute in the victim's browser.

**Proof of Concept**
1. Submit the following into the `name` field via the browser: `<iframe src="javascript:alert('Reflected XSS is here')">` (and a `<script>alert(1)</script>` variant).
2. The payload executes in the browser, confirming reflected XSS.
3. The response header `X-XSS-Protection: 0` confirms the browser's built-in XSS filter is disabled for this page.

**Note:** Resubmitting the identical raw payload directly through Burp Repeater did not trigger execution in the same way manual browser submission did; exploitation was confirmed via direct browser testing, with the request and reflected payload captured in HTTP history.

### Evidence

**Browser execution alert box**
![XSS alert box](../findings/juiceshop-and-testphp/xss-alert-box.png)

**HTTP history request showing payload in parameter**
![XSS](../findings/juiceshop-and-testphp/dvwa-proxy-xss.png)

**Repeater modified payload in parameter**
![XSS 2](../findings/juiceshop-and-testphp/dvwa-repeater-xss-2.png)

**Impact**
Since DVWA's session cookie (`PHPSESSID`) lacks the `HttpOnly` flag, a successful reflected XSS attack could be used to steal a victim's session cookie via a crafted link, enabling session hijacking. Exploitation requires a victim to click a malicious link (user interaction required).

**Remediation**
- HTML-encode all user input before rendering it in the page.
- Set the `HttpOnly` flag on session cookies to prevent script-based access.
- Implement a Content-Security-Policy header to restrict inline script execution.

**References**
- OWASP Top 10: A03:2021 - Injection (XSS)
- CWE-79: Improper Neutralization of Input During Web Page Generation

---

## Finding 6: Predictable Session Identifier (DVWA)

| Field | Detail |
|---|---|
| Severity | Medium |
| CVSS 3.1 | 6.5  `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:N` |
| Affected URL/Parameter | `/DVWA/vulnerabilities/weak_id/`  `dvwaSession` cookie |
| Vulnerability Type | Weak / Predictable Session Management |

**Description**
The Weak Session ID page issues `dvwaSession` cookie values that follow a short, sequential pattern rather than a cryptographically random value.

**Proof of Concept**
1. Load `/DVWA/vulnerabilities/weak_id/` and observe `Set-Cookie: dvwaSession=1`.
2. Reload/regenerate the session and observe the value increment to `Set-Cookie: dvwaSession=3`.
3. Manually changed the cookie value in Repeater; the server accepted the new value (`200 OK`) without error.

**Evidence**

**Response headers for sessions `1`** 
![Weak session ID 1](../findings/juiceshop-and-testphp/dvwa-proxy-weak-session-id-1.png)

**Response headers for modified session ID `3`**
![Weak session ID 3](../findings/juiceshop-and-testphp/dvwa-proxy-weak-session-id-3.png)

**Impact**
Session identifiers generated in a predictable, sequential manner could allow an attacker to enumerate and guess valid session values at scale. This test did not confirm full session hijacking (no victim-specific data or identity was observed to change with the guessed value), but the predictability itself is a meaningful weakness that would support brute-force session-guessing attacks in a real deployment.

**Remediation**
- Generate session identifiers using a cryptographically secure random number generator with sufficient length/entropy.
- Avoid any sequential or otherwise predictable component in session tokens.

**References**
- OWASP Top 10: A07:2021 - Identification and Authentication Failures
- CWE-330: Use of Insufficiently Random Values

---

## Summary Table

| # | App | Finding | CVSS | Severity |
|---|---|---|---|---|
| 1 | Juice Shop | Auth bypass via SQL injection | 9.1 | Critical |
| 2 | Juice Shop | IDOR on basket endpoint | 7.1 | High |
| 3 | Juice Shop | Admin config without authentication | 5.3 | Medium |
| 4 | DVWA | SQL injection (login ID) | 6.5 | Medium |
| 5 | DVWA | Reflected XSS | 5.7 | Medium |
| 6 | DVWA | Predictable session ID | 6.5 | Medium |