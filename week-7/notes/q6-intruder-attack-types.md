# Q6: Intruder attack types - Sniper, Battering Ram, Pitchfork, Cluster Bomb

| Attack Type | How it works | Example use |
|---|---|---|
| Sniper | One payload set, cycles through each marked position one at a time, other positions stay at their original value | Testing a single parameter for SQLi by trying a payload list against the `id` parameter only, used in Task 3 against DVWA's SQLi page |
| Battering Ram | One payload set, but the **same** payload value is inserted into **all** marked positions simultaneously | Testing a login form where username and password fields should both receive the same guessed value (e.g. testing if "admin" works as both fields) |
| Pitchfork | Multiple payload sets, one per position, all lists advance **together** in lockstep (payload 1 position A pairs with payload 1 position B, etc.) | Testing a list of usernames against a matching list of passwords (paired credential testing), one pair per request |
| Cluster Bomb | Multiple payload sets, but every **combination** of values across positions is tried | Brute-forcing a login form with every combination of a username list against a password list |

## Choosing the right attack type
- Sniper: single-parameter fuzzing (most common for injection testing).
- Battering Ram: when the same value logically belongs in multiple spots.
- Pitchfork: when payload lists are already paired/correlated.
- Cluster Bomb: full brute-force across independent value sets, most thorough, but also the slowest, which matters given Community's throttled Intruder.

## How this shows up in my lab
- Used **Sniper** against DVWA's SQLi `id` parameter with four payloads (`1`, `1' OR '1'='1`, `' OR 1=1-- -`, `1' AND '1'='2`), comparing response lengths to identify which payload altered the query's behavior.
- Given Community's throttling, a Cluster Bomb run against a login form would be significantly slower, worth noting as a practical limitation in the report.