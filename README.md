<!-- MIZANE POS public releases and product showcase -->
<p align="center">
  <img src="assets/repository-banner.png" alt="MIZANE POS — Point of Sale and Retail Management" width="100%" />
</p>

<p align="center">
  <strong>Local-first retail operations in one Windows desktop application.</strong><br />
  Point of sale, inventory, purchasing, cash management, and business reporting.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20x64-0078D4?logo=windows&logoColor=white" />
  <img alt="Application" src="https://img.shields.io/badge/type-Desktop%20POS-153B70" />
  <img alt="Interface" src="https://img.shields.io/badge/interface-Arabic%20%7C%20French%20%7C%20English-168B85" />
  <img alt="Published release" src="https://img.shields.io/github/v/release/djabercheriet/Mizane-pos-releases?display_name=tag&label=published%20release" />
</p>

<p align="center">
  <a href="https://github.com/djabercheriet/Mizane-pos-releases/releases"><strong>View releases</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/djabercheriet/Mizane-pos-releases/releases/tag/v1.5.5">v1.5.5 release notes</a>
  &nbsp; · &nbsp;
  <a href="docs/INSTALLATION.md">Installation guide</a>
  &nbsp; · &nbsp;
  <a href="SUPPORT.md">Support</a>
</p>

---

## Overview

**MIZANE POS** is a Windows desktop application for day-to-day retail operations. It follows a local-first workflow: core point-of-sale and business data are stored locally, so routine selling does not depend on a continuous internet connection.

The application brings checkout, product and stock management, purchasing, customer and supplier accounts, cash-register operations, and business reporting into one workspace. It is designed for practical retail environments, including multilingual workflows and Algerian DZD/payment conventions.

This repository contains **public releases, product screenshots, and customer-facing documentation only**. The application source code and development configuration are maintained separately and are not published here.

## Product screenshots

The screenshots below are captured from the MIZANE POS application. They illustrate interface areas and workflows; visible figures and records are not commercial performance claims.

### Product overview

<p align="center">
  <img src="assets/screenshots/dashboard.png" alt="MIZANE POS dashboard" width="100%" />
  <br /><sub><strong>Dashboard</strong> — Store performance, sales activity, and inventory overview.</sub>
</p>

### Sales and checkout

<p align="center">
  <img src="assets/screenshots/pos-checkout.png" alt="MIZANE POS checkout" width="100%" />
  <br /><sub><strong>Point of Sale</strong> — Product catalog, cart, and checkout workflow.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/pos-display-settings.png" alt="POS display settings" width="100%" />
  <br /><sub><strong>POS display settings</strong> — Configurable checkout presentation.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/pos-layout-settings.png" alt="POS layout options" width="100%" />
  <br /><sub><strong>Checkout layout options</strong> — Layout and catalog display preferences.</sub>
</p>

### Inventory and product management

<p align="center">
  <img src="assets/screenshots/inventory.png" alt="Inventory and products" width="100%" />
  <br /><sub><strong>Inventory</strong> — Product catalog, stock levels, and inventory actions.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/inventory-batches-expiry.png" alt="Inventory batches and expiry" width="100%" />
  <br /><sub><strong>Batches and expiry</strong> — Batch-level stock and expiry visibility.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/unit-based-products.png" alt="Unit-based product configuration" width="100%" />
  <br /><sub><strong>Product selling models</strong> — Unit-based and weight-based product configuration.</sub>
</p>

### Cash, finance, and analytics

<p align="center">
  <img src="assets/screenshots/cash-register.png" alt="Cash register" width="100%" />
  <br /><sub><strong>Cash register</strong> — Register sessions, cash movements, and reconciliation view.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/sales-history.png" alt="Sales history" width="100%" />
  <br /><sub><strong>Sales history</strong> — Transaction history and payment summaries.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/financial-summary.png" alt="Financial summary" width="100%" />
  <br /><sub><strong>Financial summary</strong> — Cost, gross profit, and cash-flow summaries.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/analytics-overview.png" alt="Analytics overview" width="100%" />
  <br /><sub><strong>Analytics overview</strong> — Revenue trends, peak hours, and business indicators.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/analytics-advanced-stats.png" alt="Advanced analytics statistics" width="100%" />
  <br /><sub><strong>Advanced statistics</strong> — Detailed performance breakdowns.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/inventory-analytics.png" alt="Inventory analytics" width="100%" />
  <br /><sub><strong>Inventory analytics</strong> — Stock value, stock health, and product analysis.</sub>
