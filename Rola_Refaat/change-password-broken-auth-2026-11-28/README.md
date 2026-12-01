## Broken Authentication – Password Change Without Valid Current Password Verification

Tested on a local, intentionally vulnerable training app (OWASP Juice Shop) at `http://127.0.0.1:3000`. Date: 2026-11-28 | Tools: Burp Suite Community Edition v2025.10.6 (Repeater), Firefox

### Summary
The endpoint `GET /rest/user/change-password` lets an authenticated session change that account's password while effectively skipping proper verification of the `current` (current password) parameter: the request succeeds with `200 OK` both when an arbitrary/incorrect value is supplied for `current` and when the `current` parameter is omitted from the request entirely. As a result, anyone holding a valid bearer token for an account — however that token was obtained — can permanently change the account's password without ever supplying the real current password, which Juice Shop's own "Change Bender's Password" challenge confirms as an unintended bypass (solved without SQL Injection or the Forgot-Password flow).

| Field | Value |
|---|---|
| Vulnerability | Broken Authentication – current-password check bypass on password change |
| Category | OWASP Top 10 – A07:2021 Identification and Authentication Failures |
| Endpoint | `GET /rest/user/change-password?new={value}&repeat={value}` (with `current` omitted or incorrect) |
| Authentication | Required — a valid bearer token for the target account (here, Bender's) must already be held |
| Impact | Integrity / Availability — full account takeover via forced password change, locking out the legitimate owner |
| Challenge solved | OWASP Juice Shop score board — "Change Bender's Password": *Change Bender's password into `slurmCl4ssic` without using SQL Injection or Forgot Password.* Confirmed solved (success banner captured). |

### Test Accounts
| Role | Email | User ID | ID | content |
|---|---|---|---|---|
| Attacker | Not specified | Not specified | Not specified | Held a valid bearer token for Bender's account at the time of testing (obtained via the separate "Login Bender" challenge, not detailed in these screenshots) |
| Victim | Bender (display name only) | Not specified | Not specified | Target account whose password was changed to `slurmCl4ssic` |

### Steps to Reproduce
1. While exploring the application, the "Score Board" challenge is located and solved, giving visibility into the full challenge list (including the password-related challenges used below).

[Score Board discovered; Privacy Policy page shown as part of general recon](images/01-scoreboard-recon.png)

2. The attacker's browser session is authenticated as Bender (the "Login Bender" challenge was already solved in a prior step, via a separate flaw not covered by this report), giving the attacker a valid bearer token for Bender's account.

[Browser session authenticated as Bender — "Login Bender" success banner visible](images/02-logged-in-as-bender.png)

3. The legitimate "Change Password" form is opened and a request is captured/built in Burp Repeater. Critically, the request sent is a `GET` request that includes only `new` and `repeat` — the `current` (current password) parameter is absent altogether:

<GET /rest/user/change-password?new=slurmCl4ssic%20&repeat=slurmCl4ssic%20 HTTP/1.1>
Host: 127.0.0.1:3000
Authorization: Bearer \<redacted JWT — see notes>

[Request in Repeater: no `current` parameter present, only `new` and `repeat`](images/03-get-change-password-no-current-param.png)

4. Sending this request returns a success response, confirming the password is changed without the server ever checking a current-password value.

Relevant part of the response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "user": { ... }
}
```

[200 OK response to the request that omitted `current`](images/04-response-200-ok-first-attempt.png)

5. To rule out a lucky/coincidental match, the test is repeated with an arbitrary, clearly wrong `current` value (`current=12345`) alongside a new password.

<GET /rest/user/change-password?current=12345&new=slurmCl4ssic&repeat=slurmCl4ssic HTTP/1.1>

[Request including a deliberately incorrect `current=12345` value](images/05-get-change-password-wrong-current-param.png)

6. The `current` parameter is then stripped from the request entirely a second time (directly edited in Repeater) to confirm the behavior is reproducible.

[Repeater request edited to remove the `current` parameter again](images/06-request-edited-current-param-removed.png)

7. The request again returns `200 OK`, confirming the password change succeeds every time regardless of whether `current` is wrong or missing.

[200 OK response confirming the bypass is consistent](images/07-response-200-ok-bypass-confirmed.png)

### Result
Juice Shop's own challenge tracker confirms the exploit: the application displays "You successfully solved a challenge: Change Bender's Password (Change Bender's password into `slurmCl4ssic` without using SQL Injection or Forgot Password.)" immediately after the crafted requests above were sent — even though the browser's own form, tested in parallel, still showed "Current password is not correct." This confirms the bypass works at the API level via a crafted request, independent of the UI's own (client-side-only) validation.

[Challenge-solved banner: "Change Bender's Password"](images/08-challenge-solved-change-benders-password.png)

### Root Cause
The `/rest/user/change-password` endpoint does not reliably enforce server-side verification that the supplied `current` parameter matches the authenticated account's actual current password hash before applying the new password. When `current` is omitted or incorrect, the server still processes the `new`/`repeat` values and commits the password change, relying only on the presence of a valid bearer token rather than re-verifying a secret the user is expected to already know.

### Impact
Any party that obtains a valid session/bearer token for an account — through session hijacking, XSS, a leaked token, or (as demonstrated here) a separate authentication flaw — can irreversibly lock the legitimate account owner out by setting a new password, without ever needing to know the original password or go through the Forgot-Password recovery flow. This escalates what might otherwise be a contained session-level compromise into permanent account takeover.

### Remediation
- Enforce server-side validation that `current` is present and matches the account's stored password hash before accepting a `new` password on every request path (API and UI alike).
- Reject the request outright (e.g., `400`/`401`) when `current` is missing, rather than silently proceeding.
- Move this operation to a `POST`/`PUT` request with parameters in the body, not in the URL query string, to avoid passwords/tokens being logged in server/proxy access logs or browser history.
- Re-authenticate the user (e.g., require a fresh login or step-up MFA) before allowing a password change, independent of the long-lived bearer token.

### References
- OWASP Top 10 – A07:2021 Identification and Authentication Failures
- OWASP API Security Top 10 – API2:2023 Broken Authentication

### Disclaimer
For educational purposes only, performed on a local lab environment.
