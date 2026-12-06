# TryHackMe - Burp Suite: Repeater

**Platform:** TryHackMe

**Difficulty:** Beginner

**Completion:** 100%

## Overview
Introduction to Repeater's core workflow: capture a request, isolate it in its own workspace, modify it freely, and compare responses, without repeating the full browser interaction each time.

## Core workflow
1. Intercept a request in Proxy.
2. Send to Repeater.
3. Edit headers, params, cookies, or body.
4. Send and compare the response (status, headers, body, errors) against the baseline.

## Supporting features
- **Message Analysis Toolbar:** helps inspect/manipulate encoded or structured message content.
- **Inspector:** structured breakdown of a request's parameters, cookies, and headers, instead of reading raw text.

## Practical applications covered
- **Input validation testing:** submit unexpected/invalid values, observe handling.
- **Authentication testing:** manipulate login/session-related request values.
- **Business logic testing:** check whether server-side rules are actually enforced vs. assumed.
- **Access control testing:** modify identifiers/session info to probe permission checks.

## Lesson Learnt
- Repeater gives one-request-at-a-time control, essential for isolating cause and effect instead of guessing from full-page behavior.
- A request that looks harmless in the browser can hide parameters worth testing once isolated.
- This is the same tool and workflow I used directly in Task 3 of this project (DVWA SQLi/XSS, Juice Shop auth bypass and IDOR).

## Evidence
![Room completed](../findings/completed-rooms-and-labs/thm-burp-repeater.png)

## References
- [TryHackMe - Burp Suite: Repeater](https://tryhackme.com/room/burpsuiterepeater)