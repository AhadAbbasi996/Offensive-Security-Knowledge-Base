# SQL Injection – Retrieving Hidden Data

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection  
**Difficulty:** Apprentice  
**Status:** Solved

## 1. Lab Overview

This lab demonstrates how SQL Injection can bypass application filters and reveal products that are normally hidden from users.

The application displays products based on their category and release status. By manipulating the SQL query, we can retrieve unreleased products.

## 2. Key Concepts

| Concept | Simple Explanation |
|---|---|
| SQL Injection | Injecting SQL commands through user input. |
| WHERE Clause | Filters records based on specified conditions. |
| OR Operator | Returns TRUE if at least one condition is TRUE. |
| SQL Comment | Ignores the remaining part of a SQL query. |
| Boolean Condition | An expression that evaluates to TRUE or FALSE. |

## 3. Methodology

### Step 1 – Identify the Injection Point

The vulnerable parameter is `category` in the product filter.

The application uses a query similar to:

```sql
SELECT * FROM products
WHERE category = 'Gifts' AND released = 1
```

### Step 2 – Bypass the Filter

**Payload:**

```sql
'+OR+1=1--
```

**How it works:**

- `'` closes the original string.
- `OR` introduces another condition.
- `1=1` is always TRUE.
- `--` comments out the remaining query.

The modified query becomes:

```sql
SELECT * FROM products
WHERE category = '' OR 1=1--' AND released = 1
```

Because `1=1` is always TRUE, the application returns additional products, including unreleased products.

## 4. Result

The application displays hidden/unreleased products.

**Lab Status:** Solved

## 5. Key Takeaways

- User-controlled input can affect SQL query logic.
- The WHERE clause controls which records are returned.
- Always-true conditions can bypass filtering.
- SQL comments can remove restrictions from the original query.

## 6. Remediation

- Use parameterized queries.
- Never concatenate untrusted input into SQL statements.
- Apply proper input handling.
- Enforce access controls on sensitive records.

## References

- [PortSwigger – SQL Injection](https://portswigger.net/web-security/sql-injection)
- [Official Lab](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)

---

*Part of my Offensive Security Knowledge Base.*
