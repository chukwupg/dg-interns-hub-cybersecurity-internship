# Q8: Reporting for Two Audiences, and Risk-Based Prioritization

## Executive audience
- Business risk framed in plain language: what could happen, to what data/system, and how likely/severe.
- No command-line output, no CVE IDs as the headline, those go in an appendix.
- Usually 1–2 pages: summary of findings by risk level, overall security posture, and a short remediation roadmap.

## Technical audience
- Full reproduction steps: exact commands, tool versions, screenshots of output, CVSS vector strings, module names used.
- Enough detail that another engineer could reproduce or verify the finding and apply the fix.

## Prioritizing remediation with a risk matrix
A simple **Likelihood × Impact** grid (e.g. Low/Medium/High on each axis) sorts findings into priority tiers. CVSS 3.1 base scores feed this (a 9.1 "Critical" with low attacker complexity sits in the top-right "fix immediately" cell; a low-impact, hard-to-reach/exploit finding sits bottom-left and can wait). The point is to fix what matters most first, not just what's easiest.

## How this shows up in my lab
My capstone PDF report is split into exactly this structure: Part A (attack findings with CVSS) Part B (technical detail) and Part C (lessons learned/roadmap, closer to the executive framing); the risk matrix sorts the Metasploitable 2 findings (vsftpd backdoor, Samba usermap_script, plus whatever OpenVAS/Nessus adds) by priority.`