# DOM XSS in `document.write` Sink Using `location.search` Inside a Select Element

**Platform:** PortSwigger Web Security Academy  
**Category:** Cross-Site Scripting (XSS)  
**Difficulty:** Practitioner  
**Status:** Solved

## Objective

Exploit a DOM-based XSS vulnerability by controlling the `location.search` source, breaking out of a select element, and executing `alert(1)` through the `document.write` sink.

## Exploitation

1. Open a product page and inspect the stock checker functionality.
2. Identify the JavaScript code that extracts the `storeId` parameter from `location.search` and passes it to `document.write`.
3. Add a `storeId` parameter to the URL with a random alphanumeric value.
4. Observe that the supplied value appears as an option in the stock checker dropdown.
5. Inspect the dropdown using browser Developer Tools and confirm that the input is inserted inside a `<select>` element.
6. Replace the random value with this payload:

```html
"></select><img src=1 onerror=alert(1)>
```

7. Open the modified URL in the browser. The injected image fails to load, triggering the `onerror` event and executing `alert(1)`.

**Example URL (this worked ):**

```text
product?productId=1&storeId="></select><img%20src=1%20onerror=alert(1)>
```

## Alternative Payloads

Depending on the HTML context and browser behavior, these payload variations may also work:

```html
"></select><svg onload=alert(1)>
```

```html
"></select><img src=x onerror=alert(document.domain)>
```

```html
"></select><iframe src="javascript:alert(1)">
```

**Note:** These are context-dependent alternatives, not guaranteed replacements. The primary lab solution uses the injected image with an `onerror` event handler.

## Result

The injected payload breaks out of the select element, creates a new HTML element, and executes JavaScript through the `onerror` event, triggering `alert(1)` and successfully solving the lab.

## Key Finding

DOM-based XSS occurs when client-side JavaScript processes attacker-controlled data from a source such as `location.search` and passes it to an unsafe sink such as `document.write`.

## Important

- **Source:** `location.search` — retrieves attacker-controlled query parameters from the URL.
- **Sink:** `document.write` — writes supplied data into the HTML document.
- **Injection Context:** Inside a `<select>` element.
- **Payload Technique:** Break out of the select element using `</select>` and inject an HTML element with a JavaScript event handler.

Unlike reflected and stored XSS, this vulnerability is triggered by client-side JavaScript processing the URL parameter. The server does not need to store the payload.

## Remediation

- Avoid using `document.write` with untrusted input.
- Use safe DOM APIs such as `textContent` and `createElement`.
- Validate and sanitize URL parameters before processing them.
- Avoid inserting untrusted data directly into HTML.

## Reference

[PortSwigger – DOM XSS in document.write Sink Using location.search Inside a Select Element](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element)
