# Lab: User Role Can Be Modified in User Profile

- **Platform:** PortSwigger Web Security Academy
- **Category:** Access Control
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective

Modify the user role to administrator, access `/admin`, and delete the user `carlos`.

## Exploitation

1. Log in using the provided credentials:
   - **Username:** `wiener`
   - **Password:** `peter`

2. Navigate to your account page and use the email update feature.

3. Intercept the email update request using Burp Suite and send it to **Repeater**.

4. Modify the JSON request body by adding `"roleid": 2`.

### Modified Request

```http
Priority: u=1, i

{"email":"John@gmail.com","roleid":2}
```

5. Resend the request and check the response.

### Server Response

```json
{
  "username": "wiener",
  "email": "John@gmail.com",
  "apikey": "yAbs4tcqIuIKD0XaSSvVUCCZ07Iv4bFG",
  "roleid": 2
}
```

6. The response confirms that the user's `roleid` has successfully changed to `2`.

7. Navigate to `/admin` and access the admin panel.

8. Locate the user `carlos` and delete the account.

## Result

Successfully escalated privileges from a regular user to an administrator, accessed `/admin`, and deleted the user `carlos`.

## Key Finding

The application allowed users to modify their own `roleid` through the profile update request, resulting in **Privilege Escalation through Mass Assignment**.

## Remediation

- Restrict users from modifying sensitive fields such as `roleid`.
- Implement server-side authorization checks.
- Use an allowlist for permitted profile update parameters.
- Only allow authorized administrators to change user roles.

## Reference

[PortSwigger – User Role Can Be Modified in User Profile](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile)
