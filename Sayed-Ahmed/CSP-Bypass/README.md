\# CSP Bypass – OWASP Juice Shop



\## 1. Challenge Overview



\*\*Challenge Name:\*\* CSP Bypass  

\*\*Category:\*\* Cross-Site Scripting (XSS)  

\*\*Difficulty:\*\* 4 Stars  

\*\*Platform:\*\* OWASP Juice Shop  

\*\*Status:\*\* Solved



\### Description



This challenge focuses on bypassing Content Security Policy (CSP) and performing Cross-Site Scripting (XSS) on a legacy page within OWASP Juice Shop.



The objective is to execute JavaScript using the following payload:



```html

<script>alert('xss')</script>

```



The challenge involves understanding how client-side input sanitization and CSP restrictions can be bypassed.



\---



\## 2. Vulnerability Overview



\### What is Content Security Policy (CSP)?



Content Security Policy (CSP) is a browser security mechanism that helps prevent attacks such as Cross-Site Scripting (XSS).



It controls which resources the browser is allowed to load and execute, including JavaScript, stylesheets, and external resources.



\### What is CSP Bypass?



A CSP Bypass occurs when an attacker finds a way to execute unauthorized JavaScript despite the application's Content Security Policy restrictions.



In this challenge, the legacy profile page contains client-side behavior that can be abused to achieve JavaScript execution.



\---



\## 3. Practical Exploitation



\### Step 1 – Accessing the Legacy Profile Page



Navigate to the User Profile page in OWASP Juice Shop.



The page contains several input fields, including:

\- Username

\- Image URL

\- Profile Picture Upload



The legacy page is the target for this challenge.



\*\*Screenshot:\*\*



!\[Legacy Profile](screenshots/01-legacy-profile.png)



\### Step 2 – Bypassing Regex-Based Sanitization



The Username field is used to test the application's client-side input sanitization.



A specially crafted input was used to bypass the regular-expression-based filtering mechanism.



\*\*Screenshot:\*\*



!\[Regex Bypass](screenshots/02-regex-bypass.png)



\### Step 3 – Bypassing Content Security Policy



The Image URL functionality was used to manipulate the page's CSP behavior.



The following value was used during the test:



```text

https://a.png; script-src 'unsafe-inline' 'self' 'unsafe-eval'

```



This step allowed the JavaScript payload to execute on the legacy profile page.



\### Step 4 – Successful XSS Execution



After applying the bypass, the browser successfully executed JavaScript and displayed an alert containing:



```javascript

alert('xss')

```



The appearance of the alert confirmed successful JavaScript execution.



\*\*Screenshot:\*\*



!\[XSS Execution](screenshots/03-xss-execution.png)



\---



\## 4. Proof of Exploitation



The challenge was successfully completed.



The Score Board displayed the challenge as solved, confirming that the required conditions were met.



\*\*Screenshot:\*\*



!\[Challenge Solved](screenshots/04-challenge-solved.png)



\---



\## 5. Security Impact



A successful CSP bypass can weaken the protection provided by the browser's Content Security Policy.



Depending on the application's functionality and the user's privileges, successful XSS exploitation may allow an attacker to:



\- Execute unauthorized JavaScript in the application's origin.

\- Manipulate page content.

\- Perform actions within the victim's authenticated session.

\- Access sensitive information exposed to client-side JavaScript.



\---



\## 6. Remediation



To reduce the risk of XSS and CSP bypass vulnerabilities:



1\. Avoid relying on regular expressions as the primary HTML sanitization mechanism.

2\. Use context-aware output encoding.

3\. Sanitize untrusted HTML using a maintained HTML sanitization library.

4\. Implement a strict Content Security Policy.

5\. Avoid unsafe CSP directives such as `unsafe-inline` and `unsafe-eval` whenever possible.

6\. Use CSP nonces or hashes for authorized scripts.

7\. Avoid unsafe DOM manipulation methods such as `innerHTML` when handling untrusted input.



\---



\## 7. Key Takeaways



This challenge demonstrated the importance of understanding the relationship between client-side input sanitization and Content Security Policy.



It also highlighted that CSP should be implemented as an additional security layer rather than the only defense against XSS.



\*\*Challenge Status: Successfully Solved.\*\*

