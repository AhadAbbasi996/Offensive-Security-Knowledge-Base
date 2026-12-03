# DOM XSS in jQuery selector sink using a hashchange event

## Lab Overview
- **Platform:** PortSwigger Web Security Academy
- **Category:** DOM-Based XSS
- **Difficulty:** Apprentice
- **Status:** Not Solved

## Objective
Exploit the vulnerable jQuery selector to execute `print()` in the victim's browser.

## Exploitation

1. Inspected the home page and identified the vulnerable jQuery `$()` selector.
2. Opened the lab's Exploit Server.
3. Added the following iframe in the Body section:

```html
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
```

4. Clicked **Store** and then **View exploit** to test the payload.
5. Clicked **Deliver to victim** to complete the lab.

## Result
The hash change triggered the vulnerable jQuery selector, causing the injected `print()` function to execute in the victim's browser.

## Key Findings
- `location.hash` was used as the input source.
- jQuery's `$()` selector acted as the vulnerable sink.
- The `hashchange` event triggered the DOM-based XSS.

## Remediation
- Avoid passing untrusted input directly to jQuery selectors.
- Validate and sanitize URL hash values.
- Use safe DOM APIs instead of dynamic HTML selectors.

## Reference
[PortSwigger – DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
