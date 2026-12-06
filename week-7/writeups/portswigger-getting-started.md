# Getting Started with Burp Suite

**Platform:** PortSwigger

**Category:** Documentation  

**Status:** Completed

## Overview
Introduction to Burp Suite's core workflow: intercept traffic, modify requests, scope a target, and manually test with Repeater.

## 1. Intercepting traffic (Burp Proxy)
- Proxy - Intercept - On, opened Burp's browser, visited a target site.
- Intercepted request held before reaching the server; forwarded or modified it.
- Proxy - HTTP history logs all traffic even with intercept off, useful for reviewing a session after browsing.

## 2. Modifying requests: price tampering
Lab: *Excessive trust in client-side controls*. Added a product to cart, intercepted the `POST /cart` request, and found the `price` parameter sent in cents by the client. Changed it from the real price to `1` and forwarded it, the item was added at the modified price.

**Vulnerability:** the server trusts a client-supplied price instead of recalculating it server-side. Classic business logic flaw.

## 3. Scoping a target
Lab: *Information disclosure in error messages*. HTTP history mixed target traffic with third-party requests (analytics, etc.). Added the lab host to **Target - Scope**, then filtered HTTP history to "Show only in-scope items", cut the noise.

## 4. Repeater: triggering information disclosure
Sent a `GET /product?productId=1` request to Repeater. Tried different numeric IDs (valid - product data, invalid - "Not Found"), then submitted a non-numeric value (`productId=invalid`). The server returned a stack trace disclosing **Apache Struts 2.3.31**.

**Vulnerability:** verbose error handling exposes internal framework/version details, useful recon data for an attacker, and a textbook information disclosure finding.

## 5. Scanner and reporting (Professional-only, read for awareness)
Covered crawling → auditing workflow and HTML report generation. Not usable in Community Edition, but useful to know the full Burp workflow this internship's VAPT report structure is modeled on.

## Lesson Leanrt
- The browser UI doesn't show everything a request actually contains, Repeater and Proxy expose the real data being sent.
- Client-supplied values (like price) should never be trusted for business-critical logic.
- Verbose errors leak information that helps attackers fingerprint the stack.
- Scoping keeps testing focused and avoids touching out-of-scope hosts.

## How this shows up in my lab
Directly mirrors my Task 1 setup (Proxy, FoxyProxy, CA cert) and Task 2 recon (Site map / scope on Juice Shop and DVWA), and the verbose-error lesson matches my own finding where a failed XSS payload on Juice Shop's search leaked a raw SQL query via a 500 error.

## References
- [PortSwigger - Getting Started with Burp Suite](https://portswigger.net/burp/documentation/desktop/getting-started)