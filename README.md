# CodeAlpha Cyber Security — Task 3: Secure Coding Review

**Author:** Muhammad Abbubakar · Rustam, Mardan, Pakistan

For this task I sat down with a small Python login application
(Flask-style, SQLite) and read it slowly, line by line, the way an
attacker would. I checked what I found against the OWASP Top 10 (2021)
so I was not just guessing. Full report:
`Secure-Coding-Review-Report-CodeAlpha.pdf`

## What I found

| # | Problem | Severity |
|---|---|---|
| 1 | SQL injection in the login query | Critical |
| 2 | Passwords saved in plain text | High |
| 3 | Secret key written directly in the code | High |
| 4 | No input validation, very weak passwords allowed | Medium |
| 5 | Error messages reveal which usernames exist | Medium |
| 6 | No limit on login attempts (brute force) | Low |

The SQL injection was real, not theory — typing `' OR '1'='1` as the
username got straight past the login. For every finding I showed the
unsafe code, explained the risk without jargon, and then gave the fixed
version: parameterised queries, salted password hashing, secrets in
environment variables, proper validation, one generic error message,
and rate limiting. The report ends with a short checklist I now use on
my own code before I share anything.
