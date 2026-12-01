# SQL Injection – Querying Database Type and Version on Oracle

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection  
**Difficulty:** Practitioner  
**Database:** Oracle  
**Status:** Solved

## 1. Lab Overview

This lab demonstrates how SQL Injection can be used to identify the database software and retrieve its version information.

The application contains a vulnerable product category filter. A UNION-based SQL Injection allows us to execute an additional SELECT query and display database information.

## 2. Key Concepts

| Concept | Simple Explanation |
|---|---|
| Database Fingerprinting | Identifying the database software being used. |
| DBMS | Software used to store and manage databases. |
| UNION | Combines results from multiple SELECT queries. |
| DUAL | A built-in Oracle table used for SELECT statements. |
| v$version | Oracle system view containing database version information. |
| BANNER | Column containing Oracle version details. |

## 3. Methodology

### Step 1 – Identify the Injection Point

The vulnerable parameter is `category`.

### Step 2 – Determine the Number of Columns

**Payload:**

```sql
'+UNION+SELECT+'abc','def'+FROM+dual--
```

**How it works:**

- `UNION` combines query results.
- `SELECT` retrieves the supplied values.
- `'abc'` and `'def'` test the two text-compatible columns.
- `FROM dual` is required for this Oracle SELECT query.
- `--` comments out the remaining query.

The appearance of both test values confirms that the UNION query is working.

### Step 3 – Retrieve Database Version

**Payload:**

```sql
'+UNION+SELECT+BANNER,+NULL+FROM+v$version--
```

**How it works:**

- `v$version` is an Oracle system view.
- `BANNER` contains version information.
- `NULL` fills the second selected column.
- The response displays the database version string.

## 4. Result

The application returns Oracle database version information.

This confirms that the database is Oracle.

**Lab Status:** Solved

## 5. Key Takeaways

- Database fingerprinting helps identify the underlying DBMS.
- Oracle requires a FROM clause in SELECT statements.
- DUAL is useful for selecting test values.
- Oracle provides version information through `v$version`.

## 6. Remediation

- Use parameterized SQL queries.
- Restrict access to database metadata.
- Avoid exposing database errors and internal information.
- Apply least-privilege database permissions.

## References

- [PortSwigger – Examining the Database](https://portswigger.net/web-security/sql-injection/examining-the-database)
- [Official Lab](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)

---

*Part of my Offensive Security Knowledge Base.*
