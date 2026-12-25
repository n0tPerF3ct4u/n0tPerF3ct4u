# Mission 005: Broken Access Control

**Category:** Authorization  
**Difficulty:** Intermediate  
**Status:** Learning Guide

## Objective
Recognize cases where an application does not consistently enforce what an authenticated user is allowed to do.

## Overview
Broken access control occurs when users can act outside their intended permissions. Examples include accessing another role's function, bypassing server-side checks, or performing unauthorized actions through an API.

## Authorized Lab Methodology
1. Use a lab that provides multiple roles or test accounts.
2. Map the documented permissions for each role.
3. Observe normal access to a function using the appropriate account.
4. Follow the lab exercise to test whether the server independently enforces the permission.
5. Compare expected and observed behavior.
6. Stop at the lab objective; do not modify real records.

## Impact
Potential unauthorized viewing, creation, modification, or deletion of resources. Report only the specific action demonstrated.

## Remediation
- Centralize and enforce authorization checks server-side.
- Apply deny-by-default rules.
- Check permissions on every request, including API requests.
- Avoid relying on hidden UI controls.
- Add role- and object-level authorization tests.

## References
- https://owasp.org/Top10/A01_2021-Broken_Access_Control/
- https://portswigger.net/web-security/access-control

*Learning guide only. Do not attempt privilege escalation on systems outside an explicitly authorized scope.*
