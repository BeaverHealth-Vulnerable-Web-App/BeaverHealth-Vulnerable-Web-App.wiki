# Guide: Command Injection

## Overview
This guide will help you understand and exploit the **Command Injection** vulnerability in the application's **Request Medical Records** page.

## Vulnerability Toggle
By default, the application properly sanitizes user input before using it in system-level operations. To make the application vulnerable to command injection, navigate to the **Vulnerability Toggles** page and enable the **Command Injection** toggle. Once enabled, the user-supplied keyword filter will be passed directly to the shell.

## What is Command Injection?
Command injection is an attack technique that involves injecting system commands into application input fields that are later executed by the server's shell. If user input is not sanitized and is used in commands like `grep`, `ls`, or `cat`, an attacker can append malicious commands using shell operators like `;`, `&&`, or `|`.

## Discovering Command Injection Weaknesses
Before exploiting the vulnerability, analyze the application's input handling.

### Step 1: Identify Entry Points
- Navigate to the **Request Medical Records** page.
- The **Filter Keywords** input field is a potential candidate, as it appears to filter records dynamically.

### Step 2: Submit Shell Payloads
- Try submitting shell commands or command separators, such as:
  - `;env`
  - `;ls`
  - `;whoami`
- If the **Command Injection** vulnerability is disabled, no system data should be leaked from these inputs.

## Exploiting the Vulnerability

### Step 1: Enable the Vulnerability
1. Navigate to the **Vulnerability Toggles** page.
2. Enable the **Command Injection** toggle.

### Step 2: Inject a Command
1. Navigate to the **Request Medical Records** page.
2. Choose a patient who has uploaded records.
3. In the **Filter Keywords** input box, enter a command injection payload such as:
   - `; env`
4. If the application is vulnerable, the environment variables will be displayed in the response.

## Summary
By enabling the **Command Injection** vulnerability, you were able to:
- Execute arbitrary shell commands by injecting them into an unsanitized input field.
- View server-side environment variables and potentially sensitive system information.
- Observe the difference between secure and insecure input handling.

This demonstrates why input sanitization and the principle of **never passing user input directly to a shell** are critical for web application security.
