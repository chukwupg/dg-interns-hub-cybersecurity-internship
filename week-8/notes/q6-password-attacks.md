# Q6: Password Attacks - Online vs Offline, and Defenses

| Attack Type | Tool | Defense |
|---|---|---|
| Online (guesses submitted live against the service) | Hydra | Account lockout after Nth failed attempts, rate limiting, MFA |
| Offline (cracking a stolen hash with no live interaction) | Hashcat | Strong, slow hashing algorithms (bcrypt, scrypt, Argon2) with per-user salts |
| Offline | John the Ripper | Same as above, plus restricting who can read `/etc/shadow` or equivalent credential stores |

## Why this matters
- **Online attacks** are slow and noisy, easy to detect (failed-login spikes) and easy to throttle (lockout, MFA).
- **Offline attacks** happen after a hash dump is already stolen, so the only real defense is making the hash itself expensive/slow to crack (strong KDFs) and salted (to stop pre-computed rainbow-table lookups). Lockouts don't apply once the attacker has the hash locally.
- **MFA** defeats both categories because a correct password alone is no longer sufficient.

## How this shows up in my lab
My SSH brute-force step (Task 4, repeating the Week 4 Hydra attack) against Ubuntu-Machine (`192.168.98.129`) is the online example; I don't have offline hash-cracking in this week's hands-on tasks, but I note it here since the brief asks for the full picture.