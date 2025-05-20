I WILL EDIT THIS

Educational: Unrestricted File Upload

Table of Contents
What is File Upload Functionality?
Why it Matters
Risks of Unrestricted File Upload
Mitigation and Best Practices
File Upload Vulnerability in BeaverHealth
File Upload Exploitation in BeaverHealth
Uploading a Malicious File
Triggering Execution on the Client Side
Why Download ≠ Safe
Examples of Good and Bad Practice
Bad Practice
Good Practice
Additional Resources




What is File Upload Functionality?

File upload functionality allows users to submit files to a web application, which are then stored on the server or linked to user accounts. In web systems, this is commonly used for profile pictures, documents, or data imports. In healthcare platforms like BeaverHealth, it's used for uploading medical records.

When implemented securely, file uploads enable productive features. When insecure, they expose the system to a wide range of client- and server-side attacks.

Why it Matters

Uploading files sounds benign, but it's a high-risk area if not properly controlled. Attackers can use file upload points to:
Execute scripts on client machines (e.g., with HTML/JavaScript)
Spread malware by disguising it as legitimate content
Store malicious payloads for future use
Launch phishing campaigns inside a trusted app

These risks are amplified by the trust users place in internal content. Users are more likely to open files if they come from a hospital system than an unknown source.

Risks of Unrestricted File Upload

Unrestricted file upload vulnerabilities occur when applications fail to validate:
The file's content-type (MIME type)
The file extension
The contents of the file
The storage location or accessibility of the file

Common consequences include:
Cross-site scripting (XSS): Malicious HTML/JS files executed in the browser
Client-side malware execution: Especially for formats like .html, .js, or .vbs
File inclusion/execution on server: In some tech stacks, uploaded scripts may get executed
Drive-by downloads: Malicious documents disguised as PDFs or other safe formats

Mitigation and Best Practices

To secure file upload functionality:
Restrict file types: Only allow safe formats like PDF, CSV, or images
Enforce MIME type checks: Use server-side file inspection
Rename files: Do not store files with original names or extensions
Store outside web root: Prevent direct access to uploads
Use secure download endpoints: Serve files with appropriate headers and sanitization
Avoid automatic execution: Never allow uploaded files to be rendered in a browser without validation

File Upload Vulnerability in BeaverHealth

BeaverHealth includes a file upload feature on the Add Medical Records page. When secure, it restricts MIME types to safe formats (e.g., .pdf, .csv). When the File Upload Vulnerability toggle is enabled:
MIME type and extension checks are disabled
Uploaded files are stored and served directly to users
There is no server-side enforcement of content type
This makes it possible to upload an HTML file that executes JavaScript when opened in a browser.

File Upload Exploitation in BeaverHealth

Uploading a Malicious File

When the vulnerability is enabled, a user with upload privileges can upload any file, including HTML with embedded JavaScript. The system does not validate the content or prevent uploads.

CODE

This file would normally be blocked by MIME checks but passes through when the vulnerability is toggled on.

Triggering Execution on the Client Side

Once uploaded, the file appears in the Request Medical Records section. Any user who clicks the download link and opens the file in their browser will execute the JavaScript. Because the file is not sanitized or sandboxed, it behaves like a legitimate web page.

Why Download ≠ Safe

Many users assume that downloading a file from a trusted system is inherently safe. However, BeaverHealth demonstrates that downloaded files are only as safe as the upload filters that allowed them in.

Files served with incorrect MIME types or exposed from the web root can run unchecked. Without user education or client-side protection, malicious files uploaded internally can be extremely effective.

Examples of Good and Bad Practice

Bad Practice

PHP: No MIME type or extension check [CODE]
No validation. Dangerous files like .html or .php can be uploaded and accessed directly.

Node.js (Express): Static exposure of uploads [CODE]
Serving the upload directory directly allows any uploaded file to be executed if it has script content.

Python (Flask): Weak extension check only [CODE]
Checks only the filename, not the actual file content or MIME type.


Good Practice

PHP: Enforce MIME type and restrict uploads [CODE]

Node.js: Rename files and store outside public directory [CODE]

Python (Flask): Secure filename + MIME validation [CODE]

Additional Resources
