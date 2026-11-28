\# Server-side XSS Protection – OWASP Juice Shop



\## 1. Challenge Overview



| Field | Details |

|---|---|

| Challenge Name | Server-side XSS Protection |

| Category | Cross-Site Scripting (XSS) |

| Difficulty | 4 Stars |

| Platform | OWASP Juice Shop |

| Status | Solved |



\### Description



This challenge focuses on bypassing server-side security mechanisms to perform a persistent Cross-Site Scripting (XSS) attack.



The objective is to inject an HTML payload through the Customer Feedback form and bypass the server-side HTML sanitization mechanism.



The challenge demonstrates how weaknesses in server-side input sanitization can allow malicious HTML content to be stored and executed.



\---



\## 2. Vulnerability Overview



\### What is Server-side XSS Protection?



Server-side XSS protection refers to security mechanisms that validate and sanitize user input before storing or processing it on the server.



These mechanisms aim to prevent malicious HTML and JavaScript from being stored and later executed in users' browsers.



\### What is a Sanitization Bypass?



A sanitization bypass occurs when specially crafted input passes through an HTML sanitization mechanism without being properly neutralized.



If the resulting content is stored and rendered unsafely, it can lead to persistent XSS.



\### What is Persistent XSS?



Persistent (Stored) XSS occurs when malicious input is stored by an application and executed later when the affected content is displayed.



\---



\## 3. Practical Exploitation



\### Step 1 – Accessing the Customer Feedback Page



Navigate to the Contact Us page in OWASP Juice Shop.



The page contains a Customer Feedback form with the following fields:



\- Author

\- Comment

\- Rating

\- CAPTCHA



This form was used as the injection point.



\*\*Screenshot:\*\*



!\[Customer Feedback Page](Screenshots/01-customer-feedback.png)



\### Step 2 – Bypassing Server-side Sanitization



The Comment field was used to test the server-side HTML sanitization mechanism.



The following specially crafted payload was submitted:



```html

<<script>Foo</script>iframe src="javascript:alert(`xss`)">

```



The payload was designed to bypass the server-side sanitization mechanism.



\*\*Screenshot:\*\*



!\[XSS Payload](Screenshots/02-xss-payload.png)



\### Step 3 – Triggering the XSS



After submitting the feedback, the malicious content was processed by the application.



The payload successfully bypassed the server-side security mechanism and triggered JavaScript execution.



The browser displayed an alert containing:



```javascript

alert('xss')

```



\*\*Screenshot:\*\*



!\[XSS Execution](Screenshots/03-xss-execution.png)



\### Step 4 – Challenge Completion



After successful exploitation, OWASP Juice Shop displayed a green success notification:



\*\*You successfully solved a challenge: Server-side XSS Protection.\*\*



This confirmed that the challenge requirements had been met.



\*\*Screenshot:\*\*



!\[Challenge Solved](Screenshots/04-challenge-solved.png)



\---



\## 4. Security Impact



A successful server-side XSS sanitization bypass may allow an attacker to:



\- Execute unauthorized JavaScript in the application's origin.

\- Manipulate application content.

\- Perform actions within an authenticated user's session.

\- Access sensitive information exposed to client-side JavaScript.

\- Affect other users who view the stored malicious content.



\---



\## 5. Remediation



To prevent server-side XSS vulnerabilities:



1\. Use a maintained and properly configured HTML sanitization library.

2\. Avoid relying on regular expressions as the primary HTML sanitization mechanism.

3\. Apply context-aware output encoding.

4\. Validate and sanitize all untrusted user input.

5\. Avoid unsafe HTML rendering methods.

6\. Implement a strict Content Security Policy as an additional security layer.

7\. Keep security libraries and dependencies updated.



\---



\## 6. Key Takeaways



This challenge demonstrated how weaknesses in server-side HTML sanitization can lead to persistent Cross-Site Scripting vulnerabilities.



It highlighted the importance of using secure sanitization libraries, applying proper output encoding, and treating all user-controlled input as untrusted.



\*\*Challenge Status: Successfully Solved.\*\*

