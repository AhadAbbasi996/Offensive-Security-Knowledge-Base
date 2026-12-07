# Lab 02 : File path traversal, traversal sequences blocked with absolute path bypass

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Path Traversal

### Objective
Bypass traversal sequence filtering and retrieve the contents of `/etc/passwd`.

### Vulnerability
The application blocks directory traversal sequences such as `../` but treats the supplied filename as relative to a default working directory. It does not properly restrict absolute file paths.

### Exploitation

1. Open the lab and browse the product page.
2. Intercept a product image request using Burp Suite.
3. Send the request to Repeater.
4. Locate the `filename` parameter.
5. Replace its value with:

**Payload:**
```text
/etc/passwd
```

6. Send the request.
7. Observe the response containing the contents of `/etc/passwd`.

### Alternative Payloads

**1. Absolute path variations**
```text
/etc/passwd
//etc/passwd
```

**2. URL-encoded path**
```text
%2Fetc%2Fpasswd
```

**3. Double URL-encoded path**
```text
%252Fetc%252Fpasswd
```

**4. Absolute path with traversal sequences**
```text
/var/www/images/../../../etc/passwd
```

*Note: These are testing variations, not confirmed working payloads for this lab. Their effectiveness depends on how the application processes and normalizes paths.*

### Key Finding
Blocking `../` sequences alone is insufficient to prevent path traversal. The application accepted an absolute file path, allowing access to `/etc/passwd`.

### Remediation
- Canonicalize file paths before validation.
- Restrict file access to an authorized base directory.
- Reject paths that resolve outside the permitted directory.
- Use an allowlist of permitted filenames instead of raw user input.

### References
- [PortSwigger - Path Traversal](https://portswigger.net/web-security/file-path-traversal)
- [PortSwigger - Lab: Absolute Path Bypass](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass)
