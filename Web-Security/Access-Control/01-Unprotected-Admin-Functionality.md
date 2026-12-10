# Lab 01: Unprotected Admin Functionality

- **Platform:** PortSwigger Web Security Academy
- **Category:** Access Control
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective

Access the unprotected admin panel and delete the user `carlos` without requiring admin authentication.

## Exploitation

1. Open the lab website.
2. Navigate to `/robots.txt`.
3. Find the following entry:

```text
Disallow: /administrator-panel
```

4. Replace `/robots.txt` in the URL with `/administrator-panel`.
5. Access the admin panel without authentication.
6. Locate the user `carlos` and delete the account.

## Alternative Discovery Methods

Other ways to discover exposed administrative functionality include:

- **Common admin paths:** Check paths such as `/admin`, `/administrator`, and `/admin-panel`.
- **Website source code:** Inspect HTML and JavaScript for exposed administrative URLs.
- **Directory discovery:** Use authorized content discovery tools to identify hidden directories.
- **Burp Suite:** Inspect website responses and links for references to administrative endpoints.

These are alternative discovery techniques, not confirmed solutions for this specific lab.

## Result

The admin panel was accessible without proper authentication or authorization. Successfully deleted the user `carlos` and solved the lab.

## Key Finding

Sensitive administrative functionality was exposed because the application failed to enforce proper access controls.

## Important Technical Explanation

- `robots.txt` provides instructions for search engine crawlers.
- `Disallow` identifies paths that crawlers should avoid.
- `/administrator-panel` revealed the admin panel location.
- The application failed to verify administrative privileges.
- Hiding an admin URL does not provide security.

## Remediation

- Enforce server-side authentication and authorization.
- Restrict administrative functions to authorized users.
- Implement role-based access control (RBAC).
- Never rely on hidden URLs or `robots.txt` for security.
- Regularly test access controls for unauthorized access.

## Reference

[PortSwigger – Unprotected Admin Functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)
