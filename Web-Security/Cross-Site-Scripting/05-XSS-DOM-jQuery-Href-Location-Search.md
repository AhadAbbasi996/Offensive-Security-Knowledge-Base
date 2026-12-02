# DOM XSS in jQuery anchor href attribute sink using location.search

## Lab Overview
- **Platform:** PortSwigger Web Security Academy
- **Category:** DOM-Based Cross-Site Scripting (XSS)
- **Difficulty:** Apprentice
- **Status:** Not Solved

## Objective
Exploit the vulnerable `href` attribute on the Submit Feedback page to make the Back link execute JavaScript that displays `document.cookie`.

## Exploitation

1. Opened the Submit Feedback page.
2. Modified the `returnPath` query parameter with a random alphanumeric string.
3. Inspected the Back link and confirmed that the input was reflected inside its `href` attribute.
4. Replaced the parameter value with:

**Payload:**

```javascript
javascript:alert(document.cookie)
```

5. Pressed Enter and clicked the Back link.

## Result
The Back link executed the injected JavaScript and displayed `document.cookie`, confirming DOM-based XSS through a jQuery `href` attribute sink.

## Key Findings
- `location.search` was the source of user-controlled data.
- jQuery used this data to modify an anchor's `href` attribute.
- The `javascript:` URL scheme enabled JavaScript execution.

## Remediation
- Never assign untrusted input directly to URL attributes.
- Validate URLs against an allowlist of permitted schemes.
- Reject dangerous schemes such as `javascript:`.
- Use safe DOM APIs and validate user-controlled navigation paths.

## Reference
[PortSwigger – DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
