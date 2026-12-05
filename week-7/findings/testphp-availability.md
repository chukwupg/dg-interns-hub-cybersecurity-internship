## TestPHP availability
- **Target:** http://testphp.vulnweb.com (public, light testing only)
- **Attempt:** 05/12/2026 T 12:29 AM from Kali (NAT) and from the host machine
- **Result:** Firefox "can't establish a connection"; sister site testasp returned HTTP 500; `curl -I` result: 
```bash
┌──(kali㉿kali)-[~/dgintern-w7]
└─$ curl -I --max-time 15 http://testphp.vulnweb.com
curl: (28) Connection timed out after 15004 milliseconds
```

![testphp unavailable](../findings/juiceshop-and-testphp/testphp-unavailable.png)

- **Conclusion:** the target appeared unavailable on my side and on the host, so recon could not be completed.

- **Substitute:** DVWA in my isolated lab (192.168.98.129), mapped with the same method (see section below).

## DVWA recon (http://192.168.98.129/DVWA/)

### Endpoints
| # | Endpoint | Method | Status | Notes |
|---|---|---|---|---|
| 1 | /DVWA/login.php | POST | 302 | Redirects to `index.php`; sets `PHPSESSID`; body 88 bytes |
| 2 | /DVWA/vulnerabilities/brute/ | GET | 200 | Brute Force page (4432 bytes) |
| 3 | /DVWA/vulnerabilities/exec/ | GET | 200 | Command Injection page (4596 bytes) |
| 4 | /DVWA/vulnerabilities/csrf/ | GET | 200 | CSRF page (5864 bytes) |
| 5 | /DVWA/vulnerabilities/upload/ | GET | 200 | File Upload page (4489 bytes) |
| 6 | /DVWA/vulnerabilities/sqli/ | GET | 200 | SQL Injection page (4567 bytes) |
| 7 | /DVWA/vulnerabilities/xss_r/ | GET | 200 | Reflected XSS page (4723 bytes); `X-XSS-Protection: 0` |

- Also seen in `Referer` headers (visited): `/DVWA/index.php`, `/DVWA/vulnerabilities/fi/?page=include.php`, `/DVWA/vulnerabilities/xss_d/`, `/DVWA/vulnerabilities/captcha/`.

### Parameters
| Parameter | Location | Seen at | Example value |
|---|---|---|---|
| `page` | Query string | /DVWA/vulnerabilities/fi/ | include.php |
| `security` | Cookie | all requests | low |
| `PHPSESSID` | Cookie | all requests | 8b09f8...... |
| `language`, `welcomebanner_status` | Cookie | all requests | en, dismiss |

### Cookies
| Name | Set by | Flags observed | Notes |
|---|---|---|---|
| PHPSESSID | Server (`Set-Cookie`) | `expires` +24h, `Max-Age=86400`, `path=/` | No `HttpOnly`, `Secure` or `SameSite` attribute appears in the Set-Cookie line |
| security | Client/app | not seen in a Set-Cookie here | Value `low` is sent back on every request |
| language, welcomebanner_status | Client/app | not seen in a Set-Cookie here | |

### Response headers seen
| Header | Value | Security note |
|---|---|---|
| Server | Apache/2.4.66 (Ubuntu) | Discloses server software and version |
| Cache-Control / Pragma / Expires | no-store/no-cache, 1981 and 2009 dates | Prevents caching of sensitive pages |
| X-XSS-Protection | 0 (on xss_r) | Browser XSS filter turned off for that page |
| Content-Type | text/html;charset=utf-8 | HTML pages |
| Location | index.php (login 302) | Post-login redirect |

- Not seen in these responses: Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security, X-Powered-By.
- Traffic is plain HTTP, so credentials and the session cookie travel unencrypted.

### Stack
- Apache 2.4.66 on Ubuntu; PHP (the `.php` pages and `PHPSESSID`); DVWA application. PHP version: 8.5.4.

### Screenshots: 

**Sitemap**
![site map](../findings/juiceshop-and-testphp/site-map-dvwa.png)

![HTTP history](../findings/juiceshop-and-testphp/http-history-dvwa.png)

