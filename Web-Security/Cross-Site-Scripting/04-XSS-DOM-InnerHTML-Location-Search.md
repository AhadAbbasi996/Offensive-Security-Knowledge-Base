# DOM XSS in innerHTML sink using source location.search

## Lab Overview
- **Platform:** PortSwigger Web Security Academy
- **Category:** DOM-Based Cross-Site Scripting (XSS)
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective
Exploit the DOM-based XSS vulnerability in the search functionality by injecting JavaScript that executes `alert(1)`.

## Exploitation

1. Entered the following payload into the search box:

```html
<img src=1 onerror=alert(1)>
```

2. Clicked the Search button.
3. The application processed the search input through `location.search` and inserted it into the page using `innerHTML`.

## Result

The invalid image source triggered the `onerror` event handler, executing `alert(1)` and confirming successful DOM-based XSS exploitation.

## Key Findings
- User-controlled `location.search` data reached the `innerHTML` sink.
- Untrusted input was interpreted as HTML.
- JavaScript execution was achieved through an injected event handler.

## Remediation
- Avoid assigning untrusted data to `innerHTML`.
- Use `textContent` for plain text.
- Sanitize HTML when HTML input is genuinely required.
- Apply appropriate output encoding.

## Reference
[PortSwigger – DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
