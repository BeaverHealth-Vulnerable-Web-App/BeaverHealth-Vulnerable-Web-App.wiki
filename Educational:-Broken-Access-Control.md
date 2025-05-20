# Table of Contents

1.  [What is Access Control?](#org7c08a0a)
2.  [Types of Access Control Systems](#orgbd21219)
    1.  [Role-Based Access Control (RBAC)](#orgb15357e)
    2.  [Attribute-Based Access Control (ABAC)](#org8c3b8b3)
    3.  [Relationship-Based Access Control (ReBAC)](#org5d840f3)
    4.  [Policy-Based Access Control (PBAC)](#org5578f8d)
3.  [What is Broken Access Control?](#org614851e)
4.  [Why it Matters](#orgb14fbac)
5.  [Mitigation and Best Practices](#org6f1d1fd)
6.  [Broken Access Control in BeaverHealth](#orgcd06d43)
    1.  [BAC Exploitation in BeaverHealth](#org8990d01)
        1.  [Force Browsing to Protected Pages](#orgec6021e)
        2.  [Privilege Escalation via the Admin Page](#org22613f1)
        3.  [User Interface Hiding is Not Security](#org8e4456c)
        4.  [Combining with Other Vulnerabilities](#org2477933)
7.  [Examples of Good and Bad Practice](#org24385c8)
    1.  [Bad Practice](#org5ddb2a8)
        1.  [PHP: Missing Server-Side Check](#org2efea43)
        2.  [Node.js (Express): Trusting Client-Provided Role](#org786e87f)
        3.  [Python (Flask): Insecure Direct Object Reference (IDOR)](#org64e7357)
    2.  [Good Practice](#org0e67c03)
        1.  [PHP: Role Check on Server Side](#org2a9285a)
        2.  [Node.js (Express): Middleware-Based Role Enforcement](#org4141287)
        3.  [Python (Flask): Resource Ownership Enforcement](#org6d5393e)
8.  [Additional Resources](#orgc5da7b7)



<a id="org7c08a0a"></a>

# What is Access Control?

Access control is the set of mechanisms and policies that determine what actions users are allowed to perform within a
system. It enforces restrictions based on who the user is (identity), what roles or attributes they have
(authorization), and the context of the request. Access control ensures that users can only access resources and perform
operations that they are explicitly permitted to. In a web application, access control typically governs things like
which pages a user can view, what data they can read or modify, and which administrative functions they can perform.
Proper access control is essential for preserving confidentiality, integrity, and availability, and is a foundational
aspect of secure application design.


<a id="orgbd21219"></a>

# Types of Access Control Systems


<a id="orgb15357e"></a>

## Role-Based Access Control (RBAC)

RBAC assigns permissions to roles rather than individuals. Users are granted roles, and roles determine what actions
they can perform. This makes access control easier to manage and audit, especially in applications with well-defined
user types (e.g., admin, editor, viewer). However, it can become rigid or overly permissive if roles are not carefully
designed.


<a id="org8c3b8b3"></a>

## Attribute-Based Access Control (ABAC)

ABAC uses attributes of the user, resource, and environment to make access decisions. For example, access might be allowed
only if the user&rsquo;s department is &ldquo;HR&rdquo; and the resource classification is &ldquo;internal.&rdquo; ABAC is very flexible and expressive,
but more complex to implement and test.


<a id="org5d840f3"></a>

## Relationship-Based Access Control (ReBAC)

ReBAC bases access on the relationships between users and resources. A common pattern is allowing users to access only
data they &ldquo;own&rdquo; or resources shared with them. This model is well-suited for collaborative applications and systems where
permissions depend on user-to-user or user-to-object connections.


<a id="org5578f8d"></a>

## Policy-Based Access Control (PBAC)

PBAC uses centrally managed policies to define access rules based on user roles, attributes, and other conditions. Instead
of writing access checks directly in application code, developers define policies like &ldquo;managers can approve expenses over
$1,000&rdquo; or &ldquo;users can view projects in their own organization.&rdquo; These policies are evaluated by a policy engine, often
outside the main application. PBAC makes it easier to manage complex and evolving rules, especially in distributed systems
or microservice-based systems where access control must be consistent across services.


<a id="org614851e"></a>

# What is Broken Access Control?

Broken Access Control (BAC) occurs when an application fails to properly restrict what authenticated users are allowed
to do. When access control is not correctly enforced, users can act outside of their intended permissions. This could
allow unintended users to view or modify data, perform unauthorized actions, or escalate privileges.


<a id="orgb14fbac"></a>

# Why it Matters

BAC vulnerabilities can lead to serious consequences, including:

-   Unauthorized access to sensitive data (e.g., personal information, financial records)
-   Privilege escalation (e.g., a regular user becoming an admin)
-   System compromise (e.g., executing unauthorized code)

According to the OWASP Top 10 (2021), Broken Access Control moved to the #1 spot due to its high frequency and severity.
It accounted for over 318,000 occurrences in the OWASP dataset.

Common types of BAC include:

-   Force browsing to privileged pages as a standard user, or to authenticated pages as an unauthenticated user
-   Insecure direct object reference (IDOR), which could allow for viewing or editing someone else&rsquo;s account by providing its unique identifier
-   Not adhering to the principles of least privilege or deny by default
-   Bypassing access controls by modifying API requests, HTML pages, application state, or URL tampering
-   Privilege escalation
-   Metadata manipulation (e.g., manipulating access control tokens or cookies)


<a id="org6f1d1fd"></a>

# Mitigation and Best Practices

OWASP recommends the following mitigation strategies:

-   Use server-side code for enforcing access. Keep access control logic out of the front-end.
-   Implement access control mechanisms once and re-use them throughout the application.
-   Log access control failures and alert admins when repeated failures occur.
-   Rate limit API and controller access to mitigate automated attacks.
-   Invalidate session identifiers on the server after logout.
-   Do not allow directory listing on the web server, and make sure metadata and backup files are not present on the web root.


<a id="orgcd06d43"></a>

# Broken Access Control in BeaverHealth

BeaverHealth implements role-based access control (RBAC). Each user is assigned roles like `is_admin`, `load_records`, or
`view_patient_info`, and access to various pages depends on these roles. When BAC is enabled via the app&rsquo;s vulnerability
toggles, access checks are bypassed.

Access control in BeaverHealth is primarily enforced through middleware, specifically the `CheckPermissionMiddleware`
class. This middleware maps named routes to required roles using a centralized `ROUTE_PERMISSION_MAP`. When a user
attempts to access a protected route, the middleware checks whether the user has the corresponding role. If the user
does not have the required role, and the BAC vulnerability is disabled, the user is redirected to the dashboard.

Simplified example from `CheckPermissionMiddleware`:

```php
private const ROUTE_PERMISSION_MAP = [
    'admin'           => 'is_admin',
    'records.request' => 'request_records',
    'records.add'     => 'load_records',
    'patients.index'  => 'view_patient_info',
    'patients.info'   => 'view_patient_info',
];

$isProtectedRoute = array_key_exists($routeName, self::ROUTE_PERMISSION_MAP);
 
if (!$user->bac_on && $isProtectedRoute) {
    $requiredPermission = self::ROUTE_PERMISSION_MAP[$routeName];
    if (!$user->{$requiredPermission}) {
        return redirect()->route('dashboard');
    }
}
```

<a id="org8990d01"></a>

## BAC Exploitation in BeaverHealth

As mentioned above, BeaverHealth simulates broken access control by disabling role checks on the backend when BAC is
enabled via the application&rsquo;s vulnerability toggles. This allows users to perform actions or view pages they normally
wouldn&rsquo;t be able to access. The following examples illustrate how disabling access control introduces vulnerabilities.


<a id="orgec6021e"></a>

### Force Browsing to Protected Pages

When the BAC vulnerability is enabled, users can manually navigate to routes like `/records/add` or `/patients` even if
they don&rsquo;t have the appropriate roles (e.g., `load_records` or `view_patient_info`). These pages are normally protected
by server-side access checks (via the `CheckPermissionMiddleware` discussed above). With BAC enabled, those checks are
skipped, and users can access restricted functionality by manipulating the URL.


<a id="org22613f1"></a>

### Privilege Escalation via the Admin Page

Another example is the Admin page at `/admin`, which allows modifying user roles. Normally, only users with the `is_admin`
role can access this page and make changes. However, with BAC enabled, any authenticated user can visit the page and
escalate their own privileges by assigning themselves new roles. This would be a critical issue in a real application,
as it gives attackers the ability to access every feature and potentially compromise the system.


<a id="org8e4456c"></a>

### User Interface Hiding is Not Security

The application&rsquo;s sidebar only displays links to pages that the current user has permission to access. While this
provides a cleaner UI, it is not a valid security mechanism. If backend access control is disabled, the user can still
access the hidden pages by navigating to the URLs directly. This demonstrates the common mistake of relying on
client-side controls to enforce access restrictions.


<a id="org2477933"></a>

### Combining with Other Vulnerabilities

Broken access control can amplify the impact of other vulnerabilities in the application. For instance, if a user can
gain unauthorized access to the Request Records page, they could exploit the command injection vulnerability found
there. Without proper access control, an attacker could use this to execute arbitrary commands on the server, even
without the `request_records` role.


<a id="org24385c8"></a>

# Examples of Good and Bad Practice

These examples illustrate insecure and secure access control implementations across different languages and frameworks.


<a id="org5ddb2a8"></a>

## Bad Practice


<a id="org2efea43"></a>

### PHP: Missing Server-Side Check

```php
$userId = $_GET['id'];
echo file_get_contents("/records/$userId.txt");
```

No permission check; any user can access any file if they guess an ID.


<a id="org786e87f"></a>

### Node.js (Express): Trusting Client-Provided Role

```javascript
app.get('/admin', (req, res) => {
    if (req.query.role === 'admin') {
        res.send('Welcome, admin');
    } else {
        res.status(403).send('Forbidden');
    }
});
```

Relies on user input for authorization, which is easily spoofed.


<a id="org64e7357"></a>

### Python (Flask): Insecure Direct Object Reference (IDOR)

```python
@app.route('/invoice/<int:id>')
def view_invoice(id):
    return send_file(f"/invoices/{id}.pdf")
```

No check to ensure the invoice belongs to the current user.


<a id="org0e67c03"></a>

## Good Practice


<a id="org2a9285a"></a>

### PHP: Role Check on Server Side

```php
if (!$currentUser->hasRole('admin')) {
    http_response_code(403);
    exit('Access Denied');
}
```

Authorization enforced server-side using a verified user session.


<a id="org4141287"></a>

### Node.js (Express): Middleware-Based Role Enforcement

```javascript
function requireAdmin(req, res, next) {
    if (req.user?.role === 'admin') return next();
    return res.status(403).send('Forbidden');
}
    
app.get('/admin', requireAdmin, (req, res) => {
    res.send('Admin dashboard');
});
```

Authorization logic centralized and tied to the authenticated session.


<a id="org6d5393e"></a>

### Python (Flask): Resource Ownership Enforcement

```python
@app.route('/invoice/<int:id>')
@login_required
def view_invoice(id):
    invoice = Invoice.query.get_or_404(id)
    if invoice.owner_id != current_user.id:
        abort(403)
    return send_file(invoice.path)
```

Ensures users can only access their own resources.


<a id="orgc5da7b7"></a>

# Additional Resources

- [OWASP - Access Control](https://owasp.org/www-community/Access_Control)
- [OWASP - Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [Access Restricted: A Study of Broken Access Control Vulnerabilities](https://ojs.bonviewpress.com/index.php/AAES/article/view/4016)
- [4GeeksAcademy - Broken Access Control](https://github.com/4GeeksAcademy/cybersecurity-syllabus/blob/main/07-pentesting-red-team/broken-access-control.md)