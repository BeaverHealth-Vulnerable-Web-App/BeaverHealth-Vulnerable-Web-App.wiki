# Guide: SQL Injection (SQLi)

## Overview
This guide outlines how to identify and exploit SQL Injection vulnerabilities in the BeaverHealth Vulnerable Web App (BHVWA). Two pages are affected when the SQL Injection toggle is turned ON:

*     Change Password

*     Patient Info

When this toggle is enabled, the application stops using Laravel's built-in query protection and executes raw, unsanitized SQL, allowing crafted input to manipulate the query structure.

Vulnerability Toggle

    Navigate to the Vulnerability Toggles page.

    Enable the SQL Injection toggle.

    This disables secure query bindings and enables raw SQL execution on vulnerable pages.

Change Password Page

Step 1: Navigate to the Change Password Page

    From the dashboard, click "Change Password".

    You'll see the fields: Username, Current Password, New Password, and Confirm Password.

Step 2: Inject SQL Payload

    In the Username confirmation field, enter: ' OR '1'='1

    Use any dummy string for the current password.

    Enter a new password and confirm it (e.g., newpass123).

Step 3: Submit the Form

    Click the Submit button.

Expected Behavior:

    The form accepts the injected input.

    Even though the current password is incorrect, the password update is accepted.

    This confirms that user verification is bypassed using SQL injection.

Patient Info Page

Step 1: Navigate to Patient Info (SQL still toggled ON)

    From the main dashboard, click "Patient Info".

    You'll see the "Search by Name" field.

Step 2: Inject SQL Payload

    Enter: ' OR '1'='1

    Click the Search button.

Expected Behavior:

    The payload returns all patients in the database.

    This shows the search query is vulnerable to injection.

Summary
By toggling SQL Injection ON, both the Change Password and Patient Info pages become vulnerable:

    Change Password allows logic bypass by skipping the old password check.

    Patient Info leaks data via direct query injection.

Security Takeaways:

    Always use prepared statements.

    Implement query parameterization.

    Sanitize and validate user input.

