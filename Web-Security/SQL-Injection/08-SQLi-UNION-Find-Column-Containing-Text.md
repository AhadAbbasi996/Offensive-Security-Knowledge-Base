# SQL injection UNION attack, finding a column containing text

## Lab Overview

**Lab:** SQL injection UNION attack, finding a column containing text  
**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection – UNION Attacks  
**Difficulty:** Practitioner  
**Status:** Solved

### Objective

The objective was to exploit a SQL injection vulnerability in the product category filter and identify which column in the original query could accept and display string data.

## Methodology & Exploitation

### Step 1: Intercept the Request

Opened the lab and selected a product category. Intercepted the request using Burp Suite and sent it to Burp Repeater for testing.

### Step 2: Determine the Number of Columns

First, tested the number of columns returned by the original query using `UNION SELECT`.

Payload:

```sql
'+UNION+SELECT+NULL,NULL,NULL--
```

**Result:** The application returned HTTP 200 OK, confirming that the original query contained three columns.

### Step 3: Identify the Text-Compatible Column

The lab provided a random string that needed to be retrieved from the database:

```text
ikWz3c
```

Tested the second column by replacing its `NULL` value with the provided string.

Payload:

```sql
'+UNION+SELECT+NULL,'ikWz3c',NULL--
```

**Result:** The application successfully returned the injected string in the response.

The response displayed:

```html
<th>ikWz3c</th>
```

This confirmed that the second column was compatible with string data.

### Step 4: Lab Completion

After submitting the successful payload, PortSwigger marked the lab as **Solved**.

## Key Findings

- The product category filter was vulnerable to SQL injection.
- The original SQL query returned three columns.
- The second column accepted string data.
- A UNION-based SQL injection attack successfully retrieved the lab-provided string.

## Key Takeaways

- `UNION SELECT` can combine results from an injected query with the original query.
- The number of columns in both queries must match.
- `NULL` values help determine the correct column count.
- Replacing individual `NULL` values with strings helps identify columns that support text data.

## Remediation

- Use parameterized queries and prepared statements.
- Avoid constructing SQL queries through direct user input.
- Apply strict input validation.
- Follow the principle of least privilege for database accounts.
- Handle database errors securely without exposing internal details.

## References

- [PortSwigger – SQL injection UNION attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [PortSwigger – Lab: SQL injection UNION attack, finding a column containing text](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text)
