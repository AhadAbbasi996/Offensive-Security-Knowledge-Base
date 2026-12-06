# Lab: User Role Controlled by Request Parameter

- **Platform:** PortSwigger Web Security Academy
- **Category:** Access Control
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective
Access the admin panel and delete the user `carlos`.

## Exploitation

1. Browse to `/admin` and observe that access is denied.
2. Log in using the credentials `wiener:peter`.
3. Intercept the login response in Burp Suite.
4. Locate the cookie:
   ```http
   Set-Cookie: Admin=false
   ```
5. Modify the cookie value:
   ```http
   Set-Cookie: Admin=true
   ```
6. Forward the modified response.
7. Browse to `/admin` and access the admin panel.
8. Delete the user `carlos`.

## Alternative Payloads

The same cookie manipulation can be performed by changing the `Admin` cookie in a subsequent request:

```http
Cookie: Admin=true
```

This is an alternative way to apply the same modification, not a different exploit.

## Result

Successfully accessed the admin panel and deleted the user `carlos`.

## Key Finding

The application trusted a client-controlled cookie to determine administrator privileges. Changing `Admin=false` to `Admin=true` granted unauthorized administrative access.

## Important Technical Explanation

Cookies are controlled by the client and can be modified using browser developer tools or Burp Suite. Sensitive roles and permissions must never be determined solely by trusting client-side values.

## Remediation

- Enforce role-based access control on the server.
- Verify user permissions on every protected request.
- Never trust client-controlled cookies for authorization.
- Use secure server-side session management.

## Reference

[PortSwigger - User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)
