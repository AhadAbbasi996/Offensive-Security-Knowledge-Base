# Lab: File path traversal, validation of start of path

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Path Traversal

### Objective
Bypass file path validation and retrieve the contents of `/etc/passwd`.

### Vulnerability
The application validates whether the supplied file path starts with an expected directory:

`/var/www/images/`

However, it does not verify whether the final resolved path remains inside that directory. This allows directory traversal sequences after the trusted prefix.

### Exploitation

1. Open the lab and browse the product page.
2. Intercept a product image request using Burp Suite.
3. Send the request to Repeater.
4. Locate the `filename` parameter.
5. Replace its value with:

**Payload:**
```text
/var/www/images/../../../etc/passwd
```

6. Send the request.
7. Observe the response containing the contents of `/etc/passwd`.

### Alternative Payloads

**1. Different traversal depths**
```text
/var/www/images/../../../../etc/passwd
/var/www/images/../../../../../etc/passwd
```

**2. URL-encoded traversal**
```text
/var/www/images/%2e%2e%2f%2e%2e%2f%2e%2e%2fetc/passwd
```

**3. Double URL-encoded traversal**
```text
/var/www/images/%252e%252e%252f%252e%252e%252f%252e%252e%252fetc/passwd
```

*Note: These are alternative testing variations, not confirmed working payloads for this specific lab. The primary payload is the confirmed solution.*

### Key Finding
The application only checked whether the supplied path started with the expected directory. It failed to validate the final resolved path, allowing access to files outside the intended directory.

### Remediation
- Canonicalize file paths before validation.
- Resolve the complete path and verify it remains inside the authorized base directory.
- Use safe path-handling functions instead of string-prefix checks.
- Restrict access to an allowlist of permitted files.
- Reject paths that escape the intended directory.

### References
- [PortSwigger - Path Traversal](https://portswigger.net/web-security/file-path-traversal)
- [PortSwigger - Lab: Validation of Start of Path](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path)
