<div align="center">

# ProofDesk

### Every Job. Every Detail. Documented.

A service operations and repair documentation platform for businesses that need clear job records, customer authorization, inspection evidence and accountable handovers.

<p align="center">
  <a href="https://github.com/jaspritxbytebloom/Invoice-Studio"><img src="https://img.shields.io/badge/Project-GitHub-181717?logo=github" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Responsive-Design-success" alt="Responsive design">
</p>


</div>

---

## Overview

ProofDesk is a web-based application for managing repair and service workflows from customer intake through final handover. It brings job records, device or asset condition checks, photo evidence, estimates, customer approvals, consent records, repair activity, quality testing and warranty documentation into one workspace.

The initial implementation is designed around mobile, laptop and tablet repair workflows. Its broader product direction is to support other repair and technical service businesses without turning into a general-purpose accounting or inventory system.

## Features

| Area | Capabilities |
| --- | --- |
| Dashboard | Operational KPIs, repair status overview, overdue work and activity visibility |
| Customer records | Customer directory, profiles and linked job history |
| Job intake | Customer and device details, reported issue, accessories, priority and expected completion |
| Inspection | Structured condition checklist and intake notes |
| Evidence | Categorized photo uploads with captions and repair-linked records |
| Estimates & approvals | Estimates, customer approval requests, decision records and revocation workflow |
| Consent | Versioned consent wording and acknowledgement records |
| Repair workflow | Technician assignment, status tracking, internal notes and parts-used records |
| Testing & QA | Functional test checklist, pass/fail results and readiness checks |
| Handover | Return condition, accessories, customer acknowledgement and delivery record |
| Warranty | Warranty period, coverage and exclusions |
| Administration | Staff accounts, role permissions, shop settings and notifications |
| Reporting | Repair, approval, consent and operational reporting with CSV exports |
| Audit history | Recorded operational events and administrative activity |

## Screenshots

### Dashboard & analytics

| Dashboard overview | Operations dashboard |
|---|---|
| ![ProofDesk dashboard overview](docs/screenshots/dashboard-overview.jpg) | ![Operations dashboard](docs/screenshots/dashboard-operations.jpg) |

### Customer management

| Customer directory | Customer profile |
|---|---|
| ![Customer directory](docs/screenshots/customer-directory.jpg) | ![Customer profile](docs/screenshots/customer-profile.jpg) |

### Repair management

| Repair job list | Repair workspace |
|---|---|
| ![Repair job list](docs/screenshots/repair-job-list.jpg) | ![Repair workspace](docs/screenshots/repair-workspace.jpg) |

| Repair plan & parts | Repair evidence gallery |
|---|---|
| ![Repair plan and parts](docs/screenshots/repair-plan-parts.jpg) | ![Repair evidence gallery](docs/screenshots/repair-evidence-gallery.jpg) |

### Approvals & consent

| Approval management | Repair approvals & consent |
|---|---|
| ![Approval management](docs/screenshots/approval-management.jpg) | ![Repair approvals and consent](docs/screenshots/repair-approvals-consent.jpg) |

| Consent records | Customer approval page |
|---|---|
| ![Consent records](docs/screenshots/consent-records.jpg) | ![Customer approval page](docs/screenshots/customer-approval-page.jpg) |

### Repair completion & account management

| Testing & QA | Handover & warranty |
|---|---|
| ![Repair testing and QA](docs/screenshots/repair-testing-qa.jpg) | ![Repair handover and warranty](docs/screenshots/repair-handover-warranty.jpg) |

| Profile settings | Reports & analytics |
|---|---|
| ![Profile settings](docs/screenshots/profile-settings.jpg) | ![Reports and analytics](docs/screenshots/reports-analytics.jpg) |

## Technology Stack

| Technology | Purpose |
| --- | --- |
| PHP 8.1+ | Server-side application logic and routing |
| MySQL / MariaDB | Relational data storage |
| PDO | Database connectivity and prepared statements |
| HTML5 | Application structure |
| CSS3 | Responsive application styling |
| JavaScript | Client-side interactions |
| Apache / XAMPP | Local development and hosting environment |

## Architecture Overview

ProofDesk uses a server-rendered PHP application with a front controller, shared bootstrap helpers, page handlers, view templates and a relational database.

### Application layers

- **Entry point and routing:** `index.php` dispatches application pages and actions.
- **Bootstrap and shared services:** `app/bootstrap.php` provides database access, session handling, authentication helpers, CSRF utilities, permissions and common functions.
- **Page handlers:** `app/pages/` contains request handling and page-level application logic.
- **Views:** `app/views/` contains rendered interfaces and shared layouts.
- **Presentation assets:** `assets/` contains CSS, JavaScript and static images.
- **Database:** `database/schema.sql` defines tables and relationships; `database/seed.sql` provides demonstration records.
- **Runtime storage:** `storage/` holds uploaded evidence and avatars and must be protected from direct public access.

