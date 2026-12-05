# Q2: Burp modules: purpose, example use, and Community limits

## Module table

| Module | Purpose | One Example Use |
|---|---|---|
| Proxy | Sits between browser and server; intercepts, edits and logs traffic | Catch a login POST and change a parameter before forwarding |
| Target | Site map and scope; shows what has been discovered | Set scope to the lab target so only in-scope traffic is logged |
| Repeater | Resend one request manually, edit it, compare responses | Change an ID in a request and see if another user's data comes back |
| Intruder | Automate many requests with payloads in marked positions | Try a list of IDs or passwords against one parameter |
| Decoder | Encode, decode and hash data (URL, Base64, HTML, hex) | Decode a Base64 cookie value to see what it contains |
| Comparer | Diff two requests or responses | Compare a normal response with a modified one to spot a difference |
| Sequencer | Test how random session tokens or similar values are | Check if session IDs look predictable |
| Logger | Record and filter all requests Burp makes | Review exactly which requests were sent during a test |

## Community Edition limits
| Limit | Effect |
|---|---|
| Intruder is throttled | Payload runs are slow, so choose payloads carefully |
| No scanner | No automated vulnerability scanning; testing is manual |
| No Discover Content | No built-in directory brute force, so use ffuf or gobuster instead |
| Temporary projects only | Work cannot be saved as a project file, so save screenshots and notes as you go |

## Typical workflow
- Proxy captures traffic -> Target builds the site map -> interesting request sent to Repeater -> repeated tests or lists go to Intruder -> Decoder and Comparer help analyse values and differences.

## How this shows up in my lab
- Used so far: Proxy (intercepted the DVWA login) and the HTTP history. Screenshots: [burp-proxy-setup](../findings/burp-proxy-setup/).
- Still to use this week: Target on Juice Shop and TestPHP, Repeater and Intruder for the confirmed vulnerabilities, and ffuf/gobuster where Discover Content is missing.
- Community limit I noticed in practice: none, because my list was short, it consist of about four payloads.