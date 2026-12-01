# SQL Injection – Querying Database Type and Version on MySQL and Microsoft

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection  
**Difficulty:** Practitioner  
**Database:** MySQL / Microsoft SQL Server  
**Status:** Solved

## 1. Lab Overview

This lab demonstrates how SQL Injection can retrieve database version information.

The application contains a vulnerable product category filter. By using a UNION-based SQL Injection, we can query a built-in database variable and display the version string.

## 2. Key Concepts

| Concept | Simple Explanation |
|---|---|
| DBMS | Software that manages databases. |
| Database Fingerprinting | Identifying the database platform. |
| UNION | Combines results from multiple SELECT queries. |
| @@version | A built-in variable that returns database version information. |
| # | MySQL comment character. |
| NULL | Represents an empty or unknown value. |

## 3. Methodology

### Step 1 – Identify the Injection Point

The vulnerable parameter is `category` in the product filter.

### Step 2 – Determine the Number of Columns

**Payload:**

```sql
'+UNION+SELECT+'abc','def'#
```

**How it works:**

- `UNION` combines query results.
- `SELECT` retrieves the supplied values.
- `'abc'` and `'def'` test two text-compatible columns.
- `#` comments out the remaining SQL query in MySQL.

The appearance of both values confirms that the UNION query is working.

### Step 3 – Retrieve Database Version

**Payload:**

```sql
'+UNION+SELECT+@@version,+NULL#
```

**How it works:**

- `@@version` returns the database version string.
- `NULL` fills the second selected column.
- `#` comments out the remaining query in MySQL.

The application displays the database version in its response.

## 4. Result

The database version string is successfully retrieved.

**Lab Status:** Solved

## 5. Key Takeaways

- Different DBMS platforms use different SQL syntax.
- Database fingerprinting helps identify the backend technology.
- `@@version` can retrieve version information.
- Comment syntax differs between database platforms.

## 6. Remediation

- Use parameterized queries.
- Avoid directly inserting user input into SQL statements.
- Restrict database metadata access.
- Follow secure database configuration practices.

## References

- [PortSwigger – Examining the Database](https://portswigger.net/web-security/sql-injection/examining-the-database)
- [Official Lab](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft)

---

*Part of my Offensive Security Knowledge Base.*
