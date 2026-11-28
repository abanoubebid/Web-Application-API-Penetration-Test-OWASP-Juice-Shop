\# HTTP-Header XSS – OWASP Juice Shop



\## 1. Challenge Overview



| Field | Details |

|---|---|

| Challenge Name | HTTP-Header XSS |

| Category | Cross-Site Scripting (XSS) |

| Difficulty | 4 Stars |

| Platform | OWASP Juice Shop |

| Status | Exploitation Demonstrated |



\### Description



This challenge demonstrates a persistent Cross-Site Scripting (XSS) vulnerability through an HTTP request header.



The objective is to inject a malicious HTML payload through an HTTP header, causing the application to store the payload and execute it when the affected information is displayed.



The challenge highlights the security risks of trusting HTTP header values without proper validation and output encoding.



\---



\## 2. Vulnerability Overview



\### What is HTTP-Header XSS?



HTTP-Header XSS occurs when an application processes untrusted data received through HTTP headers and later renders that data in a browser without proper sanitization or output encoding.



Since HTTP headers can contain attacker-controlled values, treating them as trusted input can introduce XSS vulnerabilities.



\### What is Stored XSS?



Stored XSS occurs when malicious input is saved by an application and executed later when another page displays the stored content.



Unlike Reflected XSS, the malicious payload does not need to be submitted again every time the affected page is opened.



\---



\## 3. Practical Exploitation



\### Step 1 – Identifying the Target Endpoint



Burp Suite was used to intercept and inspect HTTP requests.



The following endpoint was identified:



```http

GET /rest/saveLoginIp HTTP/1.1

Host: localhost:3000

```



This endpoint is responsible for saving the last login IP information.



\### Step 2 – Injecting the HTTP Header



The request was modified by adding a custom HTTP header:



```http

True-Client-IP: <iframe src="javascript:alert('xss')">

```



The modified request was sent using Burp Suite Repeater.



\### Step 3 – Confirming Payload Storage



The server returned:



```http

HTTP/1.1 200 OK

```



The response contained the injected value in the `lastLoginIp` field.



This confirmed that the application accepted and stored the supplied header value.



\### Step 4 – Triggering the Stored XSS



The Last Login IP page was opened:



```text

http://localhost:3000/#/privacy-security/last-login-ip

```



The application rendered the stored payload, resulting in JavaScript execution.



A browser alert displaying `xss` confirmed successful execution.



\---



\## 4. Proof of Exploitation



The following evidence documents the exploitation process:



1\. Last Login IP page.

2\. Modified HTTP request containing the injected header.

3\. Server response containing the stored payload.

4\. Browser alert confirming JavaScript execution.

5\. Score Board verification.



\### Screenshots



\*\*Last Login IP Page\*\*



!\[Last Login Page](Screenshots/01-last-login-page.png)



\*\*HTTP Header Injection\*\*



!\[HTTP Header Payload](Screenshots/02-http-header-payload.png)



\*\*Stored Payload in Server Response\*\*



!\[Stored Payload](Screenshots/03-stored-payload.png)



\*\*Successful XSS Execution\*\*



!\[XSS Execution](Screenshots/04-xss-execution.png)



\*\*Challenge Status\*\*



!\[Challenge Solved](Screenshots/05-challenge-solved.png)



\---



\## 5. Security Impact



HTTP-Header XSS can have serious security consequences depending on the application's functionality and the context in which the injected value is rendered.



Potential impacts include:



\- Unauthorized JavaScript execution.

\- Manipulation of application content.

\- Actions performed within an authenticated user's session.

\- Exposure of sensitive information accessible to client-side JavaScript.



\---



\## 6. Remediation



To prevent HTTP-Header XSS vulnerabilities:



1\. Treat all HTTP headers as untrusted input.

2\. Validate incoming header values using strict allowlists.

3\. Apply context-aware output encoding before rendering user-controlled data.

4\. Avoid inserting untrusted values directly into HTML.

5\. Use safe DOM APIs instead of unsafe HTML rendering methods.

6\. Implement a strict Content Security Policy as an additional security layer.

7\. Apply secure coding practices to all application input sources.



\---



\## 7. Key Takeaways



This challenge demonstrated how HTTP headers can become an attack vector when applications store and render untrusted values.



It highlighted the importance of validating and safely handling data from every input source, including HTTP request headers.



\*\*Challenge: HTTP-Header XSS – Exploitation Demonstrated.\*\*

