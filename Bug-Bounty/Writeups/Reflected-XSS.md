# Mission 001: Reflected Cross-Site Scripting (XSS)

**Category:** Web Application Security  
**Difficulty:** Beginner  
**Status:** Learning Guide

## Objective
Understand reflected XSS and how untrusted request data can be returned in an HTTP response and interpreted by the browser.

## Overview
Reflected XSS occurs when user-controlled input is included in a response without context-appropriate output encoding. The input is generally delivered through a request and reflected in the resulting page rather than stored for later visitors.

## Where to Look
- Search parameters
- Error messages
- Form validation messages
- URL parameters rendered in page content

## Authorized Lab Methodology
1. Use a designated XSS training lab, such as PortSwigger Web Security Academy.
2. Identify a parameter that is reflected in the response.
3. Submit a harmless marker and locate it in the rendered page or response.
4. Determine the output context: HTML text, attribute, JavaScript, or URL.
5. Check whether context-appropriate encoding is applied.
6. In the lab only, use the platform's intended proof-of-concept exercise and record the observed result.

## Safe Demonstration
A common training string is ` <script>alert(1)</script> `. It is not universal: context, parsing, and defenses determine whether it is interpreted as code. Do not test it against systems without explicit authorization.

## Impact
Possible impact includes script execution in a user's browser and actions or data exposure within the affected application's security context. State only impact demonstrated by evidence.

## Remediation
- Apply context-aware output encoding.
- Prefer safe templating and DOM APIs.
- Avoid inserting untrusted data into executable contexts.
- Use Content Security Policy as defense-in-depth.

## Evidence to Record
Parameter name, sanitized request/response, reflection location, output context, observed encoding, and reproducible lab steps.

## References
- https://portswigger.net/web-security/cross-site-scripting/reflected
- https://owasp.org/www-community/attacks/xss/

*Learning guide only. Add verified lab observations before marking this as a completed finding.*
