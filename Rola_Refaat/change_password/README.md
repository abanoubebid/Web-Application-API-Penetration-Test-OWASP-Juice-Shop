# OWASP Juice Shop – Change Bender's Password Without Current Password (Broken Authentication)

> Tested on a local, intentionally vulnerable training app (OWASP Juice Shop) at `http://127.0.0.1:3000`.  
> Date: 2026-11-28 | Tools: Burp Suite Repeater, Firefox

## Summary

The `/rest/user/change-password` endpoint accepts a password-change request without a successfully supplied existing password. A request using an incorrect `current` password was tested, followed by a request with the `current` parameter removed. The modified request included the new password in both `new` and `repeat`, and the server returned `HTTP 200 OK`.

The issue was confirmed by the Juice Shop challenge notification for **Change Bender's Password**. The screenshots also show that the normal UI rejected an incorrect current password while the modified request sent through Burp was accepted. This indicates that the server-side password-change flow does not properly enforce current-password verification.

| Field | Value |
|---|---|
| Vulnerability | Improper Password Change / Broken Authentication |
| Category | OWASP Top 10 – A07:2021 Identification and Authentication Failures |
| Endpoint | `GET /rest/user/change-password` |
| Authentication | Required – authenticated user session |
| Impact | High – unauthorized password change and potential account takeover |
| Challenge solved | **Change Bender's Password** (change Bender's password without SQL Injection or Forgot Password) |

## Test Accounts

| Role | Email | User ID | Resource ID | Resource content |
|---|---|---|---|---|
| Victim | Bender | Not captured in screenshots | Not captured | Password-change endpoint/account |
| Tester | Authenticated lab session | Not captured in screenshots | Not captured | Password-change endpoint/account |

Only information visible in the supplied screenshots is recorded; no user ID or email is inferred.

## Steps to Reproduce

### 1. Confirm the normal password-change behavior

Open the Change Password page while authenticated. The page contains fields for the current password, new password, and repeat new password.

![Figure 1 – Change Password page with Burp capturing the request](images/01-change-password-page.png)

### 2. Test an incorrect current password

Prepare a request using an incorrect current-password value while setting the new password and confirmation to the same value. The captured request shows the incorrect current-password test.

![Figure 2 – Burp Repeater request using an incorrect current password](images/02-incorrect-current-password.png)

This establishes the baseline test for current-password validation.

### 3. Remove the current-password parameter

Remove the `current` parameter while keeping the authenticated session and the new-password values.

![Figure 3 – Modified request with the current-password parameter removed](images/03-removed-current-parameter.png)

### 4. Send the modified request and inspect the response

Send the modified request from Burp Repeater. The response shown is `HTTP/1.1 200 OK`. The accepted request does not include a `current` password parameter.

![Figure 4 – Server response showing HTTP 200 OK](images/04-http-200-response.png)

Relevant request (sensitive values redacted):

```http
GET /rest/user/change-password?new=[REDACTED]&repeat=[REDACTED] HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer [REDACTED]
```

Relevant response:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json; charset=utf-8
Content-Length: 343
```

The screenshot shows the HTTP 200 response and authenticated request context. The exact response body is not reproduced because it is not fully legible/captured in the provided evidence.

### 5. Confirm the challenge result

The Juice Shop interface displays a success notification confirming that the **Change Bender's Password** challenge was solved.

![Figure 5 – Juice Shop confirms the challenge was solved](images/05-challenge-solved.png)

## Result

The test demonstrated that the password-change endpoint accepted a request without a valid current password. The challenge confirmation proves that the password change was successfully completed in the local lab.

## Root Cause

The server-side password-change operation does not enforce successful verification of the existing password before applying the new password. The endpoint accepts the password-change values through a GET request, and the request can omit the current-password parameter.

## Impact

An authenticated attacker who can reach the affected endpoint may be able to change a password without knowing the existing password, depending on the account context and authorization controls. This could lock out the legitimate user and potentially lead to account takeover.

## Remediation

- Require successful verification of the user's current password before changing it.
- Use POST for password-changing operations instead of GET.
- Require a valid anti-CSRF mechanism for state-changing requests when browser credentials are used.
- Return an explicit authorization or validation error when the current password is missing or incorrect.
- Invalidate existing sessions or require re-authentication after a sensitive password change, according to the application's security requirements.

## References

- OWASP Top 10 – A07:2021 Identification and Authentication Failures
- OWASP API Security Top 10 – API2:2023 Broken Authentication
- OWASP Juice Shop – local intentionally vulnerable training application

## Disclaimer

For educational purposes only, performed on a local lab environment.