### High-level workflow

1. A staff member registers a customer and creates a service job.
2. The intake process records the asset details, reported issue, condition inspection and available evidence.
3. The business prepares an estimate and requests customer authorization when required.
4. Staff perform and document the work, parts used and quality checks.
5. The business records customer acknowledgement at handover and issues applicable warranty information.
6. Job activity and operational records remain available for follow-up and reporting.

## Database Overview

The schema separates the main business entities into relational tables, including:

- `shops`, `staff_users` and `role_permissions`
- `customers` and `repair_jobs`
- `repair_inspection_items` and `repair_evidence_photos`
- `repair_estimates` and `approval_requests`
- `consent_templates` and `consent_records`
- `repair_parts_used` and `repair_testing_items`
- `repair_handovers` and `repair_warranties`
- `repair_activity_events`, `audit_logs` and `app_notifications`
- `password_resets`

The schema uses InnoDB, foreign keys, indexes, unique constraints and shop identifiers. Application-level authorization must still verify that related records belong to the authenticated shop; the presence of `shop_id` columns alone is not a complete tenant-isolation guarantee.

## Getting Started

### Requirements

- PHP 8.1 or newer
- PHP extensions: `pdo_mysql`, `mbstring`, `fileinfo` and `session`
- MySQL 8.0+ or MariaDB 10.4+
- Apache with `.htaccess` support, or a correctly configured development web server

### Local installation with XAMPP

1. Back up any existing database before installing or resetting.
2. Copy the project directory into the XAMPP web root, for example `C:\xampp\htdocs\proofdesk`.
3. Start Apache and MySQL.
4. Configure database connection values in `config.php` or through the supported environment variables.
5. Open `http://localhost/proofdesk/install.php` and follow the installer instructions.
6. Open `http://localhost/proofdesk/` and sign in with a locally configured demo account.

**Important:** The installer runs schema and seed SQL. The schema includes destructive table-drop statements. Never run a fresh install or reset against a database containing data you need to keep. Use a new development database and take a backup first.

### Configuration environment variables

| Variable | Purpose |
| --- | --- |
| `DB_HOST` | Database server host |
| `DB_PORT` | Database server port |
| `DB_NAME` | Database name |
| `DB_USER` | Database username |
| `DB_PASS` | Database password |
| `APP_URL` | Application base URL |
| `APP_DEBUG` | Development error display setting; keep disabled in production |

Do not commit real credentials or production configuration to source control.

## Security & Privacy

Security controls are implemented in the application, but this repository has not been independently penetration-tested or security-certified. Review the code and deployment configuration before handling real customer information.

Areas requiring particular care include:

- Authentication, session lifecycle and account status enforcement.
- Server-side role and permission checks for every protected action.
- CSRF protection and prepared database statements.
- Output escaping for user-controlled content.
- Upload validation, private storage and safe media delivery.
- Approval-token generation, storage, expiry, revocation and rate limiting.
- Shop-level authorization across related customer, job, staff and evidence records.
- Installer protection, production configuration and backup/restore procedures.

See [SECURITY.md](SECURITY.md) for the project security checklist. Never commit real customer records, evidence photos, database exports, credentials, private keys or live approval links.

## Project Status

**Status:** Working PHP prototype undergoing security review, workflow validation and production-readiness improvements.

The repository documents the current application baseline. Features and security posture should be evaluated against the actual code and deployment configuration; a feature listing is not a claim of independent verification.

## Roadmap

- [ ] Complete shop-level relationship and authorization audit.
- [ ] Harden public approval-token storage and lifecycle.
- [ ] Complete evidence-upload and media-access review.
- [ ] Validate end-to-end repair, approval, testing and handover workflows.
- [ ] Add transactional email through a centralized email service.
- [ ] Complete deployment, backup and restore documentation.
- [ ] Capture sanitized product screenshots for the repository showcase.

## Release Information

**Current showcase version:** 1.0 prototype

This is a development-stage project presentation, not a declaration of production readiness or a formally supported commercial release.

## Source Code

The repository contains the PHP application source, database schema, demo seed data and static assets. Review `SECURITY.md` and the installation warnings before running it.

## Developer

**Jasprit Singh**  
GitHub: [@jaspritxbytebloom](https://github.com/jaspritxbytebloom)

---

<div align="center">

**ProofDesk** · Service Operations & Documentation Platform

*Every Job. Every Detail. Documented.*

</div>