</p>

### Additional application views

<p align="center">
  <img src="assets/screenshots/customer-orders-overview.png" alt="Customer orders interface preview" width="100%" />
  <br /><sub><strong>Customer orders interface</strong> — An interface view of the order-management area.</sub>
</p>

<p align="center">
  <img src="assets/screenshots/update-notification.png" alt="MIZANE POS update notification" width="100%" />
  <br /><sub><strong>Application updates</strong> — In-app update availability and release summary.</sub>
</p>

## Core capabilities

The current application documentation identifies the following implemented areas:

- **Point of Sale:** product search, barcode/SKU lookup, checkout, payment workflows, and receipts.
- **Inventory and products:** product records, stock operations, batches and expiry, stock locations, and labels.
- **Purchasing:** purchase orders, goods receipts, supplier invoices, and supplier payments.
- **Customers and suppliers:** account records, receivables, payables, statements, and payment tracking.
- **Cash management:** register sessions, cash movements, reconciliation, and session administration.
- **Reporting and analytics:** dashboard indicators, sales history, analytics, and CSV exports.
- **Access control:** authentication, roles, permissions, and protected administrative actions.
- **Data protection:** local backup and restore workflows.
- **Licensing and updates:** local license validation and application update mechanisms.
- **Synchronization:** a sync queue and push/pull engine for supported synchronization workflows.

Some navigation surfaces and advanced network/companion-app settings may be partial or under development. Screenshots are provided to illustrate the interface and should not be read as a claim that every visible or planned surface is production-ready.

## Technology and architecture

| Layer | Technologies |
| :--- | :--- |
| Desktop application shell | Electron |
| User interface | Next.js 16, React 19, TypeScript |
| Local database | SQLite via better-sqlite3 |
| Styling | Tailwind CSS 4 |
| Packaging and updates | electron-builder, electron-updater |

MIZANE POS uses a separated desktop architecture:

1. **Next.js renderer** — presents the application interface and user workflows.
2. **Electron main process** — handles privileged desktop operations and application services.
3. **Preload/context bridge** — exposes application capabilities to the renderer through a controlled IPC interface.
4. **Local SQLite database** — stores operational records on the local machine.

The renderer does not access the database or filesystem directly; privileged operations are mediated by the Electron application layer.

## Latest published release

The latest published release currently listed in this repository is **v1.5.5**.

- [View v1.5.5 release notes and assets](https://github.com/djabercheriet/Mizane-pos-releases/releases/tag/v1.5.5)
- [Browse all releases](https://github.com/djabercheriet/Mizane-pos-releases/releases)
- [Open installation instructions](docs/INSTALLATION.md)

**Important release note:** the v1.5.5 release notes state that physical-hardware acceptance testing (TC-00 through TC-11) for the LAN Main Server and Client Terminals had not yet been completed, and that this release was not promoted to the public stable auto-update channel. Review the release notes carefully before using the multi-terminal LAN workflow. Back up business data before installing or upgrading.

## Support

- **Product / maintainer:** Djaber Cheriet
- **Portfolio:** [portfolio.cherdhub.com](https://portfolio.cherdhub.com)
- **GitHub:** [github.com/djabercheriet](https://github.com/djabercheriet)
- **Installation:** [Installation guide](docs/INSTALLATION.md)
- **Troubleshooting:** [Troubleshooting guide](docs/TROUBLESHOOTING.md)
- **Support:** [SUPPORT.md](SUPPORT.md)

## Repository scope and licensing

This is the public distribution and showcase repository for MIZANE POS. It does not contain the private application source code, customer databases, credentials, signing keys, or development secrets.

MIZANE POS is proprietary software. Downloading an installer does not grant permission to redistribute, modify, reverse engineer, or use the application outside the terms of its applicable license.

---

<p align="center"><sub>© 2026 MIZANE POS. All rights reserved.</sub></p>
