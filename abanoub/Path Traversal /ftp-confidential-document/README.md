# OWASP Juice Shop – Exposed /ftp Directory Leaks Confidential Document (Security Misconfiguration)

> Tested on a local, intentionally vulnerable training app (OWASP Juice Shop) at `http://localhost:3000`.
> Date: 2026-12-02 | Tools: Burp Suite (Repeater)

## Summary

The endpoint `GET /ftp/` has directory listing enabled and the files under `/ftp/{filename}` are served without any access control. Anyone who can reach the server can browse the folder, see internal files, and download a document marked as confidential, just by requesting its file name directly.

| Field | Value |
|---|---|
| Vulnerability | Sensitive Data Exposure via Directory Listing / Missing Access Control (CWE-548, CWE-200) |
| Category | OWASP Top 10 – A05:2021 Security Misconfiguration |
| Endpoint | `GET /ftp/{filename}` |
| Authentication | Not specified (the captured requests carry a session cookie; unauthenticated access was not tested) |
| Impact | Confidentiality: disclosure of internal/confidential documents |
| Challenge solved | **Confidential Document** (Access a confidential document) |

## Test Accounts

| Role | Email | User ID | Resource ID | Resource content |
|---|---|---|---|---|
| Attacker | Not specified | Not specified | `acquisitions.md` | "Planned Acquisitions" – marked confidential |
| Victim | N/A | N/A | N/A | N/A |

## Steps to Reproduce

### 1. Baseline: request a public file

A normal request to a known file, `GET /ftp/legal.md`, returns the "Legal Information" document with `200 OK`. This confirms that files under `/ftp/` are served directly by the application.

![Request for legal.md](images/01-legal-md-baseline.png)

### 2. Browse the directory

Removing the file name and requesting `GET /ftp/` returns a directory listing of the folder, including `acquisitions.md`, `legal.md`, `quarantine/`, backup files (`coupons_2013.md.bak`, `package.json.bak`, `package-lock.json.bak`), `incident-support.kdbx`, `encrypt.pyc`, `eastere.gg`, `suspicious_errors.yml` and `announcement_encryp...`.

![Directory listing of /ftp/](images/02-ftp-directory-listing.png)

### 3. Request the confidential file

A file that looks sensitive, `acquisitions.md`, was requested directly by name:

```http
GET /ftp/acquisitions.md HTTP/1.1
Host: localhost:3000
Cookie: language=en; welcomebanner_status=dismiss; cookieconsent_status=dismiss; continueCode=<redacted>; token=<redacted>
```

The server returns the file content with no authorization check, even though the document is labelled confidential:

![Request and response for acquisitions.md](images/03-acquisitions-md-confidential.png)

Relevant part of the response:

```markdown
# Planned Acquisitions

> This document is confidential! Do not distribute!

Our company plans to acquire several competitors within the next year.
This will have a significant stock market impact as we will elaborate in
detail in the following paragraph:
```

### 4. Result

The confidential document `acquisitions.md` was retrieved by browsing the exposed `/ftp/` folder, which solves the **Confidential Document** challenge.

## Root Cause

The `/ftp/` folder is exposed as a public static directory with directory listing turned on. There is no authentication or authorization check on the files in it, and internal or sensitive files (confidential documents, backups, a KeePass database, compiled scripts) are stored inside the web-served folder.

## Impact

Anyone able to reach the application can list the folder and download every file in it. This exposes confidential business information (such as planned acquisitions), backup files that may contain source or configuration details, and other internal data, which can be used for further attacks or cause business and financial harm.

## Remediation

- Disable directory listing on the web server / static file middleware.
- Do not store confidential or internal files inside a web-served directory.
- Require authentication and authorization before serving any document, and restrict access by role.
- Remove backup and temporary files (`.bak`, `.kdbx`, `.pyc`, `.yml`) from production deployments.

## References

- OWASP Top 10 – A05:2021 Security Misconfiguration
- OWASP API Security Top 10 – API8:2023 Security Misconfiguration
- OWASP Juice Shop – https://owasp-juice.shop

## Disclaimer

For educational purposes only, performed on a local lab environment.
