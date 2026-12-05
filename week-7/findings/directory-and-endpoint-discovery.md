## Directory/Endpoint Discovery: Site Map Comparison

### Juice Shop (http://192.168.98.129:3000)
- Wordlist: SecLists `Discovery/Web-Content/common.txt`
- Command: `ffuf -u http://192.168.98.129:3000/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -mc 200,301,302,403 -o ~/dgintern-w7/ffuf-juiceshop.json -of json`
- Note: Juice Shop is a single-page app that returns `200 OK` with an identical response (9984 bytes) for almost every unmatched path. This produced a large false-positive set, filtered out by response size (`-fs 9984`) to find genuine results.

| Hidden endpoint | In manual site map? | Notes |
|---|---|---|
| `/ftp` | No | Open directory listing (11327 bytes) brief's own named example of a hidden Juice Shop endpoint |
| `/assets` | No | 301 redirect to a static assets folder |
| `/.well-known/security.txt` | No | Legitimate security contact file |
| `/Video` | No | Large media file (2.2MB) |
| `/handle`, `/handler`, `/handlers` | No | Returned empty (0-byte) responses, distinct from the SPA baseline |

All five were **not** part of the manually-browsed site map from Task 2, confirming active discovery found real paths that passive browsing missed.

### DVWA (http://192.168.98.129/DVWA/)
- Wordlist: SecLists `Discovery/Web-Content/common.txt`
- Command: `ffuf -u http://192.168.98.129/DVWA/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -mc 200,301,302,403 -o ~/dgintern-w7/ffuf-dvwa.json -of json`

| Hidden endpoint | In manual site map? | Notes |
|---|---|---|
| `.git` (+ `HEAD`, `config`, `index`, `logs/`) | No | **Exposed version control folder**, full repo history readable, a real security issue |
| `/config` | No | Directory, likely holds DB credentials |
| `/database` | No | Directory |
| `/docs` | No | Directory |
| `/external` | No | Directory |
| `/tests` | No | Directory |
| `php.ini` | No | PHP configuration file readable |
| `phpinfo.php` | No | PHP info page |
| `security.txt` | No | Found |
| `.htaccess`, `.htpasswd` | No | Correctly blocked (403), good control, not a finding |

None of DVWA's discovered paths were part of the original manual site map either, active discovery found 10 real hidden paths the UI never linked to.

### Evidence

**Juiceshop result unfiltered**
![Juiceshop unfiltered](../findings/juiceshop-and-testphp/ff-output-unfiltered-juiceshop.png)

**Juiceshop result filtered**
![Juiceshop filtered](../findings/juiceshop-and-testphp/ff-output-filtered-juiceshop.png)

**DVWA result**
![DVWA result](../findings/juiceshop-and-testphp/ff-output-dvwa.png)