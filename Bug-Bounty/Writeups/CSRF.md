# Mission 006: Cross-Site Request Forgery (CSRF)

**Category:** Web Application Security  
**Difficulty:** Intermediate  
**Status:** Learning Guide

## Objective
Understand how a browser may be induced to send an unwanted state-changing request using a user's authenticated session.

## Overview
CSRF occurs when an application accepts an unwanted request because it relies on ambient browser credentials and does not adequately verify that the request was intentionally initiated by the user.

## Authorized Lab Methodology
1. Use a dedicated CSRF lab with test accounts.
2. Identify a state-changing action in the lab.
3. Review how the application validates request origin and intent.
4. Follow the lab's intended demonstration and verify only against the supplied test account.
5. Record the protections present and the observed result.

## Impact
A victim's browser may perform an action they did not intend, if the required session and browser conditions are met. Explain prerequisites rather than overstating impact.

## Remediation
- Use anti-CSRF tokens for state-changing requests.
- Set appropriate SameSite cookie attributes.
- Validate Origin or Referer where appropriate.
- Do not use GET for state-changing operations.
- Require re-authentication or step-up verification for sensitive actions.

## References
- https://portswigger.net/web-security/csrf
- https://owasp.org/www-community/attacks/csrf

*Learning guide only. Never induce requests from real users or accounts.*
