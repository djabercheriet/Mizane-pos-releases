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
<p align="center">
  <em>The cashier greets the screen. The books answer the night.</em>
</p>



## ✨ The 1.5.0 Spark

This release is a love letter to the moments *between* transactions — and the machinery that makes those
moments honest.

- **The greeting is now borderless.** The branded loading animation at boot renders *as-is*, framed by
  nothing but the glow of the moment. No card. No shadow. Just the GIF, breathing.
- **Numbers now count themselves up.** Dashboard KPIs (Revenue, Orders, Avg. Order Value, Active Customers)
  and Analytics KPIs (Today's/Monthly Revenue, Receivables, Dead Stock, Inventory Value) animate from zero
  on first load with an ease-out curve — and re-animate correctly when async data arrives. Empty windows
  still show `—` with their reason; the count only runs on real figures.
- **Charts draw themselves.** Trend curves (revenue / orders / profit, current vs. previous period), peak
  hour curves and cash-flow bars now **draw in** stroke by stroke, fade in their areas, and grow bars in
  sequence — all on first paint, all disabled under `prefers-reduced-motion`.
- **Settings, rebuilt.** General tab split into focused columns (identity & thresholds left, compact
  references right); the Hardware tab got its own spine — Devices, Cash Drawer and Scan Sound side by side.
- **Banking, wired in.** Bank accounts become first-class citizens: inline management card, payment linkage,
  statements.
- **The vault opens (Super Admin only).** Historical purge with re-authentication, typed confirmation
  (`PURGE YYYY-MM-DD`), open-period protection, backup copy, audit event.
- **Product imagery, found.** Smart product image search (Open Food Facts, Open Beauty Facts, GTIN, cache,
  ranking, dedup) + bulk upload.

---

## 🧭 How Far Does the POS Get?

MIZANE POS is not one screen. It is a *journey* — and 1.5.0 walks the whole map:

1. **Boot** — branding, license check, setup, auth.
2. **Sell** — POS checkout, layouts 1/2/3, scanner mode, split payment, receipts, printing.
3. **Know** — dashboard KPIs, analytics, reports, CSV export.
4. **Keep** — inventory, batches, expiry, FIFO movement, purchasing, GRN, suppliers, payables.
5. **Serve** — customers, receivables, debts, account statements.
6. **Guard** — cash registers, sessions, reconciliation, admin force-close, audit.
7. **Trust** — licensing, backup/restore, sync engine, updates, audit trail.

Every step states its window. Every figure renders `—` + reason when the window is empty.

---

## 📸 Motion, Branding & Screenshots

- **Logo / mark:** `public/branding/mizane-pos-logo-mark.png`, `mizane-pos-logo.png`,
  `mizane-pos-logo-horizontal.png`, `mizane-pos-logo-horizontal-reversed.png`, app icons, SVG twins.
- **Boot animation:** `public/branding/Mizane POS Loading.gif` (+ borderless fix shipped in 1.5.0).
- **Screenshots (existing):** `public/screenshots/pos-checkout.png`, `public/screenshots/sales-receipt.png`,
  `public/screenshots/settings-license.png`.

> 📷 **More screenshots / captures:** additional imagery was not generated in this pass. Add captures
> manually to `public/screenshots/` and reference them here — suggested captures:
> Dashboard + first-load animation, Analytics trend draw-in, Cash register screen, Smart product image
> modal, Settings → Hardware.

---

## 📦 Artifacts of 1.5.0

- Installer: `MIZANE_POS_Setup_1.5.0.exe` (+ blockmap)
- Update feed: `latest.yml` → `v1.5.0`
- Full changelog: [commits on the releases repo](https://github.com/djabercheriet/Mizane-pos-releases/commits/v1.5.0)

## 🛟 Help & Feedback

- **Owner & developer:** **Djaber Cheriet** — [github.com/djabercheriet](https://github.com/djabercheriet)
- **Portfolio:** [portfolio.cherdhub.com](https://portfolio.cherdhub.com)
- **Feedback & issues:** open an issue against the source repository or reach the maintainer directly via GitHub.
- This section is kept with the owner's info intact — thank you for riding along with every release.

---


## Repository scope

This is the public distribution repository for MIZANE POS releases and customer-facing documentation. The development source code is maintained separately and is not published here. Downloading a release does not grant permission to redistribute, reverse engineer or otherwise use the application beyond the terms of its applicable license.

---

<p align="center"><sub>© MIZANE POS. All rights reserved unless a separate written license states otherwise.</sub></p>
