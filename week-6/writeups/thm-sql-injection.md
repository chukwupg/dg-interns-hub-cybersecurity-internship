# TryHackMe Writeup: SQL Injection

- **Goal:** Learn and practice SQL injection across in-band, blind (boolean and time-based), and out-of-band techniques, including an authentication bypass.
- **Room URL:** https://tryhackme.com/room/sqlinjectionlm
- **Completion:** 100% (10/10 tasks)
- **Focus:** Web Application Security | SQL Injection | Database Exploitation

## 1. Overview

SQL Injection (SQLi) is a web application vulnerability that occurs when an application incorporates user-controlled input into SQL queries without properly separating data from executable SQL instructions. An attacker can manipulate the application's database queries to retrieve sensitive information, bypass authentication, access restricted records, or potentially modify and delete database contents.

This room explores SQL injection from both an attacker's and a defender's perspective, covering SQL fundamentals, several exploitation techniques, and remediation.

## 2. Learning Objectives

By completing this room, I developed an understanding of:
- How SQL injection vulnerabilities occur in web applications
- The role of SQL syntax, operators, comments, and query structure in exploitation
- How to identify potential SQL injection points in application inputs
- In-band SQL injection, including error-based and UNION-based techniques
- Blind SQL injection through authentication bypass
- Boolean-based and time-based blind SQL injection
- Out-of-band SQL injection and alternative data extraction channels
- How prepared statements and other security controls prevent SQL injection

## 3. Technical Background

- **SQL:** language used to communicate with relational databases; retrieve, insert, update, delete.
- **DBMS:** software that manages databases and processes SQL queries.
- **Tables:** structures that organise information into rows and columns.
- **SQL Comments:** can be abused in injection to neutralise the rest of an application's original query.
- **UNION Operator:** combines results of multiple SELECT statements, abused in injection to retrieve data from other tables through a vulnerable query.

## 4. Practical Learning and Exploitation Techniques

### Task 5: In-Band SQL Injection

**Error-Based:** exploits database errors exposed by the application. A crafted input causing a DB error can reveal the DBMS in use, query structure, or table/column information - valuable for further exploitation.

**UNION-Based:** abuses the UNION operator to combine the app's original query with an injected SELECT, retrieving data from tables not meant to be accessible. Requires matching the column count and compatible structure of the original query.

**Lesson:** In-band SQLi is especially dangerous because results return directly through the application's normal response.

### Task 6: Blind SQL Injection - Authentication Bypass

Blind SQLi occurs when the application doesn't directly display query results or useful errors. In an authentication bypass, a login query built unsafely can be manipulated so the password-check condition always evaluates TRUE, granting access without a legitimate password.

**Security implication:** Authentication built on dynamically constructed SQL can be compromised even when results and errors are hidden.

### Task 7: Blind SQL Injection - Boolean-Based

Uses differences in application responses to determine whether an injected condition is TRUE or FALSE e.g. a TRUE condition might confirm a username exists, FALSE might not. Repeating this lets an attacker infer database names, tables, columns, and values character by character.

**Lesson:** Even a subtle response difference becomes an information-disclosure channel when conditions can be repeatedly tested.

### Task 8: Blind SQL Injection - Time-Based

Used when there's no visible difference between TRUE/FALSE responses. A conditional delay (e.g. MySQL's `SLEEP()`) is injected: TRUE introduces the delay, FALSE doesn't. Information is inferred one character at a time from response timing instead of content.

**Challenges:** many requests needed, network latency can mislead, DB config/security controls may block delay functions, rate limiting complicates enumeration.

**Lesson:** Lack of visible feedback doesn't mean a SQLi vulnerability can't be exploited - timing is an alternative channel.

### Task 9: Out-of-Band SQL Injection

Uses a separate communication channel (commonly DNS or HTTP) to exfiltrate data: a crafted query causes the DB server to make an external request to an attacker-controlled system. Relevant when the app shows no query results and other techniques are ineffective - but depends on the DB server's ability to make that external connection.

**Lesson:** Data doesn't always have to pass through the vulnerable app's HTTP response.

### Task 10: Remediation

1. **Prepared statements / parameterized queries:** the primary defense; separates query instructions from user data.
2. **Input validation:** enforce expected format/type/length as an additional layer, not a replacement.
3. **Least privilege:** DB accounts should only have the permissions their function needs.
4. **Secure error handling:** log errors securely; show generic messages to users.
5. **Secure database configuration:** disable unneeded DB functionality, restrict external network access.
6. **Security testing:** regular code review, pentesting, and automated testing across all input points.

## 5. Comparison of SQL Injection Techniques

| Technique | How it works | Feedback mechanism |
|---|---|---|
| Error-Based | Exploits database errors to reveal information | Database error messages |
| UNION-Based | Combines query results to retrieve additional data | Application response |
| Authentication Bypass | Manipulates authentication query logic | Login success or failure |
| Boolean-Based Blind | Uses TRUE/FALSE conditions to infer information | Response differences |
| Time-Based Blind | Uses conditional delays to infer information | Response timing |
| Out-of-Band | Uses an external communication channel to retrieve information | DNS/HTTP interactions |

## 6. What I Learned

This room strengthened my understanding of SQL injection beyond just recognizing vulnerable input fields. A major takeaway was how different techniques achieve similar goals through different feedback mechanisms: in-band is most direct since results return in the response; blind techniques (boolean, time-based) substitute indirect signals when direct output isn't available; and out-of-band goes further, extracting data through an entirely separate channel.

Another key lesson: hiding errors or suppressing visible output doesn't eliminate the vulnerability - the underlying query construction has to actually be fixed. Prepared statements and parameterized queries remain the primary defense because they stop user input from ever being interpreted as part of the query structure.

## 7. Room Completion Evidence

**Status:** 100% Complete (10/10 Tasks)

![TryHackMe SQL Injection room at 100% completion](../findings/completed-rooms-and-labs/thm-sql-injection.png)

## References
- [TryHackMe SQL Injection](https://tryhackme.com/room/sqlinjectionlm)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)