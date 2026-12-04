# Stored DOM XSS

**Platform:** PortSwigger Web Security Academy  
**Category:** Cross-Site Scripting (XSS)  
**Difficulty:** Practitioner  
**Status:** Not Solved

## Objective

Exploit a stored DOM-based XSS vulnerability in the blog comment functionality by bypassing weak angle-bracket encoding and executing `alert(1)`.

## Exploitation

1. Open the blog post and navigate to the comment section.
2. Submit a comment containing the following payload:

```html
<><img src=1 onerror=alert(1)>
```

3. Observe how the application processes the comment using JavaScript's `replace()` function.
4. The application attempts to encode angle brackets but only replaces the first occurrence of each character.
5. The initial angle brackets are encoded, while the subsequent HTML tags remain unaffected.
6. When the stored comment is processed and rendered, the injected image fails to load and triggers the `onerror` event.

## Alternative Payloads

Depending on the application's filtering behavior and browser support, these variations may also work:

```html
<><svg onload=alert(1)>
```

```html
<><img src=x onerror=alert(document.domain)>
```

```html
<><img src=x onerror=alert('XSS')>
```

**Note:** These are context-dependent alternatives, not guaranteed replacements. The primary lab solution uses `<><img src=1 onerror=alert(1)>`.

## Result

The injected HTML bypasses the weak filtering mechanism and executes JavaScript through the image's `onerror` event, triggering `alert(1)` and successfully solving the lab.

## Key Finding

JavaScript's `replace()` function replaces only the first matching occurrence when its first argument is a string rather than a global regular expression.

This allows additional angle brackets to bypass the application's incomplete filtering mechanism.

## Important

- **Vulnerability:** Stored DOM XSS.
- **Injection Point:** Blog comment functionality.
- **Filtering Mechanism:** JavaScript `replace()`.
- **Root Cause:** Only the first occurrence of angle brackets is encoded.
- **Payload Technique:** Insert an extra pair of angle brackets before the malicious HTML element.

Unlike reflected DOM XSS, this vulnerability involves stored comment data that is processed and rendered when the blog post is viewed.

The extra angle brackets are consumed by the weak filtering mechanism, leaving the subsequent malicious HTML unaffected.

## Remediation

- Use proper HTML sanitization libraries instead of simple string replacement.
- Avoid processing untrusted input with incomplete filtering logic.
- Use safe DOM APIs such as `textContent`.
- Apply context-aware output encoding.
- Prevent untrusted HTML and event handlers from being executed.

## Reference

[PortSwigger – Stored DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored)
