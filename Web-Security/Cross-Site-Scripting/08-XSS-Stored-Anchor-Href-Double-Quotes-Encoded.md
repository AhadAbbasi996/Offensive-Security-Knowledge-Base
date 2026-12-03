# Stored XSS into Anchor `href` Attribute with Double Quotes HTML-Encoded

**Platform:** PortSwigger Web Security Academy  
**Category:** Cross-Site Scripting (XSS)  
**Difficulty:** Apprentice  
**Status:** Solved

## Objective

Inject JavaScript into a stored anchor `href` attribute and execute `alert(1)` when the comment author's name is clicked.

## Exploitation

1. Submit a comment with a random alphanumeric string in the **Website** field.
2. Intercept the request using Burp Suite and send it to Repeater.
3. Reload the post and inspect the reflected Website value inside the anchor `href` attribute.
4. Replace the Website value with this payload:

```javascript
javascript:alert(1)
```

5. Submit the comment and revisit the post.
6. Click the comment author's name to trigger JavaScript execution.

## Alternative Payloads

Depending on browser behavior and the application's URL handling, these JavaScript URL variations may also work:

```javascript
javascript:alert(document.domain)
```

```javascript
javascript:alert('XSS')
```

```javascript
javascript:alert(1); 
```

**Note:** These are context-dependent variations, not guaranteed replacements. The primary lab solution uses `javascript:alert(1)`.

## Result

Clicking the comment author's name executes the injected JavaScript and triggers `alert(1)`, successfully solving the lab.

## Key Finding

HTML-encoding double quotes does not prevent XSS when an attacker can inject a JavaScript URL into an anchor's `href` attribute.

## Important

Unlike reflected XSS, this vulnerability is **Stored XSS** because the malicious payload is saved in the comment's Website field and executes when a visitor clicks the author's name.

The attack does not require breaking out of the HTML attribute. Instead, it abuses the browser's handling of the `javascript:` URL scheme.

## Remediation

- Validate and restrict URL schemes to trusted protocols such as `https`.
- Reject dangerous schemes such as `javascript:`.
- Apply context-aware output encoding.
- Sanitize untrusted URLs before inserting them into HTML attributes.

## Reference

[PortSwigger – Stored XSS into Anchor href Attribute with Double Quotes HTML-Encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded)
