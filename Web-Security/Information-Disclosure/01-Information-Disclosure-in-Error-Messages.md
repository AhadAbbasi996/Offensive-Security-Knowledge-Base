# Lab: Information Disclosure in Error Messages

**Difficulty:** APPRENTICE  
**Status:** Solved

## Objective

Identify the vulnerable third-party framework and its version through verbose error messages.

## Steps

1. Open a product page and intercept its GET request using Burp Suite.
2. Send the request to Burp Repeater.
3. Modify the `productId` parameter with a non-integer value:

```http
GET /product?productId="example"
```

4. Send the request and inspect the response.
5. The resulting exception displays a full stack trace revealing the framework and version.

## Finding

- **Framework:** Apache Struts 2
- **Version:** 2.3.31

## Solution

Submit the discovered version number:

```text
2 2.3.31
```

## Key Takeaways

- Verbose error messages can expose sensitive application information.
- Stack traces may reveal framework names and versions.
- Unexpected input types can trigger useful error disclosures.

## Remediation

- Disable detailed error messages in production.
- Display generic error responses to users.
- Log detailed exceptions securely on the server.
- Keep third-party frameworks updated.
