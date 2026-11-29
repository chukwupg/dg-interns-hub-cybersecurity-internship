# DVWA Manual Testing at Medium Security

## SQLi: Medium-level retest
- Quote-based payload (`1' ORDER BY 3-- -`) caused a 500 Internal Server Error, the query broke, but no data was returned. This suggests input is used without being wrapped in quotes, so a stray quote produces invalid SQL rather than being safely escaped.
- Quote-free UNION payload (`1 UNION SELECT version(), database()-- -`) returned the normal page with no visible extra output. The exact server-side cause wasn't confirmed (possible integer casting or query LIMIT).
- **Lesson:** Medium's filtering changed the failure mode (an error instead of clean escaping) but I could not get a clean confirmed bypass in the time available. A 500 error on malformed input is still a sign the query isn't using parameterized/prepared statements, so the underlying injection risk likely remains even though I couldn't fully demonstrate data extraction at this level.

![SQLi restest](../findings/payloads/sqli-500-error-medium.png)

## XSS Reflected: Medium-level retest
- Plain `<script>` payload was stripped/blocked (DVWA's Medium filter targets the literal string "script").
- Bypass payload: `<img src=x onerror="alert('You are hacked!')">` triggered the dialog, confirming the filter is a blocklist, not real output encoding.
- **Lesson:** Blocking a tag name doesn't stop XSS. The fix is output encoding for the HTML context, not keyword filtering.

![XSS restest](../findings/payloads/xss-dialog-firing-medium.png)

## Command Injection: Medium-level retest
- `;` separator was blocked (no output).
- `|` bypassed it: `127.0.0.1 | whoami` returned `www-data`.
- `||` did not execute `whoami` — not a filter block, just that `||` only runs the second command if the first fails, and `ping` succeeded.
- **Lesson:** Blacklisting specific separators (`;`, `&&`) misses others (`|`). The fix is avoiding the shell entirely, not filtering characters.ss