# SQL injection UNION attack, retrieving multiple values in a single column

## Lab Overview

- **Lab:** SQL injection UNION attack, retrieving multiple values in a single column
- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection – UNION Attacks
- **Difficulty:** Practitioner
- **Status:** Solved

## Objective

The objective was to exploit a SQL injection vulnerability in the product category filter and retrieve multiple values from the `users` table by combining usernames and passwords into a single column using SQL concatenation.

## Methodology & Exploitation

### Step 1: Intercept the Request

Opened the lab, selected a product category, and intercepted the HTTP request using Burp Suite.

Forwarded the request to Burp Repeater to test the category parameter for SQL injection.

### Step 2: Determine the Number of Columns

Used a UNION SELECT statement to determine the number of columns returned by the original SQL query and identify the column compatible with string data.

**Payload:**

```sql
'+UNION+SELECT+NULL,'abc'--
```

**Result:**

The application successfully processed the payload, confirming that the original query returned two columns, with only the second column accepting string data.

### Step 3: Retrieve Multiple Values in a Single Column

Since only one column was compatible with text data, used the SQL concatenation operator (`||`) to combine the username and password into a single result.

**Payload:**

```sql
'+UNION+SELECT+NULL,username||'~'||password+FROM+users--
```

**Result:**

The application returned usernames and passwords combined into a single column, separated by the `~` delimiter.

### Step 4: Identify Retrieved Credentials

The application's response revealed the following credentials:

| Username | Password |
|---|---|
| administrator | `9kxdv8ezr1ggzftxepth` |

This confirmed that multiple database values could be retrieved through a single text-compatible column.

### Step 5: Lab Completion

After successfully retrieving the administrator credentials, PortSwigger Web Security Academy marked the lab as **Solved**.

## Key Findings

- The product category filter was vulnerable to SQL injection.
- The original query returned two columns.
- Only the second column was compatible with string data.
- SQL concatenation allowed multiple values to be combined into one column.
- Administrator credentials were successfully retrieved from the `users` table.

## Key Takeaways

- UNION-based SQL injection requires matching the original query's column count.
- Not every returned column necessarily supports string data.
- SQL concatenation operators can combine multiple database values into a single result.
- Delimiters such as `~` make concatenated values easier to distinguish.
- A single text-compatible column can be sufficient to extract multiple pieces of information.

## Remediation

- Use parameterized queries and prepared statements.
- Avoid constructing SQL queries through direct user input.
- Apply strict input validation.
- Restrict database permissions using the principle of least privilege.
- Prevent sensitive database information from being exposed in application responses.
- Implement secure database error handling.

## References

- [PortSwigger – SQL injection UNION attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [PortSwigger – Lab: SQL injection UNION attack, retrieving multiple values in a single column](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column)
