## Juice Shop recon (http://192.168.98.129:3000)

### Endpoints
| # | Endpoint | Method | Status | Notes |
|---|---|---|---|---|
| 1 | /api/Products/24?d=Fri%20Dec%2004%202026 | GET | 200 | JSON product record; ID in the path |
| 2 | /api/Challenges/?name=Score%20Board | GET | 200 | Filters challenges by name; response includes `scoreBoardChallenge` |
| 3 | /api/Feedbacks/ | GET | 200 | JSON list of feedback entries (1734 bytes) |
| 4 | /rest/admin/application-configuration | GET | 200 | Large JSON config (36154 bytes); path contains "admin" |
| 5 | /rest/memories/ | GET | 200 | JSON list; entries contain a `UserId` field (e.g. 13) |

### Parameters
| Parameter | Location | Seen at | Example value |
|---|---|---|---|
| `24` (product ID) | URL path | /api/Products/24 | 24 |
| `d` | Query string | /api/Products/24 | Fri Dec 04 2026 (URL-decoded) |
| `name` | Query string | /api/Challenges/ | Score Board |
| `security` | Cookie | all requests | low |
| `language` | Cookie | all requests | en |
| `welcomebanner_status` | Cookie | all requests | dismiss |

### Cookies
- Sent on every request: `security=low; language=en; welcomebanner_status=dismiss`.
- No session token or Authorization header appears in these five requests.
- `Set-Cookie` flags (HttpOnly, Secure, SameSite)

### Response headers seen
| Header | Value | Security note |
|---|---|---|
| Access-Control-Allow-Origin | `*` | Any origin can read these responses (wildcard CORS) |
| X-Content-Type-Options | nosniff | Good: blocks MIME sniffing |
| X-Frame-Options | SAMEORIGIN | Good: limits framing to same origin |
| Permissions-Policy | payment=(self) | Restricts the payment feature |
| X-Recruiting | /#/jobs | Custom header that points to a path |
| ETag, Vary | present | Caching headers |
| Content-Type | application/json; charset=utf-8 | REST/JSON API |

- Not seen in these five responses: Content-Security-Policy, Strict-Transport-Security (the lab runs HTTP), Server, X-Powered-By.

### Technology stack
- Observed: JSON REST API on port 3000, split into `/api/` and `/rest/` paths.
- Juice Shop is documented as a Node.js app with an Angular front end. 

### Screenshots: 

**Sitemap**
![site map](../findings/juiceshop-and-testphp/site-map.png)

**HTTP History**
![HTTP history](../findings/juiceshop-and-testphp/http-history-juiceshop.png)