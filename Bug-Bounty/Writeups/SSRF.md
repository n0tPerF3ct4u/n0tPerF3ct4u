# Mission 007: Server-Side Request Forgery (SSRF)

**Category:** Server-Side Security  
**Difficulty:** Intermediate–Advanced  
**Status:** Learning Guide

## Objective
Understand how an application can be tricked into making server-side requests to unintended destinations.

## Overview
SSRF occurs when an application fetches a URL or resource based on untrusted input without sufficient destination controls. Depending on network placement and controls, this may expose internal services or cause unintended outbound requests.

## Authorized Lab Methodology
1. Use a dedicated SSRF lab with a simulated environment.
2. Identify the feature that causes the server to fetch a resource.
3. Establish normal behavior with the lab's permitted destination.
4. Follow the lab instructions to test destination validation.
5. Do not probe public IP ranges, cloud metadata services, internal networks, or third-party hosts outside the lab scope.
6. Record only the behavior demonstrated by the lab.

## Impact
Potential server-side access to unintended resources or network destinations. Impact depends on reachable services, credentials, and egress controls.

## Remediation
- Prefer allowlists of approved destinations.
- Resolve and validate addresses safely, including redirects.
- Block access to loopback, link-local, private, and otherwise restricted ranges as appropriate.
- Apply network egress controls.
- Avoid passing arbitrary user URLs to server-side fetchers.

## References
- https://portswigger.net/web-security/ssrf
- https://owasp.org/www-community/attacks/Server_Side_Request_Forgery

*Learning guide only. Do not use real internal networks or cloud metadata endpoints as test targets.*
