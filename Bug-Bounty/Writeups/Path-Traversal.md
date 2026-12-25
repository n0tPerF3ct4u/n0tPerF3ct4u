# Mission 008: Path Traversal

**Category:** File Handling  
**Difficulty:** Intermediate  
**Status:** Learning Guide

## Objective
Understand how unsafe handling of file paths can allow access outside an intended directory.

## Overview
Path traversal (directory traversal) occurs when an application uses user-controlled path components without safely constraining the resulting file path.

## Authorized Lab Methodology
1. Use a dedicated path-traversal lab with non-sensitive sample files.
2. Identify a feature that reads or downloads a file.
3. Establish the expected directory boundary.
4. Follow the lab's intended exercise to assess path validation.
5. Verify only access to the lab's designated proof file.
6. Do not attempt to read operating-system files, credentials, or real user data.

## Impact
Possible unauthorized reading or writing of files, depending on application functionality and filesystem permissions. State only what the lab demonstrates.

## Remediation
- Avoid accepting raw filesystem paths from users.
- Map user choices to server-side identifiers.
- Canonicalize paths and enforce an allowed base directory.
- Use least-privilege filesystem permissions.
- Separate uploaded content from executable application files.

## References
- https://portswigger.net/web-security/file-path-traversal
- https://owasp.org/www-community/attacks/Path_Traversal

*Learning guide only. Use only the lab's designated files and environment.*
