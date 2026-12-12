# Q5: Linux Privilege Escalation Concepts

## SUID binaries
A SUID ("set user ID") bit on an executable makes it run with the file owner's privileges (often root) regardless of who executes it. If a SUID binary can be made to run arbitrary commands (e.g. an interpreter, or a binary with a shell escape, like some versions of `find`, `vim`, `less`), a low-privileged user can escalate to root.

## Sudo misconfiguration
If `sudoers` grants a user permission to run a specific command as root without a password, and that command can spawn a shell, read/write arbitrary files, or execute arbitrary code (e.g. unrestricted `sudo` on `vim`, `less`, or a custom script with no input validation), it becomes a privilege escalation path (`sudo -l` is the usual reconnaissance step).

## Cron job misconfiguration
A root-owned cron job that executes a script writable by a lower-privileged user (because of loose file/folder permissions) lets that user inject code which then runs with root's privileges the next time the job fires.

## How this shows up in my lab
Metasploitable 2 is an old, intentionally vulnerable distro, a good conceptual reference point, but I'm not exploiting privesc on it this week, just documenting the categories, per the brief.