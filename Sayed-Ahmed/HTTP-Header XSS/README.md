# HTTP-Header XSS – OWASP Juice Shop

## 1. Challenge Overview

| Field | Details |
|---|---|
| Challenge Name | HTTP-Header XSS |
| Category | Cross-Site Scripting (XSS) |
| Difficulty | 4 Stars |
| Platform | OWASP Juice Shop |
| Status | Exploitation Demonstrated |

### Description

This challenge demonstrates a persistent Cross-Site Scripting (XSS) vulnerability through an HTTP request header.

The objective is to inject a malicious HTML payload through an HTTP header, causing the application to store the payload and execute it when the affected information is displayed.

---

## 2. Vulnerability Overview

### What is HTTP-Header XSS?

HTTP-Header XSS occurs when an application processes untrusted data received through HTTP headers and later renders that data in a browser without proper sanitization or output encoding.

### What is Stored XSS?

Stored XSS occurs when malicious input is saved by an application and executed later when another page displays the stored content.

---

## 3. Practical Exploitation

### Step 1 – Accessing the Last Login IP Page

Navigate to the Last Login IP page in OWASP Juice Shop.

```text
http://localhost:3000/#/privacy-security/last-login-ip
```

This page displays the user's last login IP information.

**Screenshot:**

![Last Login IP Page](Screenshots/01-last-login-page.png)

### Step 2 – Identifying the Target Endpoint

Burp Suite was used to intercept and inspect HTTP requests.

The following endpoint was identified:

```http
GET /rest/saveLoginIp HTTP/1.1
Host: localhost:3000
```

### Step 3 – Injecting the HTTP Header

The request was modified by adding a custom HTTP header:

```http
True-Client-IP: <iframe src="javascript:alert('xss')">
```

The modified request was sent using Burp Suite Repeater.

**Screenshot:**

![HTTP Header Injection](Screenshots/02-http-header-payload.png)

### Step 4 – Confirming Payload Storage

The server returned:

```http
HTTP/1.1 200 OK
```

The response contained the injected value in the `lastLoginIp` field, confirming that the server accepted and stored the supplied header value.

**Screenshot:**

![Stored Payload](Screenshots/03-stored-payload.png)

### Step 5 – Triggering the Stored XSS

After opening the Last Login IP page, the application rendered the stored payload.

The browser successfully executed JavaScript and displayed an alert containing:

```javascript
alert('xss')
```

**Screenshot:**

![XSS Execution](Screenshots/04-xss-execution.png)

---

## 4. Proof of Exploitation

The exploitation demonstrated that an attacker-controlled HTTP header could result in stored JavaScript execution when the application rendered the affected value.

**Score Board Evidence:**

![Challenge Status](Screenshots/05-challenge-status.png)

---

## 5. Security Impact

Potential impacts include:

- Unauthorized JavaScript execution.
- Manipulation of application content.
- Actions performed within an authenticated user's session.
- Exposure of sensitive information accessible to client-side JavaScript.

---

## 6. Remediation

1. Treat all HTTP headers as untrusted input.
2. Validate incoming header values using strict allowlists.
3. Apply context-aware output encoding.
4. Avoid inserting untrusted values directly into HTML.
5. Use safe DOM APIs instead of unsafe HTML rendering methods.
6. Implement a strict Content Security Policy.
7. Apply secure coding practices to all application input sources.

---

## 7. Key Takeaways

This challenge demonstrated how HTTP headers can become an attack vector when applications store and render untrusted values.

It highlighted the importance of validating and safely handling data from every input source, including HTTP request headers.

**Exploitation Demonstrated – HTTP-Header XSS.**
