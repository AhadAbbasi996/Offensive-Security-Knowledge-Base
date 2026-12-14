# 07-Reflected XSS into Attribute with Angle Brackets HTML-Encoded

**Platform:** PortSwigger Web Security Academy  
**Category:** Cross-Site Scripting (XSS)  
**Difficulty:** Apprentice  
**Status:** Solved

## Objective
Inject JavaScript into a reflected HTML attribute and execute `alert(1)` even though angle brackets are HTML-encoded.

## Exploitation
1. Enter a random string in the search box.
2. Intercept the request using Burp Suite and send it to Repeater.
3. Observe that the input is reflected inside a quoted HTML attribute.
4. Replace the input with this payload:

```html
"onmouseover="alert(1)
```

5. Open the resulting URL in the browser and move the mouse over the injected element.

## Alternative Payloads

If the primary payload does not work, try these context-dependent alternatives:

```html
"onmouseover="alert(1)" 
```

```html
"onfocus="alert(1)" autofocus="
```

```html
"onclick="alert(1)
```

```html
"onmouseenter="alert(1)
```

**Note:** These payloads depend on the reflected HTML element and its attributes. They are alternatives to test, not guaranteed replacements.

## Result
The injected event handler executes JavaScript and triggers `alert(1)`, successfully solving the lab.

## Key Finding
HTML-encoding angle brackets does not prevent XSS when an attacker can break out of a quoted attribute and inject an event handler.

## Remediation
- Properly encode user input according to its HTML attribute context.
- Avoid inserting untrusted input directly into HTML.
- Use secure templating and output-encoding methods.

## Reference
[PortSwigger – Reflected XSS into Attribute with Angle Brackets HTML-Encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)
