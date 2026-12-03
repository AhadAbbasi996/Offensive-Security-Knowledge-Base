# DOM XSS in AngularJS Expression with Angle Brackets and Double Quotes HTML-Encoded

**Platform:** PortSwigger Web Security Academy  
**Category:** Cross-Site Scripting (XSS)  
**Difficulty:** Practitioner  
**Status:** Solved

## Objective

Exploit an AngularJS expression injection vulnerability in the search functionality and execute `alert(1)` even when angle brackets and double quotes are HTML-encoded.

## Exploitation

1. Enter a random alphanumeric string into the search box.
2. View the page source and observe that the reflected input is inside an element containing the `ng-app` directive.
3. Confirm that AngularJS processes expressions within double curly braces.
4. Replace the search input with this payload:

```javascript
{{$on.constructor('alert(1)')()}}
```

5. Click **Search**.
6. Observe the JavaScript execution and the triggered alert.

## Alternative Payloads

Depending on the AngularJS version, expression context, and available scope objects, these variations may also work:

```javascript
{{constructor.constructor('alert(1)')()}}
```

```javascript
{{$on.constructor('alert(document.domain)')()}}
```

```javascript
{{[].constructor.constructor('alert(1)')()}}
```

**Note:** These are context-dependent alternatives, not guaranteed replacements. The primary lab solution uses `{{$on.constructor('alert(1)')()}}`.

## Result

The AngularJS expression is evaluated by the application and executes JavaScript, triggering `alert(1)` and successfully solving the lab.

## Key Finding

HTML-encoding angle brackets and double quotes does not prevent XSS when attacker-controlled input is evaluated as an AngularJS expression.

## Important

- **Framework:** AngularJS
- **Directive:** `ng-app` — identifies the application root where AngularJS processes expressions.
- **Expression Syntax:** `{{ ... }}` — allows AngularJS to evaluate expressions.
- **Technique:** Uses `$on.constructor` to access the JavaScript Function constructor and execute injected code.

Unlike traditional HTML-based XSS, this vulnerability abuses AngularJS expression evaluation. The attacker does not need to inject HTML tags to execute JavaScript.

## Remediation

- Avoid evaluating untrusted user input as AngularJS expressions.
- Do not dynamically compile attacker-controlled templates.
- Use secure AngularJS configurations and avoid unsafe expression evaluation.
- Upgrade outdated AngularJS versions and apply appropriate security controls.
- Treat user-controlled input as data rather than executable expressions.

## Reference

[PortSwigger – DOM XSS in AngularJS Expression with Angle Brackets and Double Quotes HTML-Encoded](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression)
