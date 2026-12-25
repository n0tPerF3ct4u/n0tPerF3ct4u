# Mission 004: SQL Injection (SQLi)

**Category:** Injection  
**Difficulty:** Intermediate  
**Status:** Learning Guide

## Objective
Understand how unsafe construction of database queries can allow input to alter query logic.

## Overview
SQL injection occurs when untrusted input is incorporated into SQL statements in a way that changes the intended query structure.

## Common Indicators
- Database-related errors triggered by ordinary input.
- Unexpected differences in application behavior.
- Search, filter, login, or lookup parameters that influence database queries.

These indicators are not proof on their own.

## Authorized Lab Methodology
1. Work only in a dedicated SQLi training lab or explicitly authorized test environment.
2. Establish normal application behavior using benign input.
3. Follow the lab's guided exercises to identify whether input changes query behavior.
4. Use only the lab's intended proof-of-concept steps.
5. Avoid destructive statements, data extraction beyond the lab objective, and testing production databases.
6. Preserve sanitized evidence and explain limitations.

## Impact
Possible consequences include unauthorized data access or modification, depending on database privileges and application design. Do not claim database compromise without evidence.

## Remediation
- Use parameterized queries / prepared statements.
- Avoid building SQL through string concatenation.
- Apply least-privilege database accounts.
- Validate input as a secondary control.
- Handle database errors safely and log details server-side.

## References
- https://portswigger.net/web-security/sql-injection
- https://owasp.org/www-community/attacks/SQL_Injection

*Learning guide only. Use intentionally vulnerable labs; do not test production databases without explicit written authorization.*
