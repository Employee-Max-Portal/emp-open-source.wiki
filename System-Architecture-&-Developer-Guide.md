# System Architecture & Developer Guide

## Introduction
This guide provides a comprehensive overview of EMP's system architecture and developer instructions for setup, integration, and contributions. It is intended for developers, IT admins, and technical stakeholders.

EMP is a modular, system-first **Business Operating System** designed to streamline execution, reduce manual effort, and enforce accountability across organizations.

### Core Modules
- Work & Execution  
- Goals & Performance  
- People & HR  
- Payroll & Finance  
- Operations & Compliance  
- Delivery & Execution Control (RDC)  

The architecture emphasizes **scalability, maintainability, security, and predictable operations**.

---

## 1️⃣ System Overview

### 1.1 Architecture Components

**Core Engine**  
CodeIgniter 3.x MVC framework with PHP 8+ handling backend logic and RESTful APIs.

**Data Layer**  
MySQL 5.7+ relational database storing users, tasks, HR records, payroll, notifications, and audit logs.

**Presentation Layer**  
CodeIgniter Views with Bootstrap 4 for responsive dashboards, forms, and reports.

**Integration Layer**  
REST APIs for mobile apps and third-party connectors using JWT-based authentication.

**Security Layer**  
Role-Based Access Control (RBAC), CSRF protection, XSS filtering, input validation, secure file uploads, and audit logging.

**Notification Service**  
Email notifications using PHPMailer and in-app alerts. Optional integration with FCM or Telegram.

**Reporting Engine**  
Automatic dashboards and reports generated from real-time execution data.

---

## 2️⃣ Developer Setup & Environment

### 2.1 Local Setup

1. Clone the EMP repository:

```bash
git clone https://github.com/yourusername/emp-opensource.git
cd emp-opensource
```

2.Install backend dependencies:

```bash
composer install
```

3.Configure database:

```bash
cp application/config/database.php.example application/config/database.php
```

4.Import initial database schema:

```bash
mysql -u username -p database_name < sql/emp.sql
```

5.Configure system and permissions:

```bash
cp application/config/config.php.example application/config/config.php
chmod -R 755 uploads/ application/logs/
```

6.Start local development server:

```bash
php spark serve
```

## 2️⃣ Development Workflow

EMP follows a structured development workflow to maintain stability, quality, and scalability.

- **Main / Production**  
  Contains stable and production-ready releases only.

- **Develop Branch**  
  Used for active development and system-wide integration.

- **Feature Branches**  
  Created for module-specific features and enhancements.

- **Merge Process**  
  All changes are merged via pull requests with mandatory code review and testing.

---

## 2️⃣ Testing

EMP uses multiple testing layers to ensure system reliability and correctness.

- **Backend**  
 PHPUnit for CodeIgniter models and controllers
```bash
php vendor/bin/phpunit
```

- **Integration Tests**  
  Validate API endpoints, module interactions, and complete workflows.

- **User Acceptance Testing (UAT)**  
  Performed in a sandbox environment simulating real-world organizational usage.

---

## 3️⃣ Module Interaction

EMP follows the standard **CodeIgniter MVC architecture**:

1. **Controller**  
   Handles incoming requests from frontend or APIs.

2. **Model**  
   Performs database operations and business logic.

3. **View / Response**  
   Returns HTML views or JSON responses to the frontend.

4. **Notification Service**  
   Sends alerts via email or in-app notifications.

5. **Reporting Engine**  
   Consumes system events to generate dashboards and analytics.

6. **RBAC (Role-Based Access Control)**  
   Ensures users access only permitted modules and data.

### Example Workflow

- Task assigned → Stored in MySQL via backend
- Notification sent to employee
- Employee updates task → Status logged
- Reporting engine updates dashboards
- Manager views updated metrics via frontend

---

## 4️⃣ Deployment Guidelines

To ensure secure and predictable deployments:

- Separate environments: **Development**, **Staging**, **Production**
- Apache or Nginx with PHP 8+
- Enable OPcache for performance optimization
- Proper permissions for the `writable/` folder in CodeIgniter
- Regular MySQL database backups
- Enforce HTTPS, RBAC, input validation, and audit logging

---

## Quick Links to Key Pages

- [Start Here](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Start-Here)
- [Home](https://github.com/Employee-Max-Portal/emp-open-source/wiki)
- [Core Philosophy & WHY](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Core-Philosophy)
- [Getting Started](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Getting%E2%80%90Started)
- [Features](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Features)
- [Roles & Permissions](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Roles-&-Permissions)
- [System Architecture & Developer Guide](https://github.com/Employee-Max-Portal/emp-open-source/wiki/System-Architecture-&-Developer-Guide)
- [Open Source vs EMP Cloud](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Open-Source-vs-EMP-Cloud)
- [FAQ & Troubleshooting](https://github.com/Employee-Max-Portal/emp-open-source/wiki/FAQ-&-Troubleshooting)
- [Contact / Community Guide](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Contact---Community--Guide)
- [Contribution Guidelines](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Contribution-Guidelines)
