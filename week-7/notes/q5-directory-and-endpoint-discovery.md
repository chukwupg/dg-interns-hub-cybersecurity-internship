# Q5: Directory and endpoint discovery - wordlists, ffuf vs gobuster vs dirsearch, rate-limiting

## How wordlists work
A wordlist is a large list of common directory/file names. The tool requests each one against the target and checks the response (status code, size) to guess whether something real exists at that path. SecLists is a maintained collection of such wordlists for many purposes (directories, usernames, passwords, etc.).

## ffuf vs gobuster vs dirsearch
| Tool | Strengths | Notes from this lab |
|---|---|---|
| ffuf | Fast, flexible filtering (`-fc`, `-fs`, `-fw` to exclude noisy responses) | Used here; filtering by response size (`-fs`) was essential against Juice Shop's SPA wildcard behavior |
| gobuster | Simple, fast, good default output | Not run in this session, planned as comparison |
| dirsearch | Python-based, good for recursive scanning and many built-in extensions | Not used in this lab |

## Why rate-limit scans
Unthrottled scanning can overload a target or trigger lockouts/alerts on a real system. Even in a lab, it's good practice to document a sensible request rate (threads/delay) as it reflects real-world engagement rules of engagement.

## How this shows up in my lab
- Ran `ffuf` against Juice Shop (`:3000`) and DVWA (`/DVWA/`) using SecLists' `common.txt`.
- **Juice Shop produced a false-positive flood**: nearly every path returned `200 OK` with an identical response size (9984 bytes), because the app is a single-page application that serves its index page for any unmatched route rather than a real 404. Filtering with `-fs 9984` was required to surface genuine results: an open `/ftp` directory listing, a `/assets` redirect, `/.well-known/security.txt`, and a large `/Video` file.
- **DVWA's scan was clean** (real per-path status codes), and found a significant issue: the `.git` folder is exposed and fully readable (`HEAD`, `config`, `index`, `logs/`), along with `/config`, `/database`, `/docs`, `/external`, `/tests` directories, `php.ini`, and `phpinfo.php`. `.htaccess`/`.htpasswd` were correctly blocked (403).

- **Lesson learned:** automated discovery output must be sanity-checked against response size/content, not just status code; a tool can report hundreds of "findings" that are actually one false positive repeated.