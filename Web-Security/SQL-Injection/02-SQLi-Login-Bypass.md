# SQL Injection – Login Bypass

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection  
**Difficulty:** Apprentice  
**Status:** Solved

## 1. Lab Overview

This lab demonstrates how SQL Injection can bypass an application's login authentication.

The application uses a SQL query to verify the username and password. By injecting SQL into the username field, we can modify the query and bypass the password verification.

## 2. Key Concepts

| Concept | Simple Explanation |
|---|---|
| Authentication | Verifies the identity of a user. |
| Login Bypass | Accessing an account without valid authentication. |
| SQL Comment | Ignores the remaining part of a SQL query. |
| Username Parameter | Input field used to identify an account. |
| WHERE Clause | Checks whether the login conditions match. |

## 3. Methodology

### Step 1 – Understand the Login Query

The application uses a query similar to:

```sql
SELECT * FROM users
WHERE username = 'USER'
AND password = 'PASSWORD'
```

Both username and password must normally match.

### Step 2 – Inject into the Username Field

**Payload:**

```sql
administrator'--
```

Enter this payload in the username field and submit the login request.

**Password:** Any value.

### Step 3 – Understand the Payload

- `administrator` identifies the target account.
- `'` closes the username string.
- `--` comments out the remaining SQL query.

The resulting query becomes:

```sql
SELECT * FROM users
WHERE username = 'administrator'--'
AND password = 'anything'
```

The password condition is ignored because it is part of the SQL comment.

## 4. Result

The application authenticates the request as the administrator account without verifying the password.

**Lab Status:** Solved

## 5. Key Takeaways

- SQL Injection can affect authentication logic.
- Login forms are important input points to test.
- SQL comments can disable additional query conditions.
- Authentication must be implemented securely.

## 6. Remediation

- Use prepared statements.
- Never construct login queries through string concatenation.
- Implement secure authentication mechanisms.
- Apply proper session management.

## References

- [PortSwigger – Authentication Logic](https://portswigger.net/web-security/sql-injection)
- [Official Lab](https://portswigger.net/web-security/sql-injection/lab-login-bypass)

---

*Part of my Offensive Security Knowledge Base.*
