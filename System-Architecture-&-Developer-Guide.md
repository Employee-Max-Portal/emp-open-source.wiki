# 🏗️ System Architecture & Developer Guide
> **"Engineering a robust, modular, and scalable foundation for business execution."**

This guide provides a comprehensive technical overview of EMP's architecture, designed for developers, IT admins, and technical stakeholders. EMP is built as a modular **Business Operating System** that prioritizes high performance, security, and predictable operations.

---

## 🛠️ 1. Technical Stack Overview

EMP leverages a proven and stable stack to ensure high availability and ease of maintenance.

* **Backend Framework**: PHP 8.1+ with **CodeIgniter 3.x (MVC)**.
* **Database**: **MySQL 5.7+ / 8.0** (Relational storage for tasks, HR, and audit logs).
* **Frontend**: Responsive **Bootstrap 4**, jQuery, and Custom CSS for dashboards.
* **Authentication**: Session-based for Web; **JWT (JSON Web Token)** for API-based integrations.
* **Environment**: Optimized for Linux (Ubuntu/Debian) with Apache/Nginx.

---

## 🏗️ 2. System Architecture Components

EMP is architected as a series of interconnected layers to ensure scalability and security.

### ⚙️ Core Engine (The Brain)
Handles the complex business logic of the six core modules. It follows a strict **Model-View-Controller (MVC)** pattern to separate logic from presentation, ensuring that the code remains maintainable and extensible.

### 📊 Data Layer (The Memory)
A relational schema designed for speed. It stores everything from user hierarchies and encrypted payroll data to real-time notification queues and comprehensive **Audit Logs** for every action.

### 🌐 Integration Layer (The Connectors)
Provides a robust **RESTful API** ecosystem. This allows seamless connection with:
* Mobile Applications (Android/iOS).
* Third-party tools (via Secure Webhooks).
* External hardware (like QR-based biometric attendance).

### 🛡️ Security Layer (The Guard)
* **RBAC**: Deeply integrated Role-Based Access Control.
* **Sanitization**: Built-in CSRF protection, XSS filtering, and SQL injection prevention.
* **Encryption**: Secure hashing for sensitive data like passwords and financial records.

### 📢 Notification Service (The Communicator)
A multi-channel engine supporting:
* **Email**: SMTP-based PHPMailer integration.
* **Instant Alerts**: Optional hooks for **FCM (Firebase)** or **Telegram** for real-time task triggers.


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

## 🔄 4. Development Workflow
To maintain enterprise-grade stability, EMP follows a strict branching and merge strategy.

* **`Main` (Production)**: Only stable, production-ready, and tagged releases.
* **`Develop`**: The primary branch for active development and integration.
* **`Feature/*`**: Module-specific branches (e.g., `feature/payroll-logic`).
* **Merge Strategy**: All changes must pass through a **Pull Request (PR)** with mandatory peer review and unit testing.

---

## 🧪 5. Testing Infrastructure
Reliability is non-negotiable in an execution system. EMP utilizes a multi-layered testing approach:

### ⚙️ Backend Testing
We use **PHPUnit** to validate CodeIgniter models, controllers, and business logic.
```bash
# Run backend tests
php vendor/bin/phpunit
```

## 🧪 2. Testing Layers
Reliability is a core pillar of EMP. We ensure system correctness through multiple verification layers:

* **Integration Tests**: Validating RESTful API endpoints, cross-module data consistency, and end-to-end business workflows.
* **User Acceptance Testing (UAT)**: Conducted in a isolated sandbox environment to simulate real-world organizational scenarios and edge cases.

---

## 🏗️ 3. Module Interaction & Logic Flow
EMP strictly adheres to the **CodeIgniter MVC Architecture**, ensuring a clean separation of concerns:

1.  **Controller**: The entry point that orchestrates incoming requests from the Web or APIs.
2.  **Model**: The heart of the system where database operations and core business logic reside.
3.  **View / Response**: Delivers dynamic HTML5 views for browsers or structured JSON for API clients.
4.  **Notification Service**: An independent engine that triggers multi-channel alerts (Email/In-app).
5.  **Reporting Engine**: Consumes system events in real-time to update analytics and dashboards.
6.  **RBAC (Role-Based Access Control)**: A global security layer that validates permissions before any data is accessed or modified.

### 📝 Example Workflow: Task Lifecycle
> **Task Assigned** ➔ Logic processed by Backend ➔ **Stored in MySQL** ➔ Notification sent to Employee ➔ **Employee Updates Status** ➔ Activity Logged ➔ **Reporting Engine updates Dashboard** ➔ Manager views real-time metric.

---

## 🚀 4. Deployment Guidelines
Follow these standards to ensure a secure, high-performance, and predictable production environment:

* **Environment Isolation**: Maintain strictly separate **Development**, **Staging**, and **Production** environments.
* **Server Stack**: Optimized for Apache or Nginx with **PHP 8.1+**.
* **Performance**: Always enable **OPcache** to accelerate PHP request handling.
* **Permissions**: Grant proper write access to the `writable/` and `logs/` directories.
* **Data Integrity**: Schedule regular MySQL backups and enforce daily automated snapshots.
* **Security Essentials**: Force **HTTPS**, implement strict RBAC, validate all inputs, and maintain detailed audit logs.

---

## 🔗 Quick Navigation

### 🚀 Getting Started
* 🏁 **[Start Here](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Start-Here)**
* 🏠 **[Home](https://github.com/Employee-Max-Portal/emp-open-source/wiki)**
* ⚙️ **[Getting Started](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Getting%E2%80%90Started)**

### 🧠 Knowledge Base
* 🧠 **[Core Philosophy & WHY](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Core-Philosophy)**
* 🛠️ **[Features](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Features)**
* 🔐 **[Roles & Permissions](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Roles-&-Permissions)**
* ❓ **[FAQ & Troubleshooting](https://github.com/Employee-Max-Portal/emp-open-source/wiki/FAQ-&-Troubleshooting)**

### 🛠️ Developer & Community
* 🏗️ **[System Architecture & Developer Guide](https://github.com/Employee-Max-Portal/emp-open-source/wiki/System-Architecture-&-Developer-Guide)**
* ☁️ **[Open Source vs EMP Cloud](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Open-Source-vs-EMP-Cloud)**
* 👥 **[Contact / Community Guide](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Contact---Community--Guide)**
* 🤝 **[Contribution Guidelines](https://github.com/Employee-Max-Portal/emp-open-source/wiki/Contribution-Guidelines)**

---
**Developed with ❤️ by [SOHUB (Solution Hub Technologies)](https://sohub.com.bd/)**