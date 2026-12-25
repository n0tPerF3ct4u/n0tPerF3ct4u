Mission 001: Reflected Cross-Site Scripting (XSS)

Author: n0tPerF3ct4u
Category: Web Application Security
Difficulty: Beginner
Status: Learning Lab
Environment: PortSwigger Web Security Academy

---

1. Objective

Understand how Reflected Cross-Site Scripting (XSS) occurs when an application includes untrusted user input in an HTTP response without proper output encoding.

2. Vulnerability Overview

Reflected XSS is a client-side vulnerability where malicious input is immediately returned by a web application and interpreted by the victim's browser as executable JavaScript.

Potential Impact

- JavaScript execution in the victim's browser.
- Unauthorized actions within the context of the vulnerable application.
- Exposure of sensitive page data accessible to that browser.

Actual impact depends on application context and security controls.

3. Lab Environment

Platform: PortSwigger Web Security Academy

Lab: Reflected XSS

Only test against the authorized training environment.

4. Testing Methodology

1. Identify input parameters.
2. Submit harmless test input.
3. Observe how the application reflects the input.
4. Inspect the HTML response.
5. Determine the output context.
6. Verify whether appropriate output encoding is applied.
7. Document the result.

5. Proof of Concept

For an authorized XSS training lab, a harmless JavaScript execution test is:

<script>alert(1)</script>

This is a demonstration payload, not a universal solution. Its behavior depends on the HTML context and browser security controls.

6. Expected Result

If the lab is vulnerable and the input reaches an executable HTML context without proper protection, the browser may execute the JavaScript.

If the input is safely encoded, it should be displayed as text rather than executed.

7. Root Cause

The application fails to safely handle untrusted input before inserting it into an HTML response.

8. Recommended Remediation

- Apply context-aware output encoding.
- Use safe templating practices.
- Sanitize HTML when HTML input is genuinely required.
- Implement Content Security Policy as an additional defense.
- Avoid unsafe DOM manipulation.

9. Learning Notes

- Understand the difference between reflected and stored XSS.
- Learn HTML, attribute, and JavaScript output contexts.
- Practice identifying unsafe reflection.
- Never test systems without authorization.

10. References

- https://portswigger.net/web-security/cross-site-scripting/reflected
- https://owasp.org/www-community/attacks/xss/

---

Project: n0tPerF3ct4u
Mindset: Think like an attacker. Secure like a defender.
