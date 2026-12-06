# Lab: Blind OS Command Injection with Output Redirection

- **Platform:** PortSwigger Web Security Academy
- **Category:** OS Command Injection
- **Difficulty:** Practitioner
- **Status:** Solved

## Objective

Exploit a blind OS command injection vulnerability to execute the `whoami` command and retrieve its output through a publicly accessible file.

## Exploitation

1. Intercept the feedback submission request using Burp Suite.
2. Modify the `email` parameter with the following payload:

```text
email=||whoami>/var/www/images/output.txt||
```

3. Forward the modified request.
4. Intercept a request that loads a product image.
5. Modify the `filename` parameter:

```text
filename=output.txt
```

6. Forward the request and observe the response containing the output of the `whoami` command.

## Alternative Payloads

Depending on the shell syntax and command context, other command separators may work:

```bash
;whoami>/var/www/images/output.txt
&&whoami>/var/www/images/output.txt
|whoami>/var/www/images/output.txt
```

These are context-dependent alternatives; the documented `||` payload is the confirmed solution.

## Result

The application executed the injected `whoami` command and redirected its output to `output.txt` inside `/var/www/images/`.

By requesting the file through the image-loading URL, the command output was successfully retrieved. The lab was solved.

## Key Finding

Blind OS command injection can be exploited using **output redirection** to save command results into a file that can be accessed through the web application.

## Important Technical Explanation

- `||` is the shell OR operator. The next command executes if the preceding command fails.
- `whoami` identifies the current operating system user.
- `>` redirects command output into a file.
- `/var/www/images/` is a writable directory accessible through the application's image-loading functionality.
- `output.txt` stores the command output, which can then be retrieved through an HTTP request.

## Remediation

- Avoid passing user-controlled input directly to shell commands.
- Use safe APIs instead of shell execution.
- Validate input using strict allowlists.
- Restrict write permissions on web-accessible directories.
- Prevent unauthorized access to uploaded or generated files.
- Run application processes with least privilege.

## Reference

[PortSwigger – Blind OS Command Injection with Output Redirection](https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection)
