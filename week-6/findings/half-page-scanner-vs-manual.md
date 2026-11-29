# Scanner vs Manual Testing

ZAP's automated scan found 35 alerts, including confirmed High-risk hits for
reflected XSS, stored XSS, SQL injection and command injection on DVWA at Low.
It was fast and thorough for passive issues: missing security headers, cookie
flags, CSP problems and information disclosure all showed up without any manual
effort.

**What it missed entirely:**
- **Unrestricted file upload.** No alert was raised for the Upload module,
  even though a PHP web shell uploaded with no validation and gave full
  command execution as www-data. ZAP's spider likely never found a reason to
  submit a file there.
- **Brute force / weak credential handling.** The scan only logged the login
  page as an "Authentication Request" (informational). It never attempted
  credential guessing, and a real admin password was recoverable with Hydra
  and a wordlist in minutes.

**What it got right but needed manual confirmation:**
- The SQL injection alert was raised at Low confidence from a single quote
  causing an error. I confirmed it manually with a UNION payload that
  extracted the database version and name.
- Several Medium-level filter bypasses (the `<img onerror=...>` XSS payload,
  the `|` command injection separator) would never appear in an automated
  report, since the scanner doesn't know the application's intent or retry
  with creative payloads after a block.

**Lesson:** 
A scanner is good at at catching passive misconfigurations, but it has no sense of what the application is for, so it can't test workflows like file upload or authentication the way a person reasoning about the app can. 

It also can't tell the difference bWrite me the finihsed notes Q1etween a filter that blocks an attack and a filter that just changes the attacker's syntax. Manual testing is what sactually proves impact and finds the bypasses.