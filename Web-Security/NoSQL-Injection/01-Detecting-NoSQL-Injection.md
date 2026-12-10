# Lab: Detecting NoSQL Injection

**Difficulty:** APPRENTICE  
**Status:** Not solved

## Objective

Exploit a NoSQL injection vulnerability in a MongoDB-powered product category filter to display unreleased products.

## Steps

1. Open the lab and navigate to the product category filter.
2. Intercept the category filter request using Burp Suite.
3. Send the request to Burp Repeater.
4. Inspect how the application processes the category parameter.
5. Test whether the application accepts NoSQL operators or unexpected input types.
6. Modify the category parameter to manipulate the MongoDB query.
7. Observe whether unreleased products appear in the response.

## Key Takeaways

- NoSQL injection occurs when untrusted input is interpreted as part of a database query.
- MongoDB supports query operators that can alter query behavior.
- Input validation and safe query construction are essential to prevent NoSQL injection.

## Remediation

- Validate input types and expected values.
- Avoid directly incorporating user input into database query objects.
- Use safe query construction and parameterized approaches where supported.
- Apply least-privilege permissions to database accounts.
