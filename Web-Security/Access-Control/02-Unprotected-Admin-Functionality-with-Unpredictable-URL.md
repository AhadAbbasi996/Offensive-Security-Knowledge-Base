# Lab: Unprotected Admin Functionality with Unpredictable URL

- **Platform:** PortSwigger Web Security Academy
- **Category:** Access Control
- **Difficulty:** Apprentice
- **Status:** Solved

## Objective

Discover the unpredictable admin panel URL disclosed in the application's JavaScript and use it to delete the user `carlos`.

## Exploitation

1. Open the lab website.
2. View the homepage source using browser Developer Tools or Burp Suite.
3. Search for JavaScript code related to the admin panel.
4. Identify the following code:

```javascript
var isAdmin = false;

if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-bmpovs');
    adminPanelTag.innerText = 'Admin panel';
}
```

5. Notice that the JavaScript reveals the hidden admin panel URL:

```text
/admin-bmpovs
```

6. Navigate to `/admin-bmpovs` directly.
7. Access the admin panel and delete the user `carlos`.

## Alternative Discovery Methods

Other techniques to discover hidden administrative URLs include:

- **HTML Source Inspection:** Search page source for hidden links and administrative paths.
- **JavaScript Analysis:** Inspect linked JavaScript files for exposed admin endpoints.
- **Burp Suite:** Review HTTP responses and application resources for administrative URL references.
- **Directory Discovery:** Use authorized content discovery tools to identify exposed directories.

These are alternative discovery techniques, not confirmed solutions for this specific lab.

## Result

The admin panel URL was discovered in the application's JavaScript source code. Accessed the panel directly and successfully deleted the user `carlos`.

## Key Finding

An unpredictable URL does not provide security if its location is exposed in client-side JavaScript. The application also failed to enforce proper authorization.

## Important Technical Explanation

- `isAdmin = false` controls whether the admin link is displayed.
- `setAttribute('href', '/admin-bmpovs')` specifies the hidden admin panel URL.
- Client-side JavaScript is visible to website visitors.
- Hiding an admin link does not prevent direct access to its URL.
- Server-side authorization must be enforced for every administrative request.

## Remediation

- Enforce server-side authentication and authorization.
- Restrict admin functionality to authorized users.
- Never rely on hidden or unpredictable URLs for security.
- Avoid exposing unnecessary administrative endpoints in client-side code.
- Implement role-based access control (RBAC).

## Reference

[PortSwigger – Unprotected Admin Functionality with Unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)
