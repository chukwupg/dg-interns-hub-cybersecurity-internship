# DVVWA Manual Testing at Low Security

## Finding 1: SQL Injection (DVWA, Low)

- **Module:** SQL Injection (`/DVWA/vulnerabilities/sqli/`), parameter `id`
- **Payloads:** `'` and `1' UNION SELECT version(), database()-- -`
- **Result:** `'` returned HTTP 500. The UNION payload returned the DB version (11.8.6-MariaDB) and database name (dvwa) in the page output.
- **Impact:** An attacker can read data from the database through user input, including other tables, and may be able to modify it. 
- **Fix:** Use prepared statements (parameterized queries). Give the app's DB account least privilege, validate input, and return generic error pages.

**CVSS v3.1:** Vector: AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H, Score: 8.8

### Evidence
![500 error](../findings/payloads/500-error.png)
![UNION output](../findings/payloads/union-output.png)

## Finding 2: Reflected XSS (DVWA, Low)

- **Module:** XSS Reflected (`/DVWA/vulnerabilities/xss_r/`), parameter `name`
- **Payload:** `<script>alert("You are hacked!")</script>`
- **Result:** The script ran in the browser and showed a dialog box with the message.
- **Impact:** Unsanitized input is reflected into the page and executed as JavaScript. In a real attack this could steal session cookies or perform actions as the victim.
- **Fix:** Encode output for the HTML context (e.g. `htmlspecialchars`), and add a Content-Security-Policy header. ZAP already flagged the missing CSP header separately.
- **CVSS v3.1:** vector AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N, score 6.1

### Evidence
![XSS Dialog  Box](../findings/payloads/reflected-xss.png) 

## Finding 3: OS Command Injection (DVWA, Low)

- **Module:** Command Injection (`/DVWA/vulnerabilities/exec/`), parameter: IP address input field
- **Payloads:** `127.0.0.1; whoami`
- **Result:** Ping output ran, followed by command output: `www-data` for the first, and the kernel/hostname string (`Ubuntu-Machine`, kernel 7.0.0-42-generic) for the second.
- **Impact:** Arbitrary OS commands run as the web server user (`www-data`). This is high severity: an attacker could read files, pivot further, or install malware, limited to what `www-data` can do.
- **Fix:** Avoid passing input to a shell. Use a language API (not `shell_exec`) with an allow-list, or validate input strictly as an IP address.
- **CVSS v3.1:** vector AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:L/A:N, score 6.4

### Evidence
![Cmd Injection](../findings/payloads/command-injection-dvwa-low-whoami.png)

![Cmd Injection](../findings/payloads/command-injection-dvwa-low.png)

## Finding 4: Stored XSS (DVWA, Low)

- **Module:** XSS Stored (`/DVWA/vulnerabilities/xss_s/`), message field
- **Payload:** `<script>alert(document.cookie)</script>`
- **Result:** The payload was saved to the database and executed automatically on every page load, not just at submission time.
- **Impact:** More severe than reflected XSS because the payload persists and runs for any visitor to the page, including other users or admins, without needing to click a crafted link. Could be used to steal session cookies.
- **Fix:** Encode output when displaying stored content, validate/sanitize input at submission, and add a Content-Security-Policy header.
- **CVSS v3.1:** vector AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H, score 8.8

### Evidence
![dialog firing on reload](../findings/payloads/xss-dialog-firing-on-reload.png)

## Finding 5: Unrestricted File Upload (DVWA, Low)

- **Module:** Upload (`/DVWA/vulnerabilities/upload/`)
- **Payload:** `shell.php` containing `<?php system($_GET["cmd"]); ?>`
- **Result:** The file uploaded with no type validation to `hackable/uploads/shell.php`. Browsing to `shell.php?cmd=id` executed the command, returning `uid=33(www-data) gid=33(www-data) groups=33(www-data)`.
- **Impact:** Full remote code execution as `www-data`. An attacker can run any command the web server user can run, read application files (e.g. DVWA's own config), and use this as a foothold.
- **Fix:** Validate file type by content (not extension or MIME header alone), store uploads outside the web root or disable script execution in the upload directory, and rename uploaded files.
- **CVSS v3.1:** vector AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:HAV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H, score 8.8

### Evidence 
![Upload success message](../findings/payloads/upload-successful.png)
![id output in browser](../findings/payloads/file-upload-id-output.png)

## Finding 6: Brute Force (DVWA, Low)

- **Module:** Brute Force (`/DVWA/vulnerabilities/brute/`)
- **Tool:** Hydra, http-get-form, rockyou.txt wordlist, authenticated with session cookie
- **Result:** Hydra recovered a valid admin password with no rate limiting or lockout.
- **Impact:** An attacker with network access can guess credentials indefinitely. No CAPTCHA, delay or lockout at Low level.
- **Fix:** Account lockout after N failed attempts, rate limiting, CAPTCHA (DVWA's own Insecure CAPTCHA module demonstrates this), and MFA.
- **CVSS v3.1:** vector AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N, score 9.1

### Evidence
![Hydra output](../findings/payloads/hydra-bruteforce-output.png)
