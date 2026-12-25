# Mission 002: Stored Cross-Site Scripting (XSS)

**Category:** Web Application Security  
**Difficulty:** Beginner  
**Status:** Learning Guide

## Objective
Understand how stored user content can later be rendered unsafely in a browser.

## Overview
Stored XSS occurs when an application saves untrusted content and later displays it without suitable output encoding or sanitization. Common locations include comments, profiles, forum posts, and reviews.

## Authorized Lab Methodology
1. Use a dedicated stored-XSS training lab.
2. Identify a field that saves user-controlled content.
3. Submit a harmless marker and confirm whether it persists after reloading.
4. Inspect how the saved content is rendered.
5. Determine the output context and whether appropriate encoding is used.
6. Follow the lab's intended proof-of-concept instructions and record only what you observe.

## Impact
Depending on context, stored content may affect multiple users who view the affected page. Do not assume account takeover or sensitive-data exposure unless the lab evidence demonstrates it.

## Remediation
- Contextually encode output every time data is rendered.
- Sanitize HTML when rich text is a required feature.
- Use safe templating and DOM APIs.
- Restrict allowed markup and attributes.
- Apply Content Security Policy as defense-in-depth.

## Evidence to Record
Input location, persistence behavior, page where it is rendered, affected roles, sanitized evidence, and reproducible steps.

## References
- https://portswigger.net/web-security/cross-site-scripting/stored
- https://owasp.org/www-community/attacks/xss/

*Learning guide only. Add verified lab observations before marking this as a completed finding.*
