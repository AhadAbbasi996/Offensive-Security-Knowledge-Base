# Lab: File path traversal, traversal sequences stripped with superfluous URL-decode

**Difficulty:** Practitioner  
**Status:** Solved  
**Category:** Path Traversal

### Objective
Bypass path traversal filtering using double URL encoding and retrieve the contents of `/etc/passwd`.

### Vulnerability
The application blocks input containing path traversal sequences before performing URL decoding. However, it subsequently decodes the input again before using it.

This creates an opportunity to bypass the filter using double URL encoding.

### Exploitation

1. Open the lab and browse the product page.
2. Intercept a product image request using Burp Suite.
3. Send the request to Repeater.
4. Locate the `filename` parameter.
5. Replace its value with:

**Payload:**
```text
..%252f..%252f..%252fetc/passwd
```

6. Send the request.
7. Observe the response containing the contents of `/etc/passwd`.

### Alternative Payloads

**1. Double URL-encoded traversal**
```text
..%252f..%252f..%252fetc/passwd
```

**2. Double URL-encoded dots and slashes**
```text
%252e%252e%252f%252e%252e%252f%252e%252e%252fetc/passwd
```

**3. Mixed encoded and unencoded traversal**
```text
..%252f../..%252fetc/passwd
```

**4. Encoded slash variations**
```text
..%252F..%252F..%252Fetc/passwd
```

*Note: These are alternative testing variations, not confirmed working payloads for this specific lab. Encoding behavior depends on the application's filtering and decoding sequence.*

### Key Finding
The application performed security filtering before URL decoding. Double-encoded traversal sequences bypassed the initial filter and became valid directory traversal sequences after decoding.

### Remediation
- Decode input consistently before security validation.
- Canonicalize file paths before checking them.
- Validate the final resolved path against an authorized base directory.
- Avoid relying on string-based filtering.
- Use an allowlist of permitted filenames.

### References
- [PortSwigger - Path Traversal](https://portswigger.net/web-security/file-path-traversal)
- [PortSwigger - Lab: Superfluous URL Decode](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)
