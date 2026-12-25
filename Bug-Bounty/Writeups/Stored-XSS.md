Mission 002: Stored Cross-Site Scripting (Stored XSS)

Author: n0tPerF3ct4u
Category: Web Application Security
Difficulty: Beginner
Platform: PortSwigger Web Security Academy
Status: Learning Documentation

---

1. Objective

Understand how Stored Cross-Site Scripting occurs when an application stores untrusted user input and later renders it in a browser without appropriate output encoding.

2. Vulnerability Overview

Stored XSS is a client-side security vulnerability in which injected content is permanently or persistently stored by an application and subsequently delivered to users.

Common locations include:

- Comment sections
- User profiles
- Forum posts
- Product reviews
- Message boards

3. Potential Impact

Depending on the application and security controls, Stored XSS may result in:

- JavaScript execution in users' browsers.
- Unauthorized actions in the application's context.
- Exposure of information accessible to the affected page.
- Compromise of user interactions and application integrity.

4. Authorized Testing Environment

Platform: PortSwigger Web Security Academy

Topic: Stored Cross-Site Scripting

https://portswigger.net/web-security/cross-site-scripting/stored

Testing must remain within authorized training environments.

5. Testing Methodology

1. Identify application fields that accept user input.
2. Determine whether submitted content is stored.
3. Revisit the page where the content is displayed.
4. Inspect how the stored input is rendered.
5. Determine whether output encoding is applied correctly.
6. Verify behavior using a harmless proof of concept in the authorized lab.
7. Document observations and evidence.

6. Proof of Concept

For an authorized training lab, a basic demonstration payload is:

<script>alert(1)</script>

The payload is only a learning example. Whether it executes depends on the rendering context and application defenses.

7. Root Cause

The application stores untrusted input and later renders it in an unsafe context without appropriate output encoding or sanitization.

8. Recommended Remediation

- Apply context-aware output encoding.
- Validate input according to business requirements.
- Use secure templating systems.
- Sanitize HTML when rich-text input is required.
- Avoid unsafe DOM manipulation.
- Implement Content Security Policy as an additional defense.
- Apply secure coding practices throughout the application.

9. Stored XSS vs Reflected XSS

Aspect| Reflected XSS| Stored XSS
Input handling| Reflected immediately| Stored by application
Persistence| Usually temporary| Persistent
Delivery| Crafted request or link| Stored content displayed later
Potential victims| Request recipient| Users viewing affected content

10. Learning Outcomes

- Understand persistent client-side injection.
- Recognize unsafe storage and rendering patterns.
- Understand output encoding.
- Learn responsible vulnerability reporting.
- Practice remediation techniques.

11. References

- https://portswigger.net/web-security/cross-site-scripting/stored
- https://owasp.org/www-community/attacks/xss/

---

Repository: n0tPerF3ct4u
Mission: 002
Mindset: Think like an attacker. Secure like a defender.

Documentation example only. Add verified lab observations before presenting this as a completed vulnerability finding.
