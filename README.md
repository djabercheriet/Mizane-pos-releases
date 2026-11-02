<p align="center">
  <img src="assets/repository-banner.png" alt="MIZANE POS — Point of Sale and Retail Management" width="100%" />
</p>

<p align="center">
  <strong>Professional retail operations. One focused Windows workspace.</strong><br />
  Point of sale, inventory, purchasing, customer accounts, cash operations and reporting.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20x64-0078D4?logo=windows&logoColor=white" />
  <img alt="Application" src="https://img.shields.io/badge/type-Desktop%20POS-153B70" />
  <img alt="Languages" src="https://img.shields.io/badge/interface-Arabic%20%7C%20French%20%7C%20English-168B85" />
  <img alt="Latest release" src="https://img.shields.io/github/v/release/djabercheriet/Mizane-pos-releases?display_name=tag&label=latest%20release" />
</p>

<p align="center">
  <a href="https://github.com/djabercheriet/Mizane-pos-releases/releases/latest"><strong>Download MIZANE POS</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/djabercheriet/Mizane-pos-releases/releases">All releases</a>
  &nbsp; · &nbsp;
  <a href="docs/INSTALLATION.md">Installation guide</a>
  &nbsp; · &nbsp;
  <a href="SUPPORT.md">Support</a>
</p>

---

## About MIZANE POS

**MIZANE POS** is a local-first Windows desktop point-of-sale and retail-management application designed to bring essential store operations into one integrated workspace. It combines checkout, stock control, purchasing, customer and supplier records, cash operations and reporting, with an interface available in Arabic, French and English, including right-to-left support for Arabic.

This repository is the **public release, distribution and update channel**. It contains official Windows installers, update metadata and customer-facing documentation. The development source code is maintained separately.

## Core capabilities

### Point of Sale & Sales
- Product search and barcode-oriented checkout workflows.
- Sales recording and payment handling.
- Split payments and credit-sale workflows.
- Customer balance tracking and sales records.
- Refund and void workflows with role-controlled operations.

### Products & Inventory
- Product catalogue and stock management.
- Batch-based inventory tracking.
- FIFO-oriented costing workflows.
- Stock movements and inventory history.

### Purchasing & Suppliers
- Supplier records and account tracking.
- Purchase management and goods-receiving workflows.
- Received purchases update stock through controlled business operations.
- Supplier-related financial records.

### Customers & Accounts
- Customer records and purchase history.
- Customer balances and credit tracking.
- Loyalty-related workflows where enabled.

### Cash Operations
- Cash register sessions.
- Cash opening and closing workflows.
- Cash movements and transaction tracking.
- Refund-related cash adjustments.

### Reporting & Business Oversight
- Sales and operational reporting.
- Inventory and purchasing visibility.
- Customer, supplier and cash-related information.

### Users & Security
- User and role management.
- Permission-controlled administrative operations.
- Password management and recovery workflows.
- Session management and administrative controls.

### Mobile Barcode Scanner
- Pairing and management of trusted mobile devices.
- Device presence and connection visibility.
- Administrator disconnect and revocation controls.
- Mobile barcode scanning integration with the desktop POS.

## What's new in v1.1.0

Version **1.1.0** expands account management and introduces a more complete network-configuration workspace.

- **Password management:** account password-management and recovery improvements.
- **Network settings redesign:** clearer card-based Network & Connectivity settings.
- **LAN Gateway configuration:** dedicated gateway settings and private IPv4 configuration.
- **WAN diagnostics:** optional Internet reachability checks and connection diagnostics.
- **POS network modes:** configuration for Single Device or Multiple Devices (LAN), with Server and Client roles.
- **LAN connection settings:** discovery preferences, manual server address configuration and a dedicated POS port.
- **Mobile device administration:** improved visibility and controls for trusted mobile scanner devices.

### LAN status in v1.1.0

This release provides the **configuration foundation** for LAN operation. Full multi-terminal runtime communication, shared POS business operations and offline transaction queuing are not included yet. Single Device mode remains the supported operating mode for normal POS use.

Do not use the LAN Server or Client selections as an active shared-database environment until a future release explicitly announces that functionality.

## Local-first design

MIZANE POS is designed around local business workflows and a local database for Single Device operation. Routine in-store work does not depend on continuous Internet availability. Internet access may still be needed for licensing, published updates and optional Cloud Sync.

Cloud Sync is separate from local POS operation. LAN configuration is also separate from the Mobile Scanner Gateway and Cloud Sync settings.

## Platform & interface

- Windows desktop application (x64).
- Arabic, French and English interface.
- Arabic right-to-left layout support.
- Keyboard and mouse-oriented desktop workflows.
- Receipt-printer support where supported by the installed build and connected hardware.

## Download & installation

1. Open the [latest published release](https://github.com/djabercheriet/Mizane-pos-releases/releases/latest).
2. Under **Assets**, download the MIZANE POS Windows installer ending in `.exe`.
3. Read the release notes for version-specific changes and upgrade guidance.
4. Run the installer and follow the on-screen instructions.
5. Launch MIZANE POS and complete first-run setup. Activate the application if your edition requires a license.
6. Create or verify a backup before installing an update or making significant changes to business data.

**Important:** Do not download GitHub's automatically generated **Source code (zip)** or **Source code (tar.gz)** files as the application installer. Use only the installer and update assets attached to an official published release.

For step-by-step instructions, see the [Installation Guide](docs/INSTALLATION.md).

## Updates

Compatible installations can check this repository for published application updates. Follow the in-app update instructions when an update is offered, and review the release notes before installing it.

The release channel uses GitHub Releases and its associated update metadata and assets. Some older installations may require one manual update before they can use the current update channel.

## Data, licensing & safe use

- Back up important business data regularly and keep a copy in a separate safe location.
- Verify that backups are usable before major upgrades or maintenance.
- Do not delete the application's data folder as a troubleshooting shortcut; it may contain business or activation data.
- A valid license may be required for activation or continued use, depending on the edition.
- Keep license keys, activation files, databases, backups, passwords and customer information private.

## Screenshots & walkthrough

Product screenshots and walkthroughs should use genuine captures from the released application. The repository should represent the actual product interface rather than concept mockups.

## Help & feedback

For installation help or a technical issue, see [Support](SUPPORT.md). When reporting a problem, include the application version, Windows version and clear reproduction steps.

**Never attach passwords, license keys, customer records, databases or backups to a public issue.**

- **Developer:** Cheriet Djaber
- **Email:** [djabercheriet@gmail.com](mailto:djabercheriet@gmail.com)
- **WhatsApp:** [+213 659 616 122](https://wa.me/213659616122)
- **Portfolio:** [portfolio.cherdhub.com](https://portfolio.cherdhub.com)

## Repository scope

This is the public distribution repository for MIZANE POS releases and customer-facing documentation. The development source code is maintained separately and is not published here. Downloading a release does not grant permission to redistribute, reverse engineer or otherwise use the application beyond the terms of its applicable license.

---

<p align="center"><sub>© MIZANE POS. All rights reserved unless a separate written license states otherwise.</sub></p>
