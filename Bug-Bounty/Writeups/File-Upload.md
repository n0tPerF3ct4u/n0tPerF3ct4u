# Mission 009: File Upload Security

**Category:** Web Application Security  
**Difficulty:** Intermediate  
**Status:** Learning Guide

## Objective
Understand security risks caused by insufficient validation and handling of uploaded files.

## Overview
File upload vulnerabilities can occur when an application trusts client-supplied filenames, extensions, content types, or file contents, or stores uploads in an unsafe location.

## Authorized Lab Methodology
1. Use a purpose-built upload-security lab.
2. Review the documented file types and size limits.
3. Upload benign test files permitted by the lab.
4. Observe server-side validation, storage location behavior, and download handling.
5. Do not upload executable malware, web shells, or files intended to compromise a server.
6. Record the exact validation behavior and safe evidence.

## Impact
Depending on implementation, risks may include stored content spoofing, denial of service, unauthorized file access, or code execution. Do not claim code execution unless a safe, authorized lab explicitly demonstrates it.

## Remediation
- Allowlist required file types.
- Validate file signatures and content; do not trust extension or Content-Type alone.
- Generate server-side filenames.
- Enforce size limits and safe storage permissions.
- Store uploads outside the web root where possible.
- Prevent uploaded content from being executed.
- Scan files where appropriate and serve downloads with safe headers.

## References
- https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload
- https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html

*Learning guide only. Use harmless files in authorized labs; never upload payloads to systems without written permission.*
