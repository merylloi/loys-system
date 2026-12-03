# LOYS System

**Loy's Repair Management System**

A web-based system for managing repair tickets, customer records, repair services, feedback and business reporting.

## Latest version — v2.6.3

![Latest archived version](https://img.shields.io/badge/version-v2.6.3-blue?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-Application-777BB4?style=flat-square) ![Repository](https://img.shields.io/badge/repository-private-grey?style=flat-square)

### What's new in v2.6.3

- Improved mobile layout and text wrapping.
- Corrected branding on standalone authentication pages.
- Improved email recovery availability.
- Expanded mobile QA coverage.
- The original update did not change business logic; the fresh-install package additionally specifies utf8mb4 database table encoding for compatibility.

### System features

| Area | Purpose |
| --- | --- |
| Dashboard | Repair operations overview |
| Repair tickets | Track service requests and repair progress |
| Customer portal | Customer-facing repair information |
| Repair services | Manage repair service information |
| Feedback | Collect customer ratings and feedback |
| Business reporting | Profit reports and data exports |

## System showcase

> Captures from v2.6.3 using test records. Identifying account and ticket details are masked; displayed figures and reviews are illustrative, not verified business results.

### Owner dashboard

![Owner dashboard — light mode](docs/screenshots/dashboard-light.jpg)

The workshop overview shows the repair queue, ticket counts, repair pipeline and recent activity.

### Staff and customer access

| Staff sign-in | Customer repair tracking |
| --- | --- |
| ![Staff sign-in](docs/screenshots/staff-login-light.jpg) | ![Customer ticket tracking](docs/screenshots/customer-tracking.jpg) |

### Repair workflow and business management

| Ticket management | Ticket creation |
| --- | --- |
| ![Repair ticket status](docs/screenshots/ticket-status.jpg) | ![Generate a ticket](docs/screenshots/generate-ticket.jpg) |
| **Repair summary** | **Profit analytics** |
| ![Repair summary](docs/screenshots/repair-summary.jpg) | ![Profit analytics](docs/screenshots/profit-analytics.jpg) |
| **Customer feedback** | **Staff management** |
| ![Customer feedback](docs/screenshots/customer-feedback.jpg) | ![Staff management](docs/screenshots/staff-management.jpg) |

### Light and dark themes

| Dark dashboard | Dark sign-in |
| --- | --- |
| ![Dark dashboard](docs/screenshots/dashboard-dark.jpg) | ![Dark sign-in](docs/screenshots/staff-login-dark.jpg) |

[Browse the complete screenshot gallery (17 captures)](docs/screenshots/README.md)

### Download v2.6.3 — fresh installation

**[Download the complete v2.6.3 fresh-install ZIP](downloads/LOYS-System-v2.6.3-Fresh-Install.zip)**

The ZIP contains the reconstructed latest application, a clean database schema, example configuration, and installation instructions. It includes no original customer records, staff or owner accounts, repair history, payments, feedback, uploaded photos, or production credentials. The SQL creates 11 tables and seeds only four non-personal application defaults.

1. Extract the ZIP into a new local XAMPP project folder.
2. Import `database/loys_shoe_repair.sql` into a fresh database.
3. Copy `app/config.example.php` to `app/config.php` and set your own database credentials.
4. Open `setup.php` locally and create your own owner account.
5. Sign in and follow the included README for optional reset-code initialization and mail setup.

Do not import this schema into an existing production database. The 29 application PHP files passed syntax checks. [GitHub Actions fresh-install smoke tests](https://github.com/merylloi/loys-system/actions/runs/47094067225) passed using PHP and MariaDB, including clean SQL import, owner/staff authentication, ticket creation, customer tracking, payments, expenses, repair completion and Unicode audit logging. The tested download includes explicit utf8mb4 table defaults. Windows XAMPP and full browser, email and security testing have not been completed. The historical source branch and version tags have not yet been published.

---

## Development and version history

The historical versions are listed newest first. Once the import is complete, each version will be available through its matching Git tag.

<details>
<summary><strong>Previous versions (12)</strong></summary>

| Version | Classification |
| --- | --- |
| v2.6.2 | Previous version |
| v2.6.1 | Previous version |
| v2.6.0 | Previous version |
| v2.5.0 | Previous version |
| v2.4.0 | Previous version |
| v2.3.5 | Previous version |
| v2.3.4 | Previous version |
| v2.3.3 | Previous version |
| v2.3.2 | Previous version |
| v2.3.1 | Previous version |
| v2.3.0 | Previous version |
| v2.2.0 | Earliest archived version |

</details>

Production configuration, database dumps and client uploads are excluded from the sanitized source history. The historical default owner reset credential and its hash were removed, production domain references were replaced with examples, and the site verification file was removed. Example configuration and a CLI-only reset-code initializer are included. Keep the original backups private and rotate any shared or reused production credentials. These reconstructed versions are not exact original releases and have not undergone a complete runtime or security audit.
