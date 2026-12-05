# Q3: HTTP in depth - methods, status codes, headers, cookies, CORS, content types

## HTTP methods
| Method | Purpose | Security note |
|---|---|---|
| GET | Retrieve a resource | Should not change server state; parameters are visible in URLs/logs |
| POST | Submit data (create/update) | Used for login, forms; body can carry sensitive data |
| PUT | Replace a resource | Can allow unauthorized writes if not access-controlled |
| DELETE | Remove a resource | High-impact if access control is missing |
| HEAD | Like GET, no body returned | Useful for checking headers without downloading content |
| OPTIONS | Lists allowed methods/CORS preflight | Can reveal more methods than expected (e.g. PUT/DELETE enabled) |
| PATCH | Partial update | Same access-control concerns as PUT |

## Status codes and security implications
| Code | Meaning | Security Implication |
|---|---|---|
| 200 | OK | Confirms a request succeeded; baseline for comparing injected vs normal responses |
| 201 | Created | Resource created; check if creation required proper authorization |
| 204 | No Content | Success with empty body; still worth checking what action it performed |
| 301/302 | Redirect | Can be abused for open-redirect attacks if the target URL is user-controlled |
| 400 | Bad Request | May leak input-validation logic in error messages |
| 401 | Unauthorized | Authentication required; a 401 vs 403 difference can leak account existence |
| 403 | Forbidden | Authenticated but not permitted; useful for mapping access control boundaries |
| 404 | Not Found | Baseline for "doesn't exist"; useful during directory discovery to spot false positives |
| 405 | Method Not Allowed | Reveals which methods ARE allowed via the `Allow` header |
| 500 | Internal Server Error | Can leak stack traces, SQL queries, file paths - seen directly in this lab |
| 502/503 | Bad Gateway / Service Unavailable | Can indicate backend failures worth investigating for DoS-type issues |

## Headers
| Header | Role | Security note |
|---|---|---|
| Server | Identifies server software | Version disclosure (e.g. `Apache/2.4.66 (Ubuntu)` seen on DVWA) |
| Set-Cookie | Issues a cookie | Flags (HttpOnly/Secure/SameSite) determine cookie theft risk |
| Access-Control-Allow-Origin | CORS policy | Wildcard `*` (seen on Juice Shop) allows any site to read the response |
| X-Content-Type-Options | MIME-sniffing protection | `nosniff` seen on Juice Shop, good practice |
| X-Frame-Options | Clickjacking protection | `SAMEORIGIN` seen on Juice Shop |
| X-XSS-Protection | Legacy browser XSS filter | `0` seen on DVWA's reflected XSS page, filter disabled |
| Content-Security-Policy | Restricts script/resource sources | Not observed on either lab target |

## Cookies and their flags
| Flag | Purpose | Observed in lab |
|---|---|---|
| HttpOnly | Blocks JavaScript access to the cookie | Not set on DVWA's `PHPSESSID` which enables cookie theft via XSS |
| Secure | Cookie only sent over HTTPS | Not applicable, both lab targets run plain HTTP |
| SameSite | Restricts cross-site sending (CSRF mitigation) | Not set on DVWA's `PHPSESSID` |

## CORS
- `Access-Control-Allow-Origin: *` was seen on every Juice Shop API response tested. This means any website can read these responses via JavaScript from a victim's browser, which is risky if the response contains sensitive or session-specific data.

## Content types
| Type | Example use |
|---|---|
| application/json | REST API responses, seen on all Juice Shop endpoints |
| text/html | Rendered pages, seen on DVWA pages |
| application/x-www-form-urlencoded | Form submissions, seen on DVWA login POST |
| multipart/form-data | File uploads (DVWA Upload page) |

## How this shows up in my lab
- DVWA login POST used `Content-Type: application/x-www-form-urlencoded`, returned a 302 redirect to `index.php`.
- Juice Shop's `/rest/admin/application-configuration` returned 200 with no auth, later confirmed as a finding.
- The search `q` parameter triggered a 500 with a leaked SQL query and stack trace, a direct example of the 500-code implication above.
- DVWA's `PHPSESSID` cookie lacked HttpOnly/Secure/SameSite, fed directly into the reflected XSS and weak session ID findings.