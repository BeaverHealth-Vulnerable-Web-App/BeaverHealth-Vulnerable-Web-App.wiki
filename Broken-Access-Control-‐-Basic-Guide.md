# Broken Access Control - Basic Guide

## Overview
This guide will help you understand and exploit the Broken Access Control vulnerability in the application.

## Vulnerability Toggle
By default, the application implements secure access control and restricts access to specific protected pages based on assigned roles. To make the application vulnerable to broken access control, navigate to the **Vulnerability Toggles** page and enable the **Broken Access Control** toggle. Once enabled, you will be able to access restricted pages via **forced browsing**.

## What is Forced Browsing?
Forced browsing is an attack technique where an attacker manually enters the URL of a protected page, bypassing UI restrictions. This can be done by guessing or discovering hidden paths and navigating to them directly in a browser. When proper access controls are not enforced on the server, attackers can access pages that should otherwise be restricted.

## Discovering Access Control Weaknesses
Before exploiting the vulnerability, analyze how the application enforces access control.

### Step 1: Identify Available Pages
- Log in with a newly created account
- Take note of what pages appear in the sidebar
- The pages you do **not** see may be restricted based on your roles.

### Step 2: Investigate URL Access
- Try modifying the URL in your browser's address bar to guess hidden pages.
- Example: If visible pages are structured like `/dashboard` and `/records`, what happens if you try `/admin` or `/patients`?
- If access is denied, the application is enforcing proper access control.

## Exploiting the Vulnerability

### Step 1: Enable the Vulnerability
1. Navigate to the **Vulnerability Toggles** page.
2. Locate the **Broken Access Control** toggle.
3. Enable it by checking the checkbox.

### Step 2: Force Browse to Restricted Pages
1. Manually enter the URL for the **Admin Panel** (`/admin`).
2. If access is granted, you've successfully bypassed the access control restrictions.

### Step 3: Escalate Privileges
1. Once inside the **Admin Panel**, locate your own user
2. Assign yourself all roles:
  - `is_admin` -> Grants access to the Admin Panel
  - `request_records` -> Grants access to Request Medical Records
  - `load_records` -> Grants access to Add Medical Records
  - `view_patient_info` -> Grants access to Patient Information
3. Verify that all menu options now appear in the sidebar

### Access Sensitive Information
1. Click on the **Patient Information** link in the sidebar or navigate directly to its URL (`/patients`)
2. Confirm that you now have full access to patient data.

## Summary

By enabling the Broken Access Control vulnerability, you were able to:

- Bypass access restrictions by force browsing to hidden pages
- Escalate privileges by modifying your user roles
- Gain access to sensitive information that was originally off-limits

This demonstrates why proper access control is crucial in applications. Even if a UI hides restricted pages, direct access through URLs must be properly secured server-side.
