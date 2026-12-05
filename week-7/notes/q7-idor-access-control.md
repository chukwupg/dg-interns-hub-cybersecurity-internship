# Q7: Broken access control and IDOR - testing by changing IDs, roles and methods; MITRE T1078 and detection

## Testing approach
| Technique | What to change | What it reveals |
|---|---|---|
| ID manipulation | Change a numeric/sequential ID in a URL or body parameter | Whether the server checks that the requester owns that resource |
| Role manipulation | Change a role/privilege field, or access an admin-only URL as a regular user | Whether role checks are enforced server-side vs only hidden in the UI |
| Method manipulation | Try GET where only POST is expected, or PUT/DELETE where only GET is allowed | Whether the server restricts methods per endpoint, or if an unexpected method bypasses a check |

## Mapping to MITRE ATT&CK T1078 (Valid Accounts)
T1078 describes adversaries using legitimate (not necessarily their own) account credentials or sessions to gain or maintain access. IDOR and broken access control findings relate to this technique when the flaw lets an attacker act with the access level of another valid account without actually compromising that account's credentials, they're reusing the application's own trust in a valid session to reach data/actions meant for someone else.

## Detection opportunities
- Logging and alerting on a single session ID requesting a sequence of different resource IDs in a short time window (enumeration pattern).
- Monitoring for authenticated requests to endpoints that return data for IDs not previously associated with that session/user.
- Alerting on unexpected HTTP methods reaching sensitive endpoints (e.g. DELETE on a resource endpoint that's normally only read via GET).
- Correlating access logs with authorization logic, flag any 200 OK response on an object ID mismatch with the requesting account.

## How this shows up in my lab
- Juice Shop IDOR: `GET /rest/basket/{id}` returned another user's basket when the ID was changed (1 → 5), and a modifying request succeeded against that same ID, confirmed in Repeater.
- Juice Shop admin config: `/rest/admin/application-configuration` returned data with **no session cookie at all**, which is closer to missing authentication than role-based IDOR, but the detection principle is the same, unexpected access to a resource without matching authorization.