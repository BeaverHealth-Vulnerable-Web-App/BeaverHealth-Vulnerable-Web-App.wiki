Guide: SQL Injection (SQLi)
Overview

This guide outlines how to identify and exploit SQL Injection vulnerabilities in the BeaverHealth Vulnerable Web App (BHVWA). Two pages are affected when the SQL Injection toggle is turned ON:

   *  Change Password

   *  Patient Info

When this toggle is enabled, the application stops using Laravel's built-in query protection and executes raw, unsanitized SQL, allowing crafted input to manipulate the query structure.
Vulnerability Toggle

*    Navigate to the Vulnerability Toggles page.

*     Enable the SQL Injection toggle.

*     This disables secure query bindings and enables raw SQL execution on vulnerable pages.

Change Password Page
Step 1: Navigate to the Change Password Page

*     From the dashboard, click Change Password.

*     You'll see the fields: Username, Current Password, New Password, and Confirm Password.

Step 2: Inject SQL Payload

In the Username confirmation field, enter the following:

' OR '1'='1

*     Use any dummy string for the current password, and choose a new password (e.g., newpass123) for the last two fields.

Step 3: Submit the Form

Click the Submit button.
Expected Behavior

*     The form will accept the injected input.

*     Even though the current password was incorrect, the system accepts the update and changes the user’s password.

*     This confirms that user verification is bypassed through SQL injection.


## Patient Info Page

Step 1: Navigate to Patient Info (SQL still toggled ON)
From the main dashboard, select Patient Info from the sidebar.
You’ll see a Search by Name field.

Step 2: Inject SQL Payloads

* Try the following in the Search by Name field:
  ' OR '1'='1

* Then click Search.

### Expected Behavior

*  The payload (' OR '1'='1) returns all patients from the database.

Summary

By toggling SQL Injection ON, both the Change Password and Patient Info pages become vulnerable:

*     Change Password allows logic bypass by skipping the old password check.

*     Patient Info allows injection into the search query, potentially leaking database data or structure.

These vulnerabilities highlight the importance of:

*     Prepared statements

*     Query parameterization

*     Input validation





