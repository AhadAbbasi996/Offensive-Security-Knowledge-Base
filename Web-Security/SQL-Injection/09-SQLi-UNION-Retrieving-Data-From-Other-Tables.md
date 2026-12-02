# SQL injection UNION attack, retrieving data from other tables

## Lab Overview

- **Lab:** SQL injection UNION attack, retrieving data from other tables
- **Platform:** PortSwigger Web Security Academy
- **Category:** SQL Injection – UNION Attacks
- **Difficulty:** Practitioner
- **Status:** Solved

## Objective

The objective was to exploit a SQL injection vulnerability in the product category filter and retrieve sensitive information from another database table using a UNION-based SQL injection attack.

## Methodology & Exploitation

### Step 1: Intercept the Request

Opened the lab, selected a product category, and intercepted the HTTP request using Burp Suite.

Forwarded the request to Burp Repeater to test the category parameter for SQL injection.

### Step 2: Determine the Number of Columns

Tested the original SQL query using a UNION SELECT statement to identify the number of returned columns.

**Payload:**

```sql
'+UNION+SELECT+'abc','def'--
```

**Result:**

The application successfully processed the injected query, confirming that the original query returned two columns and both columns accepted string data.

### Step 3: Retrieve Data from the Users Table

Once the column count and text-compatible columns were confirmed, used the following payload to retrieve usernames and passwords from the `users` table.

**Payload:**

```sql
'+UNION+SELECT+username,+password+FROM+users--
```

**Result:**

The application returned data from the users table, exposing usernames and their corresponding passwords in the HTTP response.

### Step 4: Identify Retrieved Credentials

The response contained the following credentials:

| Username | Password |
|---|---|
| administrator | `ccnxwa2jte4eztxpyf1b` |

This confirmed that the injected UNION query successfully retrieved sensitive information from another database table.

### Step 5: Lab Completion

After successfully retrieving the credentials, PortSwigger Web Security Academy marked the lab as **Solved**.

## Key Findings

- The product category filter was vulnerable to SQL injection.
- The original SQL query returned two columns.
- Both columns were compatible with string data.
- A UNION-based SQL injection attack successfully accessed the `users` table.
- Usernames and passwords were exposed through the application's response.

## Key Takeaways

- UNION-based SQL injection can retrieve data from other database tables.
- The injected query must return the same number of columns as the original query.
- Column data types must be compatible.
- Database schema knowledge helps identify tables and columns containing sensitive information.
- Improperly handled user input can expose confidential database records.

## Remediation

- Use parameterized queries and prepared statements.
- Never construct SQL queries through direct user input.
- Apply strict input validation.
- Restrict database account privileges using the principle of least privilege.
- Avoid exposing sensitive database information in application responses.
- Implement secure error handling and database access controls.

## References

- [PortSwigger – SQL injection UNION attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [PortSwigger – Lab: SQL injection UNION attack, retrieving data from other tables](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)
