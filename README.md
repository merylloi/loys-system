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
- No changes to business logic or the database schema in this update.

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

### Source code and installation

The latest archived source is v2.6.3. All 13 versions have been reconstructed and sanitized for source publication. The historical Git bundle passed secret-pattern checks, PHP syntax checks and Git integrity verification; publication of the source branch and version tags is still pending.

The v2.6.3 update package is intended to preserve existing configuration, database and uploads. The reconstructed source archive is not a production deployment package.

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
