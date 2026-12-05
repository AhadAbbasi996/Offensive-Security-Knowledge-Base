# OS Command Injection – Simple Case

**Platform:** PortSwigger Web Security Academy  
**Category:** OS Command Injection  
**Difficulty:** Apprentice  
**Status:** Solved

## Objective

Exploit an OS command injection vulnerability in the product stock checker to execute the `whoami` command and identify the current operating system user.

## Exploitation

1. Open a product page and use the stock checker functionality.
2. Intercept the stock check request using Burp Suite and send it to Repeater.
3. Identify the `storeId` parameter in the request.
4. Modify its value by appending the command injection payload:

```bash
1|whoami
```

5. Send the modified request.
6. Observe the response containing the output of the injected command.

## Alternative Payloads

Depending on the operating system and shell command syntax, these command separators may also work:

```bash
1;whoami
```

```bash
1&&whoami
```

```bash
1%26%26whoami
```

**Note:** These are context-dependent alternatives, not guaranteed replacements. The primary lab solution uses `1|whoami`.

## Result

The injected command executes successfully and returns the current operating system username:

```text
peter-NdkvDe
```

The lab is successfully solved.

## Key Finding

OS Command Injection occurs when an application passes user-controlled input to an operating system command without proper validation or safe handling.

The pipe (`|`) operator allows the attacker to execute an additional command by separating it from the original command.

## Important

- **Vulnerability:** OS Command Injection
- **Injection Point:** `storeId` parameter
- **Injection Technique:** Command chaining using the pipe (`|`) operator
- **Injected Command:** `whoami`
- **Command Output:** `peter-NdkvDe`

The `whoami` command identifies the user account under which the operating system process is running.

Unlike SQL Injection, which targets database queries, OS Command Injection targets commands executed by the underlying operating system.

## Remediation

- Avoid passing user-controlled input directly into shell commands.
- Use language-specific APIs instead of executing shell commands.
- Validate product and store IDs against expected formats.
- Apply strict input validation and allowlisting.
- Run application processes with minimum required privileges.

## Reference

[PortSwigger – OS Command Injection: Simple Case](https://portswigger.net/web-security/os-command-injection/lab-simple)
