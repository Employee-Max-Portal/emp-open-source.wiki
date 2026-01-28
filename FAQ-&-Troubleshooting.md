# EMP Wiki – FAQ & Troubleshooting 

## Introduction

This page provides answers to frequently asked questions and guidance on troubleshooting common issues while using EMP.

---

## Frequently Asked Questions (FAQ)

### 1. What is EMP?

EMP is a Business Operating System designed to shift operational responsibility from humans to systems, enabling clarity, accountability, and scalable execution.

### 2. Who should use EMP?

* Employees to manage tasks and track goals
* Managers to monitor team performance and approvals
* Admins/HR to configure workflows, roles, and policies

### 3. How do I reset my password?

* Click the 'Forgot Password' link on login page.
* Enter your registered email.
* Follow the instructions sent to your email to reset password.

### 4. How can I track my task progress?

* Navigate to the **Tasks** section on the dashboard.
* Update task status: Pending → In Progress → Completed.
* System generates automated progress reports.

### 5. How do I submit leave requests?

* Go to **Leave/Attendance** section.
* Fill out leave request form and submit.
* Await manager approval, which will be notified automatically.

### 6. How can I access reports?

* Navigate to **Reports & Insights**.
* Select desired module and time range.
* Download or view reports in CSV/PDF formats.

### 7. What is the difference between EMP Open Source and EMP Cloud?

* Open Source: Self-hosted, single-tenant, customizable, free.
* Cloud: Managed, multi-tenant, subscription-based, advanced features.
* For full comparison, refer to [[Open Source vs EMP Cloud](https://chatgpt.com/c/Open-Source-vs-EMP-Cloud)](Open-Source-vs-EMP-Cloud).

---

## Troubleshooting Common Issues

### 1. Page not loading or 'Unable to load'

* Ensure the wiki page exists with the correct name.
* Check sidebar or internal links for correct Markdown format:

  ```markdown
  [Getting Started](Getting-Started)
  ```
* Clear browser cache or try a different browser.

### 2. Notifications not received

* Verify notification settings in user profile.
* Check spam/junk folder for email notifications.
* Ensure backend notification service is running (for self-hosted setup).

### 3. Task updates not reflecting

* Ensure the user has correct role permissions.
* Check if backend services and database are functioning.
* Refresh the dashboard after updating task status.

### 4. Error during login

* Confirm username/email and password.
* Check account is active and not locked.
* Reset password if necessary.

### 5. Reporting errors

* Verify data input is correct and complete.
* Ensure reporting engine service is running.
* Contact Admin if problem persists.

---

## Tips for Troubleshooting

* Always check user permissions first.
* Confirm system services (API, Database, Notification) are running.
* Review logs for errors if self-hosted.
* Consult this Wiki for standard operating procedures before raising issues.

---

## Quick Links to Key Pages

* [[Core Philosophy & WHY](https://github.com/ryuk31435/EMP/wiki/Core-Philosophy)](Core-Philosophy)
* [[Getting Started](https://github.com/ryuk31435/EMP/wiki/Getting%E2%80%90Started)](Getting-Started)
* [[Features](https://github.com/ryuk31435/EMP/wiki/Features)](Features)
* [[Roles & Permissions](https://github.com/ryuk31435/EMP/wiki/Roles-&-Permissions)](Roles-and-Permissions)
* [[System Architecture & Developer Guide](https://github.com/ryuk31435/EMP/wiki/System-Architecture-&-Developer-Guide)](System-Architecture)
* [[Open Source vs EMP Cloud](https://github.com/ryuk31435/EMP/wiki/Open-Source-vs-EMP-Cloud)](Open-Source-vs-EMP-Cloud)
* [[FAQ & Troubleshooting](https://github.com/ryuk31435/EMP/wiki/FAQ-&-Troubleshooting)](FAQ)
* [[Contact / Contribution Guide](https://github.com/ryuk31435/EMP/wiki/Contact---Community---Contribution-Guide)](Contact)