# Q8: Anatomy of a professional finding - template with all required fields

## Why each field matters
| Field | Purpose |
|---|---|
| Title | Quickly identifies the issue type and location |
| Severity and CVSS | Standardizes impact so stakeholders can prioritize fixes |
| Affected URL/parameter | Pinpoints exactly where the issue is, for retesting |
| Description | Explains the root cause in plain terms |
| Proof-of-concept steps | Lets anyone reproduce the issue exactly |
| Evidence | Screenshots/requests that prove the claim, not just assertion |
| Impact | Translates the technical issue into business risk |
| Remediation | Actionable fix guidance, not just "fix it" |
| References | Ties the finding to known standards (CWE, OWASP) for credibility |

## Finding template
```md
### Finding: [Title]
| Field | Detail |
|---|---|
| Severity | [Critical/High/Medium/Low] |
| CVSS 3.1 | [score] - `[vector string]` |
| Affected URL/Parameter | [URL - parameter name] |
| Vulnerability Type | [e.g. SQL Injection, IDOR, XSS] |

**Description**
[What the vulnerability is and why it exists]

**Proof of Concept**
1. [Step]
2. [Step]
3. [Step]

**Evidence**
- [Screenshot/request-response reference]

**Impact**
[What an attacker could do with this]

**Remediation**
[Concrete fix]

**References**
- [OWASP/CWE reference]
```

## How this shows up in my lab
- Used this exact template for all 6 findings in Task 3 (Juice Shop auth bypass, IDOR, admin config exposure; DVWA SQLi, reflected XSS, weak session ID), see Findings folder: [findings/webapp-testing-findings.md](../findings/webapp-testing-findings.md).