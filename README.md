<div align="center">

# ProofDesk

### Every Job. Every Detail. Documented.

A service operations and repair documentation platform for businesses that need clear job records, customer authorization, inspection evidence and accountable handovers.

<p>
  <a href="https://github.com/jaspritxbytebloom/ProofDesk---Mobile-laptop-repair-shops"><img src="https://img.shields.io/badge/Project-ProofDesk-181717?logo=github" alt="ProofDesk on GitHub"></a>
  <img src="https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white" alt="PHP 8.1 or newer">
  <img src="https://img.shields.io/badge/Database-MySQL%20%7C%20MariaDB-4479A1?logo=mysql&logoColor=white" alt="MySQL and MariaDB">
  <img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-orange" alt="Frontend technologies">
</p>

</div>

---

## Overview

ProofDesk is a web-based application for managing repair and service workflows from customer intake through final handover. It brings job records, device or asset condition checks, photo evidence, estimates, customer approvals, consent records, repair activity, quality testing and warranty documentation into one workspace.

The initial implementation is designed around mobile, laptop and tablet repair workflows. Its broader product direction is to support other repair and technical service businesses.

## Features

| Area | Capabilities |
|---|---|
| Dashboard | Operational KPIs, repair status overview, overdue work and activity visibility |
| Customer records | Customer directory, profiles and linked job history |
| Job intake | Customer and device details, reported issue, accessories, priority and expected completion |
| Inspection | Structured condition checklist and intake notes |
| Evidence | Categorized photo uploads with captions and repair-linked records |
| Estimates & approvals | Estimates, customer approval requests, decision records and revocation workflow |
| Consent | Consent wording and acknowledgement records |
| Repair workflow | Technician assignment, status tracking, internal notes and parts-used records |
| Testing & QA | Functional test checklist, pass/fail results and readiness checks |
| Handover | Return condition, accessories, customer acknowledgement and delivery record |
| Warranty | Warranty period, coverage and exclusions |
| Administration | Staff accounts, role permissions, shop settings and notifications |
| Reporting | Repair, approval, consent and operational reporting |
| Audit history | Operational events and administrative activity |

## Screenshots

The gallery below follows a two-column layout. Each image is linked using a relative path so GitHub can render it directly from this repository.

### Dashboard & analytics

<table>
<tr><th width="50%">Dashboard overview</th><th width="50%">Operations dashboard</th></tr>
<tr>
<td align="center"><img src="dashboard-overview.jpg" alt="ProofDesk dashboard overview" width="100%"></td>
<td align="center"><img src="dashboard-operations.jpg" alt="ProofDesk operations dashboard" width="100%"></td>
</tr>
</table>

### Customer management

<table>
<tr><th width="50%">Customer directory</th><th width="50%">Customer profile</th></tr>
<tr>
<td align="center"><img src="customer-directory.jpg" alt="ProofDesk customer directory" width="100%"></td>
<td align="center"><img src="customer-profile.jpg" alt="ProofDesk customer profile" width="100%"></td>
</tr>
</table>

### Repair management

<table>
<tr><th width="50%">Repair job list</th><th width="50%">Repair workspace</th></tr>
<tr>
<td align="center"><img src="repair-job-list.jpg" alt="ProofDesk repair job list" width="100%"></td>
<td align="center"><img src="repair-workspace.jpg" alt="ProofDesk repair workspace" width="100%"></td>
</tr>
<tr><th>Repair plan & parts</th><th>Repair evidence gallery</th></tr>
<tr>
<td align="center"><img src="repair-plan-parts.jpg" alt="ProofDesk repair plan and parts" width="100%"></td>
<td align="center"><img src="repair-evidence-gallery.jpg" alt="ProofDesk repair evidence gallery" width="100%"></td>
</tr>
</table>

### Approvals & consent

<table>
<tr><th width="50%">Approval management</th><th width="50%">Repair approvals & consent</th></tr>
<tr>
<td align="center"><img src="approval-management.jpg" alt="ProofDesk approval management" width="100%"></td>
<td align="center"><img src="repair-approvals-consent.jpg" alt="ProofDesk repair approvals and consent" width="100%"></td>
</tr>
<tr><th>Consent records</th><th>Customer approval page</th></tr>
<tr>
<td align="center"><img src="consent-records.jpg" alt="ProofDesk consent records" width="100%"></td>
<td align="center"><img src="customer-approval-page.jpg" alt="ProofDesk customer approval page" width="100%"></td>
</tr>
</table>

### Repair completion & account management

