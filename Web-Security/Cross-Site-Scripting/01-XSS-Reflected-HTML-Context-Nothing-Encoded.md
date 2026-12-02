# Reflected XSS into HTML context with nothing encoded

## Lab Overview

- **Lab:** Reflected XSS into HTML context with nothing encoded
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS) – Reflected XSS
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective

The objective was to exploit a reflected Cross-Site Scripting vulnerability in the application's search functionality by injecting JavaScript code that executes the `alert()` function in the browser.

## Methodology & Exploitation

### Step 1: Identify the Injection Point

Opened the lab and examined the application's search functionality.

The search feature accepted user-controlled input, making it a potential injection point for testing reflected XSS.

### Step 2: Inject the JavaScript Payload

Entered the following payload into the search box:

**Payload:**

```html
<script>alert(1)</script>
```

Clicked the Search button to submit the input.

### Step 3: Observe the Application Response

The application reflected the injected input into the HTML response without properly encoding the HTML special characters.

As a result, the browser interpreted the injected script as executable JavaScript rather than displaying it as plain text.

### Step 4: Verify JavaScript Execution

The browser successfully executed the injected JavaScript and displayed an alert popup containing:

```javascript
alert(1)
```

This confirmed that the search functionality was vulnerable to Reflected Cross-Site Scripting.

### Step 5: Lab Completion

After successfully executing the JavaScript payload, PortSwigger Web Security Academy marked the lab as **Solved**.

## Key Findings

- The application's search functionality was vulnerable to Reflected XSS.
- User-controlled input was reflected into the HTML response.
- HTML special characters were not properly encoded.
- Injected JavaScript executed successfully in the browser.
- The vulnerability allowed arbitrary JavaScript execution in the context of the vulnerable application.

## Key Takeaways

- Reflected XSS occurs when user-controlled input is included in an HTTP response and executed by the browser.
- HTML context determines how injected input is interpreted.
- Improper output encoding can allow attackers to inject executable HTML and JavaScript.
- The `<script>` tag can execute JavaScript when injected into an appropriate HTML context.
- Input handling and context-aware output encoding are essential for preventing XSS.

## Remediation

- Apply context-aware output encoding before inserting untrusted data into HTML responses.
- Use secure templating engines with automatic output escaping.
- Avoid inserting untrusted input directly into HTML.
- Implement Content Security Policy (CSP) as an additional security layer.
- Validate input where appropriate, without relying on input validation as the primary XSS defense.

## References

- [PortSwigger – Cross-site scripting (XSS)](https://portswigger.net/web-security/cross-site-scripting)
- [PortSwigger – Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected)
- [PortSwigger – Lab: Reflected XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)
