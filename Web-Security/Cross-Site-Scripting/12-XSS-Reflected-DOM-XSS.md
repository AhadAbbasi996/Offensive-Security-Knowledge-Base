# Reflected DOM XSS

**Platform:** PortSwigger Web Security Academy  
**Category:** Cross-Site Scripting (XSS)  
**Difficulty:** Practitioner  
**Status:** Not Solved

## Objective

Exploit a reflected DOM XSS vulnerability by injecting JavaScript through the search functionality and executing `alert(1)`.

## Exploitation

1. Enable Intercept in Burp Suite Proxy.
2. Open the lab and search for a random test string, such as `XSS`.
3. Intercept and forward the search request.
4. Observe that the search term is reflected in the `search-results` JSON response.
5. Open `searchResults.js` from the Burp Suite Site Map and identify the unsafe use of `eval()`.
6. Experiment with different search inputs and observe that quotation marks are escaped, but backslashes are not.
7. Replace the search term with this payload:

```javascript
\"-alert(1)}//
```

8. Submit the search request and observe whether the injected JavaScript executes.

## Alternative Payloads

The following are variations to investigate, but their success depends on the exact JSON structure and JavaScript context:

```javascript
\"-alert(document.domain)}//
```

```javascript  
\"-alert('XSS')}// 
```

**Note:** These are context-dependent variations, not guaranteed replacements. The primary lab solution uses `\"-alert(1)}//`.

## Result

The injected payload escapes the intended string context and executes `alert(1)` through the unsafe JavaScript evaluation, successfully solving the lab.

## Key Finding

Reflected DOM XSS occurs when server-reflected data is processed by client-side JavaScript and passed to an unsafe execution sink such as `eval()`.

## Important

- **Source:** Search input supplied through the HTTP request.
- **Reflection:** `search-results` JSON response.
- **JavaScript File:** `searchResults.js`.
- **Dangerous Sink:** `eval()`.
- **Root Cause:** Backslashes are not properly escaped in the reflected JSON data.

The payload exploits improper backslash escaping. The additional backslash effectively cancels the escaping of the quotation mark, allowing the injected expression to break out of the intended string.

The `-` operator separates JavaScript expressions, while `}` closes the JSON object structure and `//` comments out the remaining code.

## Remediation

- Avoid using `eval()` with untrusted input.
- Properly escape backslashes and quotation marks during JSON serialization.
- Use `JSON.stringify()` for safe JSON generation.
- Treat reflected data as untrusted input.
- Use safe parsing methods instead of dynamically evaluating strings as JavaScript.

## Reference

[PortSwigger – Reflected DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected)
