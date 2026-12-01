## SQL Injection – Authentication Bypass on Login Form

Tested on a local, intentionally vulnerable training app (OWASP Juice Shop) at `http://127.0.0.1:3000`. Date: 2026-11-28 | Tools: Firefox + PwnFox

### Summary
The login form's Email field is passed to the backend in a way that allows a classic boolean-based SQL Injection payload to bypass password verification entirely. Submitting `' or 1=1--` as the email, together with any arbitrary password, authenticates the attacker without knowing any valid credentials. Juice Shop's own "Login Admin" challenge confirms the resulting session corresponds to the administrator account.

| Field | Value |
|---|---|
| Vulnerability | SQL Injection – Login Authentication Bypass |
| Category | OWASP Top 10 – A03:2021 Injection |
| Endpoint | Login form submission, `POST /rest/user/login` (Email field). The underlying HTTP request/response was not captured via Burp in these screenshots — only the browser-side payload entry and the resulting authenticated state are documented. |
| Authentication | None required — this is the authentication bypass itself; no valid credentials are needed |
| Impact | Confidentiality / Integrity — complete authentication bypass, resulting in an authenticated session for an arbitrary account (here, the administrator) |
| Challenge solved | OWASP Juice Shop score board — "Login Admin": *Log in with the administrator's user account.* Confirmed solved (success banner captured). Unrelated challenges ("Error Handling", "Privacy Policy", "Score Board") were also already solved earlier in the same session and appear in the same screenshot. |

### Test Accounts
| Role | Email | User ID | ID | content |
|---|---|---|---|---|
| Attacker | `' or 1=1--` (SQL Injection payload used in place of an email) | Not specified | Not specified | Password field contained an arbitrary 3-character value; its content is irrelevant to the bypass |
| Victim | Administrator account (exact email/user ID not shown in these screenshots) | Not specified | Not specified | Account the attacker ended up authenticated as, per the "Login Admin" challenge confirmation |

### Steps to Reproduce
1. On the Login page, the Email field is filled with the payload `' or 1=1--` and the Password field with an arbitrary value, then the form is submitted.

[Login form with the SQL Injection payload `' or 1=1--` entered in the Email field](images/01-sqli-payload-in-login-form.png)

2. The application logs the attacker in and redirects to the home page. The challenge tracker immediately displays "You successfully solved a challenge: Login Admin (Log in with the administrator's user account.)", confirming the session now belongs to the administrator account, despite no valid credentials having been supplied.

[Home page after submission: "Login Admin" challenge-solved banner, alongside other previously solved challenges](images/02-login-admin-challenge-solved.png)

### Result
The attacker is authenticated as the administrator account purely by exploiting the unsanitized Email field, with no knowledge of any real username or password — confirmed by Juice Shop's own challenge tracker.

### Root Cause
The login endpoint builds its database query by directly concatenating the user-supplied Email value instead of using parameterized queries/prepared statements. The payload `' or 1=1--` closes the intended string literal and appends a condition that is always true, then comments out the rest of the query (including the password check). This causes the query to match the first user record in the database (the administrator account) and treats the login as successful regardless of the password supplied.

### Impact
Any unauthenticated attacker can fully bypass the login mechanism and gain access to an arbitrary account — in this case the administrator account — without any valid credentials, social engineering, or brute-forcing. This represents a complete authentication-bypass vulnerability that can lead to full administrative compromise of the application and all user data it protects.

### Remediation
- Use parameterized queries / prepared statements (or a safe ORM query-builder method) for all database access involving user-supplied input; never build SQL via string concatenation.
- Apply strict server-side input validation on the Email field (reject SQL metacharacters where they are not expected).
- Enforce least-privilege database accounts so that even a successful injection has minimal reach.
- Add logging/alerting for authentication attempts containing SQL metacharacters to detect exploitation attempts.

### References
- OWASP Top 10 – A03:2021 Injection
- CWE-89: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection')

### Disclaimer
For educational purposes only, performed on a local lab environment.
