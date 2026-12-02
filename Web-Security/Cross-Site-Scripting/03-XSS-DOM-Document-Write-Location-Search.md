# DOM XSS in document.write sink using source location.search

## Lab Overview
- **Platform:** PortSwigger Web Security Academy
- **Category:** DOM-Based Cross-Site Scripting (XSS)
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective
Exploit the DOM-based XSS vulnerability in the search query tracking functionality to execute JavaScript using the `alert()` function.

## Exploitation

1. Entered a random alphanumeric string into the search box.
2. Inspected the page element and observed that the input was inserted into an `img` element's `src` attribute.
3. Identified `location.search` as the source and `document.write()` as the vulnerable sink.
4. Used the following payload in the search box:

**Payload:**

```html
"><svg onload=alert(1)>
```

## Result

The payload broke out of the existing HTML attribute and injected an SVG element.

Its `onload` event executed `alert(1)`, confirming successful DOM-based XSS exploitation.

## Key Findings
- User-controlled URL parameters were processed through `location.search`.
- The application passed this data to `document.write()`.
- Improper handling of input allowed HTML injection and JavaScript execution.

## Remediation
- Avoid using `document.write()` with untrusted data.
- Use safe DOM APIs such as `textContent`.
- Validate and safely handle URL parameters.
- Apply context-aware output encoding.

## Reference
[PortSwigger – DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
