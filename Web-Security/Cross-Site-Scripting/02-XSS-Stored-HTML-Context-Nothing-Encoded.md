# Stored XSS into HTML context with nothing encoded

## Lab Overview
- **Platform:** PortSwigger Web Security Academy
- **Category:** Stored Cross-Site Scripting (XSS)
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective
Exploit the comment functionality to execute JavaScript when a blog post is viewed.

## Exploitation

1. Opened a blog post and navigated to the comment section.
2. Injected the following payload into the comment box:

```html
<script>alert(1)</script>
```

3. Entered the required name, email, and website details.
4. Submitted the comment using **Post comment**.
5. Returned to the blog post.

## Result

The application stored the injected payload and executed it when the blog post was viewed again.

The browser displayed an `alert(1)` popup, confirming successful Stored XSS exploitation.

## Key Findings
- The comment functionality was vulnerable to Stored XSS.
- User input was stored without proper HTML encoding.
- Injected JavaScript executed when visitors viewed the affected blog post.

## Remediation
- Apply context-aware output encoding.
- Sanitize untrusted HTML where necessary.
- Use secure templating practices.
- Implement Content Security Policy (CSP) as an additional defense.

## Reference
[PortSwigger – Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored)