<table>
<tr><th width="50%">Testing & QA</th><th width="50%">Handover & warranty</th></tr>
<tr>
<td align="center"><img src="repair-testing-qa.jpg" alt="ProofDesk repair testing and quality assurance" width="100%"></td>
<td align="center"><img src="repair-handover-warranty.jpg" alt="ProofDesk repair handover and warranty" width="100%"></td>
</tr>
<tr><th>Profile settings</th><th>Reports & analytics</th></tr>
<tr>
<td align="center"><img src="profile-settings.jpg" alt="ProofDesk profile settings" width="100%"></td>
<td align="center"><img src="reports-analytics.jpg" alt="ProofDesk reports and analytics" width="100%"></td>
</tr>
</table>

> **Privacy notice:** Before publishing screenshots, verify that all visible names, email addresses, phone numbers, addresses, device identifiers, repair details and approval links are synthetic demonstration data. Redact any real or sensitive information.

## Technology Stack

| Technology | Purpose |
|---|---|
| PHP 8.1+ | Server-side application logic and routing |
| MySQL / MariaDB | Relational data storage |
| PDO | Database connectivity and prepared statements |
| HTML5 | Application structure |
| CSS3 | Responsive application styling |
| JavaScript | Client-side interactions |
| Apache / XAMPP | Local development environment |

## Architecture Overview

The project documentation describes a server-rendered PHP application with a front controller, shared bootstrap helpers, page handlers, view templates and a relational database. The following paths are documented as the intended application structure; verify them against the complete source distribution before relying on them.

- `index.php` — application entry point and routing.
- `app/bootstrap.php` — shared bootstrap and application helpers.
- `app/pages/` — page handlers.
- `app/views/` — view templates and shared layouts.
- `assets/` — CSS, JavaScript and static images.
- `database/schema.sql` — database schema.
- `database/seed.sql` — demonstration seed data.
- `storage/` — runtime uploads; should not be directly publicly accessible.

## Database Overview

The project documentation identifies the following principal entities: `shops`, `staff_users`, `role_permissions`, `customers`, `repair_jobs`, `repair_inspection_items`, `repair_evidence_photos`, `repair_estimates`, `approval_requests`, `consent_templates`, `consent_records`, `repair_parts_used`, `repair_testing_items`, `repair_handovers`, `repair_warranties`, `repair_activity_events`, `audit_logs`, `app_notifications` and `password_resets`.

The presence of shop identifiers in a schema does not, by itself, prove tenant isolation. Every read and write must enforce authorization for the authenticated shop and the relevant related records.

## Getting Started

### Requirements

- PHP 8.1 or newer.
- PHP extensions: `pdo_mysql`, `mbstring`, `fileinfo` and `session`.
- MySQL 8.0+ or MariaDB 10.4+.
- Apache with `.htaccess` support, or an appropriately configured web server.

### Local installation

The source-code ZIP supplied for this README update did not include the PHP application, installer or database files. Therefore, installation commands and setup steps cannot be verified from the supplied archive. Consult the installation instructions in the complete application source before running an installer.

**Database safety:** The previously documented schema is described as containing destructive table-drop statements. Do not run schema or installer scripts against a database containing data you need. Back up first and use a separate development database.

## Security & Privacy

This repository's documentation and screenshots do not establish that the application has passed a security audit. Before using real customer data or deploying publicly, review at minimum:

- Authentication, password handling and session lifecycle.
- Server-side authorization for every protected page and action.
- Shop-level tenant isolation and IDOR protection.
- CSRF protection and prepared database statements.
- Output escaping for user-controlled content.
- Upload validation and private evidence-file delivery.
- Approval-token generation, hashed storage, expiry, revocation and rate limiting.
- Installer access, production configuration and backup/restore procedures.

See [SECURITY.md](SECURITY.md). Do not commit credentials, production data, customer evidence, database dumps, private keys or live approval links.

## Project Status

**Status:** Development-stage project showcase. The complete application source was not included in the archive used to prepare this repository documentation, so runtime behavior, installation and security have not been independently verified as part of this update.

## Roadmap

- [ ] Verify shop-level authorization across related records.
- [ ] Review approval-token storage and lifecycle.
- [ ] Review evidence upload and media access controls.
- [ ] Test end-to-end repair, approval, testing and handover workflows.
- [ ] Verify installation, deployment and backup documentation.
- [ ] Publish sanitized screenshots and demonstration data.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details. Confirm that you intend to license all included source and assets under these terms before publishing.

## Developer

**Jasprit Singh**  
GitHub: [@jaspritxbytebloom](https://github.com/jaspritxbytebloom)

---

<div align="center">

**ProofDesk** · Service Operations & Documentation Platform  
*Every Job. Every Detail. Documented.*

</div>
