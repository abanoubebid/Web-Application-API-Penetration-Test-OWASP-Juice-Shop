## CSRF – Username Change via Cross-Site Request Forgery (CSRF)

Tested on a local, intentionally vulnerable training app (OWASP Juice Shop) at `http://localhost:3000`. Date: 2026-11-29 | Tools: Burp Suite Professional 2026.3.3 (Repeater, CSRF PoC generator), Firefox + PwnFox

### Summary
The endpoint `POST /profile` (and its `GET /profile?username={value}` equivalent) updates the logged-in user's username without verifying a CSRF token, a custom header, or the request's origin. Because the session is carried purely via a cookie (JWT in the `token` cookie), any cross-origin page that gets an authenticated victim to submit a form to this endpoint can change that victim's username on their behalf, just by auto-submitting a hidden form from an unrelated page.

| Field | Value |
|---|---|
| Vulnerability | Cross-Site Request Forgery (CSRF) |
| Category | OWASP Top 10 – A01:2021 Broken Access Control |
| Endpoint | `POST /profile` (also reproducible via `GET /profile?username={value}`) |
| Authentication | Required (any valid, logged-in user acting as the victim) |
| Impact | Integrity — unauthorized modification of a victim's profile data (username) without consent |
| Challenge solved | OWASP Juice Shop score board — "CSRF" challenge (Broken Access Control, 3★): *Change the name of a user by performing Cross-Site Request Forgery from another origin.* Solve status was not re-checked on the score board after the local PoC ran, so it is marked Not specified here. |

### Test Accounts
| Role | Email | User ID | ID | content |
|---|---|---|---|---|
| Attacker/Victim (self-test) | ddd@gmail.com | Not specified | Not specified | Account was used both to hold the authenticated session and as the target of the forged request, demonstrating the technique end-to-end |

### Steps to Reproduce
1. Log in to the Juice Shop as the victim account (`ddd@gmail.com`), then open the Profile page, where the current username is `rrrr`.

[Login page with victim credentials entered](images/01-login-as-authenticated-user.png) [Profile page showing current username "rrrr"](images/02-profile-page-current-username-rrrr.png)

2. With Burp Proxy intercepting, submit the "Set Username" form on the Profile page and capture the legitimate request.

[Intercepted `POST /profile` request with `username=rrrr` in the body](images/03-intercepted-legit-post-profile-request.png)

3. Send the captured request to Repeater to inspect it. The request carries the session purely through the `token` cookie (a JWT) and `Content-Type: application/x-www-form-urlencoded`; no CSRF token, nonce, or custom header is present anywhere in the request.

[Request opened in Repeater, headers and cookie shown](images/04-request-sent-to-repeater.png)

4. Change the request method to `GET` and move the `username` parameter into the query string, then send it. The server accepts it exactly the same way.

<GET /profile?username=rrrr HTTP/1.1>
Host: localhost:3000
Cookie: token=\<redacted JWT — see notes>

[Request after method swap to GET with `username` as a query parameter](images/05-method-changed-to-get-with-query-param.png)

Relevant part of the response:

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
```

[Server responds 200 OK to the GET-based request, confirming no CSRF token is validated](images/06-server-response-200-ok.png)

5. Use Burp's built-in "Generate CSRF PoC" engagement tool on this request to produce an auto-submitting HTML form targeting `http://localhost:3000/profile`.

[Burp's CSRF PoC generator window](images/07-burp-csrf-poc-generator.png) [Generated CSRF PoC HTML with hidden `username` field and auto-submit script](images/08-generated-csrf-poc-html.png)

6. Confirm this matches the intended OWASP Juice Shop challenge on the score board.

[Score board entry: "CSRF" challenge under Broken Access Control](images/09-scoreboard-csrf-challenge-entry.png)

7. Author a standalone local PoC page (served from the attacker's own origin, `file://`, outside `localhost:3000`) containing a hidden form that POSTs `username=csrf-lab-test` to `/profile`.

[Local `csrf-username.html` PoC file open in `nano`](images/10-manual-local-csrf-html-file-in-nano.png) [Terminal session: restarting the target container and editing the PoC file](images/11-terminal-commands-restart-and-edit.png)

8. Open the PoC file in the browser. A filename typo initially causes a "File not found" error; after correcting it, the page (titled "Juice Shop CSRF Lab") loads successfully with a "Run Local Test" button.

[Firefox "File not found" error caused by a filename typo](images/12-file-not-found-filename-typo.png) [Local CSRF PoC page loaded correctly from the `file://` origin](images/13-local-csrf-page-loaded-in-browser.png)

9. Click "Run Local Test." The page auto-submits the hidden form cross-origin to the still-authenticated Juice Shop session.

### Result
The browser navigates to `http://localhost:3000/profile` and the Username field now shows `csrf-lab-test` instead of the original `rrrr` — confirming the victim's profile was modified by a page hosted on a completely different origin, with no interaction with Juice Shop itself beyond having an active session.

[Profile page after the forged request: username changed to "csrf-lab-test"](images/14-username-changed-to-csrf-lab-test.png)

### Root Cause
The `/profile` username-update functionality is a state-changing action that relies solely on the session cookie for authentication and performs no additional verification of the request's legitimacy — no CSRF (anti-forgery) token is issued or checked, no custom header requirement is enforced (which would block simple HTML-form-based CSRF), and the endpoint even accepts the state change via a simple `GET` request, which is not even restricted to being "state-changing-safe" per HTTP semantics.

### Impact
Any attacker who can get an authenticated Juice Shop user to visit an attacker-controlled page (e.g., via a phishing link, malicious ad, or compromised site) can silently rename that victim's account without their knowledge or consent. While username changes alone are low-severity, the same unprotected pattern — if present on other state-changing endpoints (e.g., email change, password change, deluxe-membership purchase) — could be leveraged for more serious account-takeover or financial-impact scenarios.

### Remediation
- Implement and validate a per-session (or per-request) CSRF token on all state-changing endpoints, including `/profile`.
- Reject state-changing requests that arrive via `GET`; restrict `/profile` updates to `POST`/`PUT` only.
- Set the session cookie's `SameSite` attribute to `Lax` or `Strict` so it is not sent on cross-site form submissions.
- Verify the `Origin`/`Referer` header on state-changing requests server-side as a defense-in-depth measure.

### References
- OWASP Top 10 – A01:2021 Broken Access Control
- OWASP API Security Top 10 – API5:2023 Broken Function Level Authorization (related access-control weakness class)

### Disclaimer
For educational purposes only, performed on a local lab environment.
