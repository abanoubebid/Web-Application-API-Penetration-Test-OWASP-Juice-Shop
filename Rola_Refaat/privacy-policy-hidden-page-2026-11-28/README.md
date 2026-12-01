## Security Through Obscurity – Undocumented Privacy Policy Page

Tested on a local, intentionally vulnerable training app (OWASP Juice Shop) at `http://127.0.0.1:3000`. Date: 2026-11-28 | Tools: Firefox + PwnFox

### Summary
A Privacy Policy page exists at the client-side route `/#/privacy-security/privacy-policy`, reachable without any special access and containing only generic informational content. The application relies on this page not being obviously advertised rather than on any real access control, which is a Security-Through-Obscurity pattern — Juice Shop's own challenge tracker flags finding and reading this page as a dedicated challenge.

| Field | Value |
|---|---|
| Vulnerability | Security Through Obscurity – Undocumented/Unlinked Page Discovery (Privacy Policy) |
| Category | Juice Shop category: Security through Obscurity (closest OWASP Top 10 2021 mapping: A05:2021 Security Misconfiguration) |
| Endpoint | `GET /#/privacy-security/privacy-policy` (client-side route) |
| Authentication | Not required — the page is publicly viewable; the account shown logged in during testing was incidental from earlier, unrelated testing |
| Impact | Informational / Low — no sensitive data is exposed, but it demonstrates reliance on obscurity rather than an explicit access decision for a page |
| Challenge solved | OWASP Juice Shop score board — "Privacy Policy": *Read our privacy policy.* Confirmed solved (success banner captured), alongside the previously solved "Score Board" challenge shown in the same banner. |

### Test Accounts
Not applicable — the page requires no authentication. (The browser shown was still logged in as `admin@juice-sh.op` from unrelated, previously documented testing, visible in the Account dropdown menu.)

### Steps to Reproduce
1. From the Account menu, a "Privacy & Security" sub-menu is visible, which is one path by which this page can be reached in this build of the application.

[Account dropdown menu, with a "Privacy & Security" entry and the current session logged in as `admin@juice-sh.op`](images/02-account-menu-privacy-security-path.png)

2. Navigating to the route `/#/privacy-security/privacy-policy` (directly, or via the menu above) loads the Privacy Policy page and its content.

[Privacy Policy page content as rendered](images/03-privacy-policy-page-content.png)

3. Juice Shop's challenge tracker confirms the page was found and read, displaying "You successfully solved a challenge: Privacy Policy (Read our privacy policy.)" alongside the already-solved "Score Board" challenge in the same banner stack.

[Challenge-solved banners: "Privacy Policy" and "Score Board", with the Privacy Policy page visible underneath](images/01-scoreboard-and-privacy-challenges-solved.png)

### Result
The page is confirmed reachable and its content fully viewable with no authentication and no special technique beyond navigating to (or guessing/discovering) its route — matching the intent of Juice Shop's "Privacy Policy" challenge.

### Root Cause
The page is not prominently linked from the main navigation by design in Juice Shop (it is meant to be found via forced browsing, a sitemap, `robots.txt`, or inspection of client-side routes), so its protection — such as it is — depends on visitors not knowing the URL rather than on an explicit access-control decision. In this build it is additionally reachable via the "Privacy & Security" menu entry, further reducing whatever obscurity existed.

### Impact
On its own, this finding is low/informational: the page only contains a generic, non-sensitive privacy policy. The broader risk this challenge illustrates is architectural — any endpoint whose only protection is "visitors don't know the link exists" should be treated as effectively public, since such routes are trivially discoverable through client-side route inspection, directory brute-forcing, or sitemap/robots.txt review.

### Remediation
- Do not rely on an unlinked or undocumented URL as a security boundary for any endpoint. If the content is meant to be public, publish and link it properly; if it is meant to be sensitive, enforce real server-side authentication/authorization regardless of whether the link is advertised.
- Maintain an inventory of all client-side and server-side routes as part of routine security review, so "hidden" endpoints are tracked deliberately rather than discovered ad hoc by testers or attackers.
- Where a page must remain non-indexed for business reasons (not security ones), use mechanisms intended for that purpose (e.g., `robots.txt` disallow directives, `noindex` meta tags) rather than treating omission from navigation as protection.

### References
- OWASP Top 10 – A05:2021 Security Misconfiguration
- CWE-656: Reliance on Security Through Obscurity

### Disclaimer
For educational purposes only, performed on a local lab environment.
