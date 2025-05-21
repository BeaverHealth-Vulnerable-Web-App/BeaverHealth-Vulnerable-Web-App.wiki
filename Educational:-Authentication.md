
# Table of Contents

1.  [What is Authentication?](#org02e2bf4)
2.  [Common Session and Identity Management Mechanisms](#org564bb54)
    1.  [Session Cookies](#org0bb7ab9)
    2.  [JSON Web Tokens (JWTs)](#orged19728)
    3.  [OAuth 2.0](#org921923b)
3.  [Why Authentication Matters](#org0b33868)
4.  [Common Authentication Vulnerabilities](#org175f367)
5.  [Mitigation and Best Practices](#org1932648)
6.  [Authentication in BeaverHealth](#org6659ad7)
    1.  [Session Management](#org50c0158)
    2.  [Rate Limiting and Brute Force Protection](#org53e1d10)
    3.  [Authentication in Context](#org68190b3)
7.  [Examples of Good and Bad Practice](#orge019c1a)
    1.  [Bad Practice](#orga3838f2)
        1.  [Sending Plaintext Passwords](#orgf21c0ee)
        2.  [Weak Session Handling](#org50b22b7)
        3.  [Insecure Password Storage](#org500d318)
        4.  [Verbose Error Messages](#orgaa9b0c9)
    2.  [Good Practice](#org95e3c33)
        1.  [Password Hashing and Verification](#org03e38f5)
        2.  [Regenerating Sessions After Login](#orgf4d6419)
        3.  [Session Invalidation on Logout](#org3fb598d)
        4.  [Generic Authentication Error Messages](#org2b0cc0a)
        5.  [Rate Limiting Authentication Attempts](#org64bfc6d)
8.  [Additional Resources](#org5d7607a)



<a id="org02e2bf4"></a>

# What is Authentication?

Authentication is the process of verifying that a user is who they claim to be. Commonly, this involves presenting a
username and password combination. The goal of authentication is to ensure that access to protected resources is granted
only after the user&rsquo;s identity has been confirmed.

In a web application, authentication governs access to user-specific data and functionality. It is the gateway to enforcing
authorization policies and maintaining secure user sessions. Weak or misconfigured authentication is often the first target
of attackers and can lead to complete system compromise.


<a id="org564bb54"></a>

# Common Session and Identity Management Mechanisms

Once a user is authenticated, the application needs a way to remember that identity across requests. Some common
mechanisms are described in this section.


<a id="org0bb7ab9"></a>

## Session Cookies

Traditional web applications often use server-side sessions. A session ID is generated and stored on the server, and a
reference to that session (usually a random token) is stored in a secure, HTTP-only cookie. This approach is simple and
secure.


<a id="orged19728"></a>

## JSON Web Tokens (JWTs)

A JWT is a compact, self-contained token that includes user identity and claims. It is cryptographically signed and
often used in stateless APIs. Since all of the data is in the token itself, there is no server-side session store.
Drawbacks include larger token size, difficulty with revocation, and risk if tokens are leaked.


<a id="org921923b"></a>

## OAuth 2.0

OAuth is a framework for delegated authorization, often confused with authentication. A user logs in to a third-party
provider (like Google or Microsoft), and the provider issues access tokens that the application uses to act on the
user&rsquo;s behalf. OAuth is foundational to federated login systems (systems that allow users to log into one application
using credentials from another trusted system).


<a id="org0b33868"></a>

# Why Authentication Matters

Authentication vulnerabilities can result in:

-   Unauthorized access to user accounts
-   Exposure of sensitive data
-   Privilege escalation
-   Account takeover
-   Compromise of application integrity


<a id="org175f367"></a>

# Common Authentication Vulnerabilities

-   **Brute Force Attacks**
    <p>Automated guessing of credentials using common passwords or dictionary lists.</p>
-   **Credential Stuffing**
    <p>Reusing username/password pairs from breached databases across other sites.</p>
-   **Session Fixation**
    <p>Attacker sets or reuses a known session ID before login, then hijacks it afterward.</p>
-   **Insecure Password Storage**
    <p>Storing plaintext or weakly hashed passwords in the database.</p>
-   **Information Leakage via Error Messages**
    <p>Detailed login error messages can reveal whether a username is valid, assisting brute force attacks.</p>


<a id="org1932648"></a>

# Mitigation and Best Practices

-   **Enforce strong password policies**
    <p>Require minimum length, complexity, and prohibit common or compromised passwords.</p>
-   **Use strong, slow hashing algorithms**
    <p>Store passwords using bcrypt, Argon2, or another adaptive hashing function.</p>
-   **Implement login throttling**
    <p>Rate limit failed login attempts or temporarily lock accounts. Avoid making this exploitable as a denial-of-service vector.</p>
-   **Regenerate session IDs after login**
    <p>Prevent session fixation by creating a fresh session after successful authentication.</p>
-   **Invalidate sessions on logout**
    <p>Destroy all session data and regenerate CSRF tokens when the user logs out.</p>
-   **Avoid leaking information in error responses**
    <p>Use consistent, generic messages like &ldquo;Invalid credentials&rdquo; to prevent username enumeration.</p>
-   **Always use HTTPS**
    <p>Ensure all authenticated session data is encrypted in transit.</p>
-   **Never deploy with default credentials**
    <p>Especially for administrative accounts. Always rotate and secure credentials before launch.</p>
-   **Harden registration, password reset, and login endpoints against user enumeration**
    <p>Don&rsquo;t reveal whether a given username or email exists in the system through response messages or timing.</p>
-   **Use server-managed, random session identifiers**
    <p>Session tokens should be long, unpredictable, stored in secure HTTP-only cookies, and never included in URLs. Always generate a new session ID on login.</p>


<a id="org6659ad7"></a>

# Authentication in BeaverHealth

BeaverHealth uses Laravel Breeze as the foundation for its authentication system, with minor changes (e.g., logging in
with usernames instead of email addresses). While authentication is not one of the vulnerable features in the app, it is
implemented with common security best practices.


<a id="org50c0158"></a>

## Session Management

BeaverHealth uses traditional server-side sessions to maintain authenticated state. After a user logs in, Laravel stores
session data on the server and issues a random session identifier to the client via a secure cookie. The cookie is
automatically included in subsequent requests, allowing the server to associate the request with the correct authenticated
user.

After a successful login, BeaverHealth regenerates the session:

```php
$request->session()->regenerate();
```

When logging out, the session is invalidated and the CSRF token is regenerated:

```php
$request->session()->invalidate();
$request->session()->regenerateToken();
```

This prevents fixation and ensures that old sessions cannot be reused.


<a id="org53e1d10"></a>

## Rate Limiting and Brute Force Protection

BeaverHealth protects against brute force login attempts using Laravel&rsquo;s built-in rate limiter. Each login attempt is keyed by the combination of username and client IP:

```php
protected function throttleKey(): string {
    return Str::lower($this->string('username') . '|' . $this->ip());
}
```

If the user exceeds the allowed number of attempts, a lockout event is triggered and a warning is logged:

```php
if (RateLimiter::tooManyAttempts($this->throttleKey(), 5)) {
    event(new Lockout($this));
    throw ValidationException::withMessages([...]);
}
```

<a id="org68190b3"></a>

## Authentication in Context

It&rsquo;s important to note that BeaverHealth is primarily designed to be run locally for educational purposes. It is
intended to help users learn about common web application vulnerabilities in a controlled environment. In most cases,
testing, exploration, and interaction with the app occurs on a local machine, where authentication is a low-risk
feature.

However, the app is briefly deployed to a public environment at the end of the project for demonstration purposes. In
the public demo, account registration is disabled to prevent unauthorized access to deliberately vulnerable features.
Only pre-created user accounts are allowed, and credentials are distributed manually.

Because BeaverHealth is not intended for production use, the authentication system is not a focal point of the app&rsquo;s
security model. It uses standard practices provided by Laravel Breeze with minimal modifications, and while it aims to
follow current best-practices, its thread model assumes a local, low-risk deployment context. In real-world applications
or persistent public deployments, stronger controls (e.g., multi-factor authentication, hardened recovery mechanisms)
would be necessary.


<a id="orge019c1a"></a>

# Examples of Good and Bad Practice

These examples demonstrate common mistakes in authentication implementations, as well as more secure alternatives.


<a id="orga3838f2"></a>

## Bad Practice


<a id="orgf21c0ee"></a>

### Sending Plaintext Passwords

```php
$password = $_POST['password'];
file_put_contents('log.txt', "User password: $password");
```

Storing or logging plaintext passwords is extremely dangerous. If logs are ever exposed or leaked, user accounts are
compromised. Passwords should never be stored or transmitted in plaintext.


<a id="org50b22b7"></a>

### Weak Session Handling

```php
session_start();
$_SESSION['user_id'] = $user->id;
```

This creates a session but does not regenerate the session ID after login. If an attacker sets or guesses the session
ID before login, they can hijack the session after authentication.


<a id="org500d318"></a>

### Insecure Password Storage

```php
$hash = sha1($password);
```

Hashing passwords with insecure or fast algorithms like SHA-1 or MD5 is inadequate. These algorithms are designed for
speed, which makes brute force attacks much more practical.


<a id="orgaa9b0c9"></a>

### Verbose Error Messages

```php
if (!$userExists) {
    echo "No account found with that username.";
} elseif (!$passwordMatches) {
    echo "Incorrect password.";
}
```

These messages confirm the existence of a specific username, allowing attackers to enumerate valid accounts. Error
messages should be uniform to avoid leaking information.


<a id="org95e3c33"></a>

## Good Practice


<a id="org03e38f5"></a>

### Password Hashing and Verification

```php
$hash = password_hash($password, PASSWORD_DEFAULT);

if (!password_verify($plaintextPassword, $hash)) {
    // Invalid login
}
```

Use secure functions for password storage and checking. These will vary depending on language and framework, so always
use the officially recommended methods.


<a id="orgf4d6419"></a>

### Regenerating Sessions After Login

```php
session_regenerate_id(true);
$_SESSION['user_id'] = $userId;
```

A new session ID should always be issued after login to prevent session fixation attacks.


<a id="org3fb598d"></a>

### Session Invalidation on Logout

```php
session_unset();
session_destroy();
```

Clear session data and destroy the session on logout to prevent reuse of stale session IDs.


<a id="org2b0cc0a"></a>

### Generic Authentication Error Messages

```php
if (!$validLogin) {
    echo "Invalid credentials.";
}
```

Avoid revealing whether the username or password was incorrect. This prevents attackers from confirming valid accounts.


<a id="org64bfc6d"></a>

### Rate Limiting Authentication Attempts

```php
$key = $_SERVER['REMOTE_ADDR'] . ':' . $_POST['username'];
$attempts = get_login_attempts($key);

if ($attempts >= 5) {
    echo "Too many attempts. Please try again later.";
    exit;
}

if (!valid_credentials($_POST['username'], $_POST['password'])) {
    increment_login_attempts($key);
    echo "Invalid credentials.";
    exit;
}

reset_login_attempts($key);
// continue with login
```

Rate limiting helps defend against brute force and credential stuffing attacks by limiting how many login attempts a user
(or IP address) can make within a short time window. This basic example tracks login attempts per user/IP and blocks further
attempts after a threshold is reached.


<a id="org5d7607a"></a>

# Additional Resources

- [OWASP - Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP - Identification and Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)

