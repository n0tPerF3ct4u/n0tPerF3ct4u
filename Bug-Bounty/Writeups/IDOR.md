# Mission 003: Insecure Direct Object Reference (IDOR)

**Category:** Access Control  
**Difficulty:** Beginner–Intermediate  
**Status:** Learning Guide

## Objective
Understand object-level authorization failures.

## Overview
IDOR is a form of broken access control in which an application uses a user-controlled object reference but fails to verify that the current user is authorized to access that object. References may appear in URLs, request bodies, or API parameters.

## Authorized Lab Methodology
1. Use a purpose-built access-control lab with test accounts supplied by the platform.
2. Identify an object reference associated with your own test account.
3. Observe the application's normal authorization behavior.
4. Follow the lab instructions to compare access using the second lab-provided account.
5. Verify whether the server enforces ownership or role checks.
6. Record the exact object type and demonstrated access boundary. Do not access real users' data.

## Impact
Potential exposure or modification of another user's records. Describe only the actions and data access proven in the lab.

## Remediation
- Enforce authorization server-side on every object operation.
- Derive identity from the authenticated session, not a client-supplied owner ID.
- Apply deny-by-default policies.
- Use indirect references only as defense-in-depth, not as a replacement for authorization.
- Add tests for cross-user and cross-role access.

## Evidence to Record
Test roles, object type, sanitized request/response, expected versus observed authorization, and verified impact.

## References
- https://portswigger.net/web-security/access-control/idor
- https://owasp.org/Top10/A01_2021-Broken_Access_Control/

*Learning guide only. Never enumerate or access objects belonging to real users.*
