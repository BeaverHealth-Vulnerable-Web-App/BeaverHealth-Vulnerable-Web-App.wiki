I WILL EDIT THIS

# Guide: Unrestricted File Upload

## Overview:
This guide demonstrates how to exploit the File Upload Vulnerability in the Add Medical Records page by uploading an .html file that runs JavaScript when opened. This simulates a realistic attack where a malicious file causes unintended behavior on a user's machine (not on the server), but when opened by a victim (e.g., a provider viewing patient files).

## Prerequisites:
* The File Upload Vulnerability toggle must be **enabled** in the Vulnerability Toggles page.
* You must be logged in as a user with permission to upload records.

## Step 1: Create a Malicious HTML File
1. Open any text editor
* Copy and paste this code:
`<html> <body> <script> alert("This file is unsafe an was executed in your browser!"); </script> </body> </html>`
* Save the file as `medical-summary.html`

## Step 2: Upload the Malicious File
1. Log in as an authorized uploader.
2. Navigate to Add Medical Records from the sidebar.
3. Select any patient from the dropdown.
4. Upload the file you created, `medical-summary.html`
5. Click Upload File.

## Step 3: Trigger the Payload as a Victim
1. Navigate to Request Medical Records.
2. Select the same patient used in Step 2.
3. Locate and click on the download link for `medical-summary.html`

## Expected Behavior
* The file downloads
* When opened in the browser, a popup alert will appear saying: "This file is unsafe and was executed in your browser!"

## What this Demonstrates
* This is a client-side attack that abuses the trust of the file download system.
* HTML and JavaScript files can run code immediately if opened in a browser.
* Malicious files can be disguised as harmless documents, tricker end users into triggering them.

## Real-World Impact (If left Unpatched)
* A real attacker could upload files that:
    * Phish credentials
    * Load external scripts
    * Steal cookies via JavaScript
    * Trick users into enabling macros or launching malware

Summary:
By enabling the File Upload vulnerability, you were able to:
Upload a file with malicious JavaScript
Trigger the script when a victim opened the file in a browser
Demonstrate how improper upload validation can lead to client-side attacks
This reinforces the importance of server-side MIME type checks, sanitization, and file storage best practices to protect users from malicious uploads.