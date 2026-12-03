# Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded

**Platform:** PortSwigger Web Security Academy  
**Category:** Cross-Site Scripting (XSS)  
**Difficulty:** Apprentice  
**Status:** Solved

## Objective

Break out of a reflected JavaScript string and execute `alert(1)` even though angle brackets are HTML-encoded.

## Exploitation

1. Enter a random alphanumeric string in the search box.
2. Intercept the search request using Burp Suite and send it to Repeater.
3. Observe that the search input is reflected inside a JavaScript string.
4. Replace the input with this payload:

```javascript
'-alert(1)-'
```

5. Copy the resulting URL and open it in the browser.
6. Observe the JavaScript execution and the triggered alert.

## Alternative Payloads

Depending on the JavaScript context and surrounding code, these variations may also work:

```javascript
'-alert(document.domain)-'
```

```javascript
';alert(1);//
```

```javascript
'-alert('XSS')-'
```

**Note:** These payloads are context-dependent alternatives, not guaranteed replacements. The primary lab solution uses `'-alert(1)-'`.

## Result

The injected payload breaks out of the JavaScript string and executes `alert(1)`, successfully solving the lab.

## Key Finding

HTML-encoding angle brackets does not prevent XSS when untrusted input is reflected inside a JavaScript string without proper JavaScript-context encoding.

## Important

Unlike HTML attribute-based XSS, this vulnerability occurs inside a **JavaScript string**.

The payload uses single quotes to terminate the existing string and inject JavaScript code. The `-` operators help maintain valid JavaScript syntax in the surrounding expression.

## Remediation

- Avoid inserting untrusted input directly into JavaScript code.
- Use context-aware output encoding.
- Safely serialize user-controlled data when embedding it in JavaScript.
- Prefer external JavaScript files and safe DOM APIs over dynamically generated scripts.

## Reference

[PortSwigger – Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded)
