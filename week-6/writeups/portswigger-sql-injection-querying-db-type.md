# PortSwigger Writeup: SQL Injection — Querying DB Type and Version (Oracle)

- **Goal:** Use a UNION attack in the product category filter to display the Oracle database version string.
- **Lab URL:** https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle
- **Method:** Modified the `category` parameter in Burp Suite. First confirmed the query returns 2 text columns with a probe payload against Oracle's `dual` table, then queried Oracle's version view.
- **Payloads:**
  - `'+UNION+SELECT+'abc','def'+FROM+dual--` (confirm 2 text columns)
  - `'+UNION+SELECT+BANNER,+NULL+FROM+v$version--` (extract version string)
- **Output:** The product listing page displayed the Oracle database version banner.
- **What I learned:** I learnt how a UNION-based attack extracts database information, and that the column count and data types must match the original query. Oracle needs a FROM clause (the DUAL table) and has its own version view, so payloads must be tailored to the database engine. Fingerprinting the database is a key step before deeper exploitation.
- **Lab status:** Solved

## Evidence
![Solved Confirmation](../findings/completed-rooms-and-labs/portswigger-sql-injection-querying-db-type.png)