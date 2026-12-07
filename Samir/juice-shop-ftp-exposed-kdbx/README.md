# OWASP Juice Shop – Exposed KeePass Credential Database on /ftp (Sensitive Data Exposure)

> Tested on a local, intentionally vulnerable training app (OWASP Juice Shop) at `http://localhost:3000`.
> Date: 2026-12-02 | Tools: Firefox + PwnFox

## Summary

The endpoint `GET /ftp/{filename}` serves files from the exposed `/ftp/` directory without any access control. A sensitive credential store file, `incident-support.kdbx` (a KeePass password database), was downloaded directly by navigating to its URL, just by typing the file name in the address bar.

| Field | Value |
|---|---|
| Vulnerability | Sensitive Data Exposure – Exposed Credential Store File (CWE-200, CWE-538) |
| Category | OWASP Top 10 – A05:2021 Security Misconfiguration |
| Endpoint | `GET /ftp/incident-support.kdbx` |
| Authentication | Not specified (no login step shown in the captured screenshots) |
| Impact | Confidentiality: exposure of a password database that may protect incident-response credentials |
| Challenge solved | Not specified (no confirmation/success banner is visible in the screenshots) |

## Test Accounts

| Role | Email | User ID | Resource ID | Resource content |
|---|---|---|---|---|
| Attacker | Not specified | Not specified | `incident-support.kdbx` | KeePass password database (encrypted, content not readable without its master password) |
| Victim | N/A | N/A | N/A | N/A |

## Steps to Reproduce

### 1. Request the file directly

The URL `http://localhost:3000/ftp/incident-support.kdbx` was entered directly in the browser address bar.

![Navigating to incident-support.kdbx](images/01-ftp-kdbx-url-request.png)

### 2. Browser prompts to save the file

The server responds by serving the file, and the browser opens a save dialog for `incident-support.kdbx` (Format: kdbx File), confirming the file was returned successfully with no access check.

![Save dialog for incident-support.kdbx](images/02-ftp-kdbx-save-dialog.png)

### 3. Result

The file is downloaded to disk as a `.kdbx` file (shown by its file-type icon), proving that an internal credential store is reachable and exportable by anyone who can guess or discover its name on `/ftp/`.

![Downloaded incident-support.kdbx](images/03-ftp-kdbx-downloaded-file.png)

## Root Cause

The `/ftp/` folder is served as a public static directory without authentication or authorization checks on individual files. Sensitive operational files — in this case a KeePass database that likely stores credentials for incident-response tooling — are stored inside this web-reachable folder.

## Impact

Anyone who can reach the application can download the `incident-support.kdbx` database. While its contents are encrypted and require the correct master password to open, possession of the file itself enables offline attacks against that password (e.g. brute-force or dictionary attacks) with no rate limiting or detection from the server. If the master password is weak or reused, this could lead to full compromise of whatever incident-support credentials the database protects.

## Remediation

- Disable directory listing and remove unauthenticated access to individual files under `/ftp/`.
- Never store credential stores, password databases, or secrets inside a web-served directory.
- Require authentication and authorization before serving any file from this path.
- Rotate any credentials that may have been protected by this database, and enforce a strong, unique master password going forward.

## References

- OWASP Top 10 – A05:2021 Security Misconfiguration
- OWASP API Security Top 10 – API8:2023 Security Misconfiguration
- OWASP Juice Shop – https://owasp-juice.shop

## Disclaimer

For educational purposes only, performed on a local lab environment.
