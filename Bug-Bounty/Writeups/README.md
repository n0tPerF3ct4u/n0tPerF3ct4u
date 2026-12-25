# n0tPerF3ct4u | Bug Bounty Write-ups

A learning-focused collection of web security notes and authorized lab write-ups.

> **Important:** These documents are educational guides, not claims that a real target was tested or found vulnerable. Add only observations you personally verified in an authorized lab or an in-scope program. Never publish secrets, personal data, private URLs, or unapproved findings.

## Collection

| Mission | Topic | File |
|---|---|---|
| 001 | Reflected Cross-Site Scripting | [Reflected-XSS.md](Reflected-XSS.md) |
| 002 | Stored Cross-Site Scripting | [Stored-XSS.md](Stored-XSS.md) |
| 003 | Insecure Direct Object Reference | [IDOR.md](IDOR.md) |
| 004 | SQL Injection | [SQL-Injection.md](SQL-Injection.md) |
| 005 | Broken Access Control | [Broken-Access-Control.md](Broken-Access-Control.md) |
| 006 | Cross-Site Request Forgery | [CSRF.md](CSRF.md) |
| 007 | Server-Side Request Forgery | [SSRF.md](SSRF.md) |
| 008 | Path Traversal | [Path-Traversal.md](Path-Traversal.md) |
| 009 | File Upload Security | [File-Upload.md](File-Upload.md) |

## Write-up standard

For each lab, record:
1. Authorized scope and lab name.
2. Preconditions and test account roles.
3. Reproducible steps, without exposing secrets.
4. Expected versus observed behavior.
5. Sanitized evidence.
6. Impact supported by evidence.
7. Root cause and remediation.
8. References.

**Status convention:** `Learning Guide` means the topic is being studied; `Lab Verified` should be used only after personally reproducing the issue in the named authorized lab.

Project: **n0tPerF3ct4u**  
Mindset: *Think like an attacker. Secure like a defender.*
