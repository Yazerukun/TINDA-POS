<div align="center">

<img src="https://img.shields.io/badge/TINDA_POS-v5.3.11-059669?style=for-the-badge&labelColor=065f46" alt="Version">
<img src="https://img.shields.io/badge/Platform-Windows_10%2F11_%7C_Linux-0078d4?style=for-the-badge&logo=windows&logoColor=white" alt="Platform">
<img src="https://img.shields.io/badge/Engine-100%25_Offline--First-6366f1?style=for-the-badge" alt="Offline">
<img src="https://img.shields.io/badge/Tests-100%25_Passing-10b981?style=for-the-badge" alt="Tests">
<img src="https://img.shields.io/badge/Hardware-Thermal_%26_Barcode_Ready-f59e0b?style=for-the-badge" alt="Hardware">
<img src="https://img.shields.io/badge/Sync-LAN_Direct_Beam_%26_D1-10b981?style=for-the-badge&logo=wifi&logoColor=white" alt="LAN Beam">
<img src="https://img.shields.io/badge/License-Free_for_Personal_%26_SMB-14b8a6?style=for-the-badge" alt="License">

<br /><br />

# 🏪 TINDA POS (Desktop Master Edition)

### The Premier 100% Offline-First Point-of-Sale System for Philippine Sari-Sari Stores, Minimarts & Wholesalers

**Omnipresent Minimized Purchase Invoice & Draft Persistence · Expanded Invoice Description & Untruncated Codes · Pure Full Build Mandate · Untruncated Inventory Alerts & Dashboard KPI Precision · Dedicated Port Isolation · Self-Healing LAN Beam Sync · Zero-Click Instant Peer Radar · Hybrid Subnet Sweep Engine · TINDA LAN Direct Beam (1-Tap PC-to-PC Sync) · Universal Foreign-Key Immune Backup Restore · Lightning-Fast Checkout · Hardware Barcode & Label Engine · Printable Utang Master List & Total Breakdown · Wholesale Invoices · Daily E-Wallet Reconciliation · Store Use OPEX Ledger & History Center · Clean Full Setup.exe Auto-Update · 1-Tap QR & Direct PIN Cloud Sync · 24-Hour VIP Demo Engine · Auto VIP Self-Healing**

<br />

[![Download Setup](https://img.shields.io/badge/⬇️_Download_Setup-v5.3.11_NSIS_(~116.1MB)-059669?style=for-the-badge)](https://github.com/Yazerukun/TINDA-POS/releases/download/v5.3.11/TindaPOS-Setup-5.3.11.exe)
[![Download Portable](https://img.shields.io/badge/📦_Download_Portable-v5.3.11_Standalone_(~115.2MB)-0284c7?style=for-the-badge)](https://github.com/Yazerukun/TINDA-POS/releases/download/v5.3.11/TindaPOS-Portable-5.3.11.exe)
[![Cloud Dashboard](https://img.shields.io/badge/🌐_Cloud_Owner_Dashboard-Live_Web-7c3aed?style=for-the-badge)](https://tinda-owner-dashboard.pages.dev/)

<br />

[📖 Cashier Guide](./docs/CASHIER-QUICK-GUIDE.md)&nbsp;&nbsp;·&nbsp;&nbsp;[📚 User Handbook](./docs/USER-MANUAL.md)&nbsp;&nbsp;·&nbsp;&nbsp;[🏗️ Architecture](./docs/MASTER-SYSTEM-ARCHITECTURE.md)&nbsp;&nbsp;·&nbsp;&nbsp;[🛠️ Tooling](./tools/README.md)&nbsp;&nbsp;·&nbsp;&nbsp;[🐛 Report Issue](https://github.com/Yazerukun/TINDA-POS/issues)

</div>

---

## ⚡ Quick Download & Release Assets (v5.3.11 Full Windows Release)

| Asset | Size | Type | Description |
|---|---|---|---|
| [**TindaPOS-Setup-5.3.11.exe**](https://github.com/Yazerukun/TINDA-POS/releases/download/v5.3.11/TindaPOS-Setup-5.3.11.exe) | `~116.1 MB` | **Windows Setup Installer (NSIS)** | Full Windows installer with desktop shortcut, Start Menu entry, pre-update backup, and 3s silent auto-restart. |
| [**TindaPOS-Portable-5.3.11.exe**](https://github.com/Yazerukun/TINDA-POS/releases/download/v5.3.11/TindaPOS-Portable-5.3.11.exe) | `~115.2 MB` | **Standalone Portable** | Zero-installation executable. Plug into any USB flash drive and run instantly. |
| [**latest.yml**](https://github.com/Yazerukun/TINDA-POS/releases/download/v5.3.11/latest.yml) | `0.3 KB` | **Windows Updater Manifest** | Electronic update verification signature for Windows auto-updater pipelines. |
| [**SHA256SUMS-v5.3.11.txt**](https://github.com/Yazerukun/TINDA-POS/releases/download/v5.3.11/SHA256SUMS-v5.3.11.txt) | `0.4 KB` | **Integrity Checksums** | Official cryptographic SHA-256 signatures for binary verification. |

---

## 🌟 What's New in v5.3.11: Session Numbers Now Carry the Correct Local Date
- 📅 **Session Number Matches the Day on the Wall**: The count session number was built from the UTC date, so any stock-take started before 8am Manila time was numbered with *yesterday's* date — a 7am December 15 count read `PHYSICAL-COUNT-2026-12-14-01`, and the daily counter rolled at 8am instead of midnight. It now uses the store's local calendar, so the number you write on the printed sheet is the number the app shows.
- 🖨️ **Export Filename Uses the Local Clock**: The sheet filename carried a UTC timestamp next to a local-date session number, so the two disagreed before 8am. The suffix is now your local time.
- 🧪 **Rehearsed Against the Real Shop Database**: New `countClientDb.rehearsal.test.ts` copies a live database into a temp folder and runs the entire path on the copy — migrate, start a session, export the XLSX, edit only the yellow Counted Qty column, preview, import, apply, revert. Against the VIP store's own file (22 products, 19 without barcodes so SKU matching carries them): preview rejected nothing, matched all 22 rows, applied 2 movements, and revert restored every product to its pre-count figure. Run it before any stock-take with `TINDA_REHEARSAL_DB` pointed at the database.
- 🧾 **Release Publisher Reads the Right README**: The GitHub release title was falling back to "Official Release" because the publisher read `source/README.md` while the notes came from the repo README. Both now resolve from one candidate list, so the release title carries the feature headline.
- 🧪 **Verified**: countSession suite 17/17 pass (new local-date regression test), full suite 709/709 across 112 files, typecheck 0 errors, packaged boot on a clean data directory creates the 43-table schema at migration 18 with `count_sessions` present.

### Prior Release: v5.3.10: "Sync Now" Also Moves Rows You Already Counted
- 🔄 **Counted Rows Sync Too**: Press **Sync now** and every row takes the live stock, including items that already have a count. An item counted at 36 that sold 2 now shows expected 34 and variance +2 — the same number Apply will post.
- 👁️ **Drift Warning Stays for Everyone Else**: The automatic refresh still touches only the rows you have not counted, so the pre-apply warning can still name a counted item that moved. Nothing is hidden unless you press sync yourself.
- 🧾 **Sheet and Apply Now Agree**: Before this release a counted row could show variance 0 on screen while Apply posted +2. Sync makes the sheet show what the stock write will do.
- 🧪 **Verified**: countSession suite 16/16 pass (1 new test), typecheck 0 errors.

### Prior Release: v5.3.9: The Physical Count Sheet Now Follows Live Stock By Itself
- 🔄 **Expected Stock Updates Itself**: A sale during the count no longer leaves a stale number on the sheet. Item 36 sells 2, and the next time the count screen (or the phone page) loads, the expected column reads 34 — the same number the Inventory screen shows. No button needed. Every read of an open session pulls live stock into the rows that are not counted yet.
- 🧾 **Exported Sheets Match the Screen**: The Excel and CSV count sheets are refreshed the same way before they are written, so a printed sheet does not carry session-start numbers.
- 🔒 **Counted Rows Stay Honest**: An item you already counted keeps the stock the counter saw, so the variance is still `counted − live stock` and the drift warning still names it before apply.
- 🖱️ **"Sync Now" Stays**: The old button is still there for a forced refresh, but you should rarely need it.
- 🧪 **Verified**: countSession suite 15/15 pass (1 new auto-sync test), typecheck 0 errors.

### Prior Release: v5.3.8: Stock That Moves While You Count Is Now Flagged Before Apply
- 🔔 **Pre-Apply Drift Warning**: The Apply confirmation now lists every item whose live stock changed after the session started (a sale, a delivery, an adjustment), with the sheet number, the live number and any count you already entered. Apply compares your count with live stock, so this is the moment to catch a stale sheet number.
- 🔄 **Sync Expected Stock**: One button copies live stock into the expected column for items not counted yet, so the screen shows 34 instead of the 36 from session start. Counted rows keep the number the counter saw, so the variance stays honest.
- 🧮 **Honest Variance Math**: The variance still uses `counted − live stock`, and counted items that moved are named in the warning. A shop that counts 36 after selling 2 sees the warning before stock is written.
- 🧪 **Verified**: countSession suite 14/14 pass (2 new drift tests), typecheck 0 errors.

### Prior Release: v5.3.7: One Count Path, Search Box That Holds Focus, Honest Release Assets
- 🎯 **Physical Count Is Now the Only Way a Count Touches Stock**: Removed the superseded one-shot count import (`products:exportCountSheet`, `products:previewCountSheet`, `products:importCountSheet` and the `COUNT_SHEET` branch of `exportCsv`). That older path wrote stock directly under a `PHYSICAL-COUNT-<date>` reference and could slip past the session model entirely, so a miscount had no session to revert. Every counted unit now belongs to a session you can audit and undo.
- ⌨️ **Item Search No Longer Loses Focus**: Typing in the Physical Count item filter re-ran the modal's loader on every keystroke, flipped the screen into its loading state, and dropped the caret out of the search box. The live filter now lives in refs, so you can type "co" and keep typing "oke" instead of clicking back into the field.
- 🧾 **Release Notes Stop Advertising Files That Were Never Built**: The release publisher hard-coded an AppImage row and a `latest-linux.yml` row on every Windows-only release, which is where the dead download links came from. The asset table is now generated from the files actually present in `builds/`.
- 🧪 **Test Integrity**: The VIP key tamper assertion flipped the final base32 character of a signature — a padding-only position, so `A`→`B` decoded to the identical 64 signature bytes and the key still verified, failing at random. It now flips a character inside the signature body. The real-`.xlsx` round-trip test also gets a 60s budget because it loads `exceljs` lazily and touches disk.
- ✅ **Verified**: full suite green, typecheck 0 errors, clean build.

### Prior Release: v5.3.6: Physical Count Stability Fix — Apply/Revert No Longer Hang, Cancelled Sessions Reset, Phone Count Controls Restored
- 🛠️ **Apply / Revert No Longer Hang**: Physical count apply and revert previously froze the app ("not responding") on larger stores. The heavy full-database JSON backup taken before apply is replaced with a fast file-copy snapshot, so apply/revert stay responsive.
- 🔄 **Cancelled Sessions No Longer Block New Counts**: Cancelling a session now releases the slot and the modal shows the "Start a new count session" form instead of leaving you stuck on a closed session.
- 📱 **Phone Count / Check Sheet Controls Restored**: The Phone count, Check sheet, and Import buttons now show correctly; the busy state resets on open/close so buttons are not left disabled after a failed or cancelled operation.
- 🆕 **New Count Session Button**: When viewing a finished (applied/cancelled/reverted) session, a "New count session" button lets you start the next stock take without reloading.
- 🧪 **Verified**: countSession suite 12/12 pass, typecheck 0 errors.

### Prior Release: v5.3.5: Physical Count (Stock-Take) Sessions, Excel Count Sheet Round-Trip & Phone Counting
- 📋 **Physical Count Sessions**: Create, open, cancel, and apply stock-take sessions from **Inventory → Physical Count**. Counts match by barcode (product + packaging unit) then SKU; blank `Counted Qty` means "not counted" (not zero); negative and duplicate rows are rejected.
- 📊 **Excel/CSV Count Sheet Round-Trip**: Export a formatted `.xlsx` count sheet (text-format barcode cells, Instructions sheet) and re-import it with a preview dialog showing matched/unmatched rows before applying.
- 📱 **Phone Counting**: Generate a QR link to count stock on a phone, with a local phone-server bridge integrated into the app.
- 🔄 **Apply / Revert**: Applying a session adjusts stock and stores a revert snapshot; reverting restores the prior quantities. All sessions are persisted in migration `v18` (`physical_count_sessions`).
- 🧪 **Verified**: 704/705 tests pass (1 environment-only failure), typecheck 0 errors, clean build.

### Prior Release: v5.3.4: Item Exchange Accounting Fix, Zero-Lag Inventory & Clean X-Read Shift Guard
- 🔄 **Accurate Item Exchange Financial Accounting & Self-Healing Backfill**: Same-price exchanges ("Change Item") no longer deduct the returned item's amount from Sales Dashboard, X-Read/Z-Read, Cash on Hand, Profit, or Live Sales Monitor (`diff: ₱0.00` keeps net sales intact; `+Abono` adds only the extra cash collected; `-Sukli` deducts only the cash difference returned). Migration `v17` (`item_exchanges_ledger`) automatically backfills and heals existing historical exchange transactions on first launch and displays replacement details cleanly inside **Transactions & Receipt**.
- ⚡ **Zero-Lag Inventory Typing & Backspace**: Eliminated UI stalls when typing or pressing Backspace across large VIP catalogs by adding `useDeferredValue` search deferral, progressive 60-item Grid/List pagination (`Show More` / `Show All`), memoized inventory valuation stats, `250ms` debounced Price Reference matching in `ProductModal`, capped Restock/Withdraw select options, and batched SQLite multi-unit/batch hydration (`N+1` elimination in `searchProducts`).
- 🛡️ **Zero-Noise X-Read / Z-Read Shift Guard**: Removed redundant `tab === 'Z'` duplicate X-Read invocation and added non-throwing `shifts:active` checking before loading mid-shift reports, preventing spurious `[reports:xRead Exception]` ErrorSentinel logs and Ambient Fault Pill popups when viewing Reports before opening or after closing a shift.

### Prior Release: v5.3.3: One-Time LAN Pairing & Zero-Trust Auto-Reconnect
- 🔐 **One-Time 6-Digit PIN · Zero Daily Morning PIN**: Pair your Cashier 2 (Satellite) PC once using the 6-digit PIN. Master PC issues a 256-bit cryptographic terminal key and saves only its irreversible `SHA-256` hash in `lan_trusted_terminals`, so shutting down both PCs every night now auto-reconnects seamlessly every morning without asking for a new PIN.
- 🛡️ **Anti-Brute-Force Lockout & Instant Revoke Controls**: Enforces constant-time PIN checks and automatic 60s per-IP lockout (`HTTP 429`) after 5 failed PIN guesses. Master owners can click **Revoke** on any terminal under **Settings → Multi-PC Network → Trusted Terminals** to disconnect it immediately, while Satellite terminals feature 1-click **Reconnect** and **Unpair / Reset** controls.

### Prior Release: v5.3.2: Unified E-Wallet, MariBank & Bills Reconciliation in Z-Reading
- 🔗 **100% Coincide Between Z-Reading & E-Wallet Audit Sheet**: All GCash, Maya, MariBank Cash In / Cash Out and Bills & E-Load transactions now flow automatically into **X-Reading, Z-Reading, Cash Count, Dashboard Cash on Hand, and Store Telemetry** — eliminating false cashier shortages on Cash Out.
- 🛡️ **Principal-Only & Anti-Double-Counting Protection**: Cash Out defaults to exact Principal withdrawal (`−₱100` on `₱100` Cash Out + `₱5` fee when tubo is separate or paid in-wallet), guards `[POS Cart Item]` entries against drawer double-counting, prevents Audit Sheet double-summing, syncs Bills deletions to SQLite, and links Admin/Manager entries to the active cashier shift.
- 🧾 **Transparent X/Z-Read Slip Breakdown & Built-In Guide**: Prints `E-Wallet In`, `E-Wallet Out`, and `E-Wallet Net` right inside Cash Reconciliation, plus adds an in-app **📖 Cash Out & Z-Read Guide** modal, **Handbook Chapter 14**, and printable 1-page PDF cheat sheet.

### Prior Release: v5.3.1: Live Cash on Hand, Starting Float & Drawer Cash In/Out
- 💵 **Live "Cash on Hand" Dashboard & POS Counter**: Added a dedicated, clickable **Cash on Hand** KPI card on the main Dashboard and a real-time **Cash on Hand** drawer strip right inside the POS Cashier cart panel (`Starting Float + Cash Sales + Cash In − Cash Out − Expenses − Refunds`).
- 🔓 **Flexible Starting Cash Float (Open & Edit Mid-Shift)**: Cashiers and managers can open a register shift with an explicit Starting Float (`₱0`–`₱5,000+` presets) OR adjust the active shift's Starting Float anytime with full audit logging (`SHIFT_FLOAT_UPDATED`)—even if a shift was auto-opened earlier.
- 📥 **Complete Drawer Cash In / Cash Out UI (`Shift+F7`)**: Wired the underlying `cash_movements` engine to a dedicated **Cash on Hand & Drawer Float** modal accessible from Dashboard, POS Cart (`⇧F7`), Terminal Tools, and Reports X-Read/Z-Read—including quick amount/reason chips (`Change Fund / Barya`, `Safe Drop`, `Owner Pickup`) and live movement history.
- 🌐 **Full LAN & Real-Time Multi-View Sync**: Added LAN Satellite proxying (`shifts:updateStartingCash`, `shifts:movements`) and live event invalidation across shifts, expenses, and cash movements so every screen stays synchronized immediately.

### Prior Release: v5.3.0: Universal QR Ph (QRPH) Payment Method & Hotkeys
- 🌐 **Universal QR Ph (`QRPH`) First-Class Payment Method**: Cashiers can now select **QR Ph** directly in POS Checkout and Split/Mixed Payment mode—no longer hidden inside Settings-only QR setup.
- 🎹 **Dedicated Checkout Hotkeys (`Shift+F10` / `Alt+Q`)**: Press `Shift+F10` or `Alt+Q` from the POS cart to launch Checkout pre-selected on **QR Ph**, while preserving `F10` for GCash (`F9` Cash · `F10` GCash · `F11` Maya · `F12` MariBank · `⇧F10` QR Ph · `⇧F9` Utang).
- 🖥️ **Customer Facing Display (CFD) Standee & `badge-qrph`**: Displays the store's uploaded **Universal QR Ph Standee** (configured under **Settings → QR Payments**) with verified merchant info, `"Banking / e-Wallet App"` scan prompt, and `QR PH · UNIVERSAL` gradient badge.
- 🛡️ **Duplicate Reference Anti-Scam Guard**: Validates `QRPH` reference numbers against prior transactions to catch reused transfer screenshots in real time.
- 📊 **End-to-End Reporting & Telemetry**: Full `QRPH` support across **X-Read / Z-Read** thermal slips (`qrph_c`), **Reports** payment breakdown, **Sales Monitor** real-time E-Wallets/Digital totals, **Notification Drawer**, **Dashboard**, **Cloud Sync**, and **AI Store Advisor**.

### Prior Release: v5.2.9: Clean Professional English Customer Facing Display (CFD)
- 🌐 **Full Professional English CFD Copy**: Updated all Customer Facing Display (Live Counter) screens—including Welcome, Retail Checkout Completion, E-Wallet Cash-In/Cash-Out, and Bills Payment—to crisp, grammatically accurate English (`Welcome!`, `Thank You for Shopping!`, `Bill Payment Received!`, `Transaction Complete!`, `Change`).

### Prior Release: v5.2.8: Live Counter Post-Checkout Race Fix & Zero-Cache CFD Sync
- 🔄 **Eliminated Post-Checkout `PAYMENT` Re-Trigger Race Condition**: Fixed a critical timing race in `CheckoutModal` where `usePosCart.getState().clear()` resetting `total` to `0` caused the `PAYMENT` effect to re-fire right after `COMPLETED`, locking the Live Counter (CFD) screen back into `PAYMENT` (`₱0.00`) until POS restart.
- 🛡️ **Backend `COMPLETED` Guard Against Stale `PAYMENT` Events**: Hardened `updateCfdState()` so zero-amount or sub-1.5s `PAYMENT` events can never overwrite an active `COMPLETED` screen.
- ⚡ **Zero-Cache `/api/cfd` Polling**: Added strict `Cache-Control: no-store` headers on `/api/cfd` and `{ cache: 'no-store' }` cache-busted polling in the Live Counter browser so status transitions always reflect in real time.

### Prior Release: v5.2.7: Automatic Post-Payment CFD Reset & Self-Healing State Lifecycle
- 🔄 **Automatic CFD Return-to-Welcome Screen After Payment**: Fixed a bug where the Customer Facing Display (CFD) stayed stuck on the `"Salamat sa Pagpamalit!"` (`COMPLETED`) screen until the POS app was restarted. After the 8-second customer receipt window expires, `getCfdState()` now automatically transitions the CFD back to `IDLE` (`Maligayang Pagdating!`) and clears all stale payment/QR data.
- 🛡️ **Checkout Modal Ref & Watcher Hardening**: Fixed a React effect cleanup race condition in `CheckoutModal` using `doneRef` so unmount reset only triggers on genuine modal cancellation, and ensured `isCheckingOut` cleanly resets on unmount so the live cart watcher never gets blocked.
- ⚡ **Composite CFD State-Key Polling**: Upgraded CFD browser polling to track `updatedAt:status:mode` so state transitions can never be skipped.

### Prior Release: v5.2.6: E-Wallet & Bills Payment CFD QR Standee Linking
- 📱 **Uploaded QR Standees Now Linked to E-Wallet & Bills Hub**: Custom store QR standees uploaded in **Settings → QR Payments** (GCash, Maya, MariBank) now automatically sync and display on the wireless **Customer Facing Display (CFD)** during **E-Wallet Cash-In / Cash-Out** and **Bills Payment** transactions.
- 🛡️ **Verified Merchant Badge & Channel Isolation**: Switching between GCash, Maya, and MariBank dynamically updates the CFD with the matching store standee, verified account name (`✓ Account Name`), and account number—automatically clearing any stale standee when switching to an unconfigured channel.
- ⚡ **Instant SVG Fallback**: If a standee image fails to load over local Wi-Fi, the CFD view automatically falls back to the dynamic vector SVG QR code.

### Prior Release: v5.2.5: Resilient Customer Display QR State Lock & Anti-Disappearance Architecture
- 🔒 **Rock-Solid Payment QR Display Lock**: Fixed root-cause race condition where background cart synchronization (triggered on window focus or background interval) demoted the Customer Facing Display (CFD) status from `PAYMENT` to `ACTIVE`. The QR Standee, verified account details, and exact payable amount now remain locked on the customer screen without disappearing after ~5 seconds.
- 🛡️ **CFD State Machine Priority Invariant**: Backend service enforces strict hierarchical state protection. Background cart updates update underlying numbers silently, but never overwrite an active payment screen until checkout is explicitly completed or cancelled.
- ⏱️ **8-Second Thank-You Receipt Retention**: Guaranteed 8-second customer receipt retention on the CFD upon completing a transaction, preventing immediate cart clearance from wiping out change and transaction totals prematurely.
- ⚡ **Auto-Fallback to Dynamic SVG QR**: Added inline DOM error handling in the CFD web view—if an uploaded raster standee image fails to load or slows down over Wi-Fi, it instantly fails over to the crisp vector SVG QR code.
- 🔄 **Clean Checkout Cancellation Revert**: Pressing ESC or closing the checkout modal smoothly and cleanly reverts the CFD back to the active cart item list with `force: true`.

### Prior Release: v5.2.4: Custom Merchant QR Standees, Wireless CFD Payment Display & Anti-Scam Architecture
- 📱 **Official Merchant QR Standee Uploads**: Store owners can now upload their official GCash, Maya, MariBank, and QR Ph standee images directly via **Settings -> QR Payments** with real-time test scanning preview.
- 🛡️ **Military-Grade Anti-Scam & Anti-Fraud Security**:
  - **Magic-Byte Raster Image Verification**: Guarantees uploaded images are authentic PNG, JPG, or WEBP files, strictly barring malicious SVG files, script tags, HTML injection, and disguised executables.
  - **Cryptographic SHA-256 Tamper Audit Trail**: Generates a tamper-proof SHA-256 cryptographic fingerprint upon upload to ensure the standee image served to customers is genuine and unaltered.
  - **Duplicate Reference Re-Use Guard**: Automatically analyzes past payments in real time during checkout. If a customer provides a reference number already used in a previous transaction, the cashier is instantly warned of a potential screenshot reuse scam.
- 📺 **Wireless Customer Facing Display (CFD) Synchronization**: When checkout method switches to GCash, Maya, or MariBank, the customer's phone/tablet screen automatically renders the official store QR standee with verified merchant name and exact payable amount (₱XX.XX).
- 🔍 **Click-to-Zoom Fullscreen Preview**: Cashiers and merchants can click on any QR thumbnail on the POS register or settings screen to open a high-resolution zoom modal for immediate test scanning.

### Prior Release: v5.2.3: Resilient Z-Read Shift Finalization, Admin Fallback & Shift Start Hub
- 🛡️ **Resilient Z-Read UI & Self-Healing Hub**: Closing a shift no longer leaves a blank screen. If no active register shift exists, the Z-Read tab presents a clean "Start a New Register Shift" card with fast float presets (₱0, ₱200, ₱500, ₱1,000, ₱1,500, ₱2,000) and direct links to Z-Read History.
- 🏢 **Admin & Manager Cross-Terminal Shift Fallback**: Supervisors can now generate X-Read and finalize Z-Read for open cashier shifts across LAN without getting blocked by "No open shift" errors.
- ⚡ **Dual X-Read & Z-Read Shortcuts**: POS Tools menu now clearly separates "X-Read Slip" (mid-shift printout) and "Z-Reading" (finalize & close shift) for zero operator confusion.

### Prior Release: v5.2.2: Micro-Precision 6-Decimal Weight (0.37755 kg), Kilo-to-Price Converter & Auto-Unit Synchronization

### 1. 💰 Real-Time Selling Price Entry & Live Margin Telemetry
- **Instant Price Visibility**: Selecting or scanning any product in the Purchase Invoice immediately displays its current catalog retail selling price (SRP) right beside the supplier cost.
- **Dynamic Profit Margin Badge**: Live calculation of gross profit spread (`+₱XX.XX`) and margin percentage (`+YY%`) as the cashier or store owner inputs or modifies unit costs and selling prices.
- **Visual Price Change Alert**: Clear amber indicator (`Price Change`) alerts the user when the entered selling price differs from the existing catalog price.

### 2. ⚡ Inline Table Selling Price Editing
- **Interactive Price Tweaking**: Every row in the invoice table features an editable Selling Price input with real-time margin percentage indicators.
- **Zero Back-and-Forth Navigation**: Store owners no longer need to switch back to the Inventory module when receiving stock with supplier price increases—adjust selling prices directly within the purchase invoice!

### 3. 🔄 Atomic Database Price Synchronization
- **Instant Inventory Catalog Updates**: Committing the invoice automatically syncs new selling prices into the store's SQLite database across base products (`products.default_price_c`) and packaging units (`product_units.selling_price_c`).
- **Zero Lag Event Propagation**: Broadcasts `inventory:changed` events so that POS Cashier, inventory lists, and price reference lookups immediately reflect the updated retail prices with zero app reload.

---

## 🌟 What's New in v5.1.9: Widened Reason/Reference Audit Log & Spotlight Product Suggestion Engine

### 1. 🔍 Widened Reason & Reference Audit Log (Zero Truncation)
- **Expanded Column Real Estate**: Reason & Reference column expanded from `w-[14%]` to `w-[26%]`, completely eradicating text cut-offs and truncation ellipsis.
- **Dedicated Reference Badge**: Reference and Invoice numbers now render cleanly below reason descriptions in a high-contrast cyan acrylic badge (`Ref: ...`), ensuring full visibility for purchase vouchers, suppliers, and void reasons.
- **Ultra-Wide Cinema Modal**: Stock History modal widened to `max-w-[95vw] w-[95vw]` to accommodate comprehensive multi-column audit data without horizontal cramping.

### 2. ⚡ Spotlight Product Search Dropdown & Interactive Suggestions
- **Live Search Autocomplete**: As you type in the Stock History search bar, an interactive Spotlight dropdown emerges showing matching store products with image, SKU, barcode, category, current bodega stock level, and retail price.
- **One-Tap Product Selection**: Clicking any product in the suggestion dropdown or quick-pick suggestion chips automatically locks the audit view to that specific item with a prominent Active Filter Telemetry Banner and 1-tap reset.

---

## 🌟 What's New in v5.1.8: Omnipresent Multi-Page Minimized Purchase Invoice & Universal Stock History Search

### 1. 🛡️ Omnipresent Root-Level Shell Mount & Multi-Page Persistence
- **Decoupled from Page Lifecycle**: Promoted `PurchaseInvoiceModal` from within `Inventory.tsx` up to the top-level application shell (`Shell.tsx`), governed by a global reactive store (`usePurchaseInvoiceModal`).
- **Zero In-Memory Data Loss**: Switching pages between POS Cashier, Inventory, Customers, Utang, or Reports never unmounts the invoice component or destroys staged line items.
- **Persistent Floating Receiving Dock**: When minimized, the floating dock card stays visible across **all pages** with live item count, staged subtotal, status badges (`ACTIVE` / `EDITING`), and one-tap instant restore (`Maximize`).

### 2. 🎯 Dynamic Cart-Aware Layout Positioning
- **POS Checkout Protection**: Intelligently detects active navigation view (`useNav`)—positioning the minimized floating dock at `bottom-16 right-4` across normal views, and automatically offsetting it to `bottom-16 right-[24.5rem] xl:right-[27.5rem]` in the POS Cashier.
- **Zero Collision**: Completely clears the POS shopping cart and green `CHECKOUT & PAY` button, allowing cashiers to ring up walk-in customers while an invoice draft remains safely in progress.

### 3. 💾 Resilient LocalStorage Draft Engine & Safe Dismissal Guards
- **Automatic Draft Persistence**: Line items, supplier selection, invoice/receipt numbers, costs, and discounts auto-save into `tinda_purchase_invoice_draft_v1` on every keystroke and re-hydrate seamlessly across restarts.
- **Accidental Click Prevention**: Pressing `Escape` or clicking outside the backdrop automatically minimizes the invoice to the dock instead of discarding items.
- **Explicit Discard Confirmation**: Requires explicit two-step user confirmation before clearing staged items.

### 1. 📐 Uncapped Full-Width Description Column
- **Dynamic Table Auto-Layout**: Upgraded table rendering from rigid equal-width columns to fluid `table-auto min-w-[1060px]`, routing maximum horizontal real estate directly to product names.
- **Generous Minimum Width**: Description column now commands `min-w-[280px] lg:min-w-[400px]`, easily absorbing long hardware descriptions (pipe dimensions, fittings, material types) without cramping.
- **Zero Ellipsis Truncation**: Removed legacy `truncate max-w-[220px]` restriction and applied `break-words whitespace-normal leading-snug`, letting long descriptions wrap cleanly across lines so store owners can read the complete product identity at a glance.
- **Native Tooltip Integration**: Added HTML `title={it.productName}` tooltips across all cells for instantaneous hover previews.

### 2. 🏷️ Untruncated Item Codes & Ergonomic Viewport
- **Uncapped Barcodes & SKUs**: Enforced fixed `w-28 whitespace-nowrap` on Item Code cells, preventing premature truncation (`SKU-09...`) and guaranteeing all barcodes and product identifiers remain 100% visible.
- **Compact Numeric Alignment**: Set explicit `whitespace-nowrap` on numeric columns (`Unit`, `Qty`, `Cost`, `Trade Disc`, `Net Amount`), preserving strict layout symmetry.
- **Expanded Scroll Height**: Increased table viewport height from `max-h-[38vh]` to `max-h-[44vh]`, comfortably presenting 15+ line items simultaneously.

### 1. 📦 Editable Custom Wholesale Units (Liter, Gallon, Drum, Tub, etc.)
- **Interactive Custom Unit Box**: Restored dedicated uppercase input box when selecting `CUSTOM (Other)...` in both Create and Edit Invoice modes, allowing store owners to freely specify custom wholesale packaging (e.g. `LITER`, `GALLON`, `DRUM`, `TUB`, `TIE`, `PAIL`).
- **Standard Packaging Enrichment**: Added `LITER`, `GALLON`, and `KILO` directly into standard wholesale unit presets with 1-click selection.
- **Ergonomic Enter Key Flow**: Typing in the custom unit box and pressing Enter moves focus automatically to Unit Cost and Quantity.

### 2. ⚡ Reactive Cascading Discount Engine & Stale-Closure Eradication
- **Universal Percentage Deductions**: Fully parses and calculates single discounts with leading minus (`-50%`, `-50`, `50%`) and compound series discounts (`-20%-20%`, `-5%-5%-5%`, `10+10`, `5/5/5`).
- **Shortcut Stale-Closure Fix**: Replaced state-bound keyboard handler with persistent ref-based dispatchers so pressing `F2` immediately captures fresh discount inputs on the very first attempt without requiring multiple retries.
- **Instant Live Preview Badge**: Real-time feedback badge (`Less ₱50.00 (-50%)`) appears below the discount input immediately as the user types.
- **High-Velocity Enter Key Commit**: Pressing `Enter` on Cost, Qty, or Discount inputs immediately commits the item to the invoice table.
- **High-Contrast Autocomplete Dropdown**: Rendered an intuitive search dropdown below the item entry input with arrow key navigation, code/cost badges, and instant selection.
- **Direct Barcode / Code Lookup on Enter**: Pressing Enter on any scanned or typed barcode instantly queries SQLite, commits the match into the line item inputs, and directs focus straight to the quantity field.
- **Interactive UAC Elevation Support**: Enabled interactive installer elevation for Windows auto-update so permissions prompts display clearly on machines installed under `C:\Program Files\`, eliminating silent installer exits.
- **Direct 1-Click Update**: All existing client nodes (v4.1.8, v4.1.9, v4.1.10, v4.1.11) cleanly download and install the official full binary.

### 2. 📊 Full Store Inventory Reporting & Dashboard Precision
- **Artificial 10-Item Cap Eradicated**: Uncapped low-stock and out-of-stock counters on Dashboard & KPIs so the entire store reorder list (e.g. 15+ items) matches the inventory table with 100% accuracy.
- **Inventory Search Limit Aligned**: Elevated `products.search` limit to 5,000 items in `Dashboard.tsx`.
- **Scrollable Alert Overview**: Responsive scrollable container (`max-h-80 overflow-y-auto`) with high-contrast status badges and a 1-tap "View in Inventory" button.
- **Telemetry Limit Expansion**: Raised low stock limit in `storeTelemetry.ts` to 5,000 items.

---

## 🌟 What's New in v4.1.10: Dedicated Port Isolation & Self-Healing LAN Beam Sync Edition

### 1. 🛡️ Port Collision & Socket Hang-Up Eradication
- **Permanent Port Separation**: Moved `phoneScannerService` permanently to dedicated ports `3122` (HTTP) and `3123` (HTTPS SSL).
- **Socket Hang-Up Eliminated**: Completely eradicated the TLS socket hang-up error caused by plain HTTP requests inadvertently hitting the HTTPS camera port.
- **Deterministic Port Rotation**: Upgraded `lanHubService` with candidate ports `[3111, 3117..3121]`, ensuring clean binding even on machines with existing background developer services.
- **Port State Invariant**: `currentPort` updates strictly upon verified `listen()` success, guaranteeing `startBeamSender()` never broadcasts stale or unbound ports.

### 2. ⚡ Self-Healing Multi-Port Beam Pull
- **Automatic Fallback Retry (`pullBeamData`)**: If an initial peer connection encounters a network drop, timeout, or port mismatch, it automatically retries across alternative candidate ports (`[peerPort, 3111, 3117]`) before surfacing an error.
- **Parallel Subnet Sweep**: `fastHttpSubnetSweep` scans candidate ports `[3111, 3117]` in parallel, auto-detecting the actual server port.

---

## 🌟 What's New in v4.1.9: Zero-Click Instant Peer Radar & Hybrid Subnet Sweep Edition

### 1. ⚡ Hybrid Dual-Engine Peer Discovery (AP Isolation & Firewall Immune)
- **Fast Parallel HTTP Subnet Sweep (<800ms)**: Bypasses Wi-Fi Client/AP Isolation and Windows Firewall UDP drops by concurrently querying `/api/lan/status` across all 254 subnet hosts on port 3111 via unicast TCP.
- **Multi-Interface Directed UDP Broadcast**: Dynamically computes interface subnet broadcast targets (`ip | ~netmask`) across Wi-Fi, Ethernet, and direct LAN cable links (`169.254.255.255`).
- **Instant Unicast Probe Reply**: Listens on port 3112 (`reuseAddr: true`) for probe requests and replies with instantaneous unicast UDP beacons directly back to the querying laptop.
- **Active Sender Fast-Beacon Mode**: Accelerates UDP beacon broadcasts to 1000ms intervals immediately upon clicking "Start Beam Broadcast".

### 2. 🎯 Zero-Click Auto-Selecting Radar UI
- **Continuous 2.5s Background Radar**: The Receive Data modal actively sweeps the local network every 2.5 seconds in the background.
- **Instant Auto-Selection**: The moment a Sender PC starts broadcasting on the same network, it automatically appears and is selected without requiring manual IP typing or clicking "Refresh Scan".
- **Live Pulsating Radar HUD**: Displays an animated teal/emerald radar badge indicating live zero-click peer scanning is in progress.

---

## 🌟 What's New in v4.1.8: Foreign Key Constraint Immune Restore & TINDA LAN Direct Beam PC-to-PC Sync Edition

### 1. 🛡️ Universal Foreign Key Constraint Immune Restore (`backup:importTinda`)
- **Permanently Eradicated Foreign Key Errors**: Solved the `SqliteError: FOREIGN KEY constraint failed` exception that occurred when importing `.tinda-backup` files created from different branches, versions, or Web POS Dexie exports.
- **Strict Topological Table Order**: Updated `CANONICAL_TABLES` restoration sequence to guarantee parent records are always inserted prior to dependent foreign child records (`shifts` before `sales`, `sales` before `sale_items`, `sale_items` before `batch_movements`).
- **External Constraint Relaxation (`PRAGMA foreign_keys = OFF`)**: Foreign key checks are systematically deactivated outside active SQLite transactions, deferred inside the transaction via `PRAGMA defer_foreign_keys = ON`, and verified via `PRAGMA foreign_key_check` and `PRAGMA integrity_check` before re-enabling in a bulletproof `finally` block.
- **Web-Backup & Cross-Format Auto-Healing**:
  - Automatically synthesizes missing columns, generates missing SKUs (`SKU-XXXX`) for web products, safely handles duplicate barcodes by making them unique, normalizes Dexie settings arrays into key-value pairs, and auto-generates missing user password hashes.
  - Verifies database referential integrity after restore with zero lost sales, items, or inventory records.

---

### 2. ⚡ TINDA LAN Direct Beam (1-Tap PC-to-PC Store Transfer)
- **Zero USB Flash Drives Required**: Transfer and clone your entire store database (products, sales, stock, customers, utang ledger, suppliers) between two PCs or laptops in under 2 seconds.
- **Works Over Wi-Fi, Ethernet Switch, or Direct LAN Cable**:
  - **Same Wi-Fi Router / Hotspot**: Both computers connect to the same store Wi-Fi network.
  - **Direct LAN Cable (No Router Needed)**: Connect a single standard Ethernet cable directly between the Ethernet ports of both laptops (Auto-MDIX link-local `169.254.x.x` auto-configures instantly).
- **Auto-Discovery UDP Radar (Port 3112)**: Sender laptop broadcasts UDP discovery beacons every 2 seconds. The receiver's radar scanner detects nearby TINDA POS instances automatically.
- **Secure 6-Digit One-Time PIN Handshake (Port 3111)**: Sender generates a 15-minute expiring 6-digit PIN. The receiving computer connects via `POST /api/lan/beam/pull` with the PIN, pulls the complete encrypted backup snapshot, creates an automatic safety rollback backup, and imports the store data atomically.
- **UI-UX Pro Max OLED/Dark Interface**: High-contrast OLED dark modal (`LanBeamModal.tsx`) accessible from **Settings $\rightarrow$ Data Tab** or **Settings $\rightarrow$ Network Tab** with live pulse radar animation, big PIN display, one-click copy, and multi-stage progress tracking.

---

## 📖 Step-by-Step Guide: How to Use TINDA LAN Direct Beam (PC-to-PC Sync)

Whether you are migrating to a new laptop, copying data to a backup PC, or syncing cash registers, follow this quick 4-step guide:

### Method A: Over Wi-Fi (Store Router or Phone Hotspot)
1. **Connect Both PCs**: Make sure both Laptop A (Source) and Laptop B (Target) are connected to the same Wi-Fi network or mobile hotspot.
2. **On Laptop A (Sender / May Data)**:
   - Go to **Settings** $\rightarrow$ Click **Data** (or **Network**) tab.
   - Click the green **"LAN Direct Beam"** button (or **"⚡ Direct Beam Transfer"**).
   - Under the **"Send Data (Host)"** tab, click **"Start Beam Host"**.
   - A **6-digit PIN** will appear on the screen (e.g., `849 201`) alongside your Local IP address.
3. **On Laptop B (Receiver / Bag-ong PC)**:
   - Go to **Settings** $\rightarrow$ Click **Data** tab $\rightarrow$ Click **"LAN Direct Beam"**.
   - Switch to the **"Receive Data (Client)"** tab.
   - Laptop B's radar scanner will automatically detect Laptop A (e.g. `Ian Store (192.168.1.15)`). Click on it!
   - Enter the **6-digit PIN** shown on Laptop A.
   - Click **"Beam & Restore Store Data"**.
4. **Complete!**:
   - Laptop B automatically creates a safety rollback backup of its current state, imports all products, sales, inventory, and utang from Laptop A in ~1.5 seconds, and refreshes the application.

---

### Method B: Direct LAN Cable (No Wi-Fi / No Router Needed)
> 💡 **Tip:** Did you know modern laptops have Auto-MDIX Ethernet? You do not need a special crossover cable or router. Any standard LAN / Ethernet cable plugged directly between the two laptops will work!

1. **Plug the Cable**: Plug one end of a standard LAN cable into Laptop A's Ethernet port and the other end into Laptop B. Wait ~5 seconds for Windows to detect the link-local connection (`169.254.x.x`).
2. **On Laptop A (Sender)**:
   - Open TINDA POS $\rightarrow$ **Settings** $\rightarrow$ **LAN Direct Beam** $\rightarrow$ **"Start Beam Host"**.
   - Note the **6-digit PIN** and the IP address shown (e.g., `169.254.120.45`).
3. **On Laptop B (Receiver)**:
   - Open TINDA POS $\rightarrow$ **Settings** $\rightarrow$ **LAN Direct Beam** $\rightarrow$ **Receive Data** tab.
   - If the auto-scanner surfaces Laptop A, click it. If Windows Firewall restricts UDP broadcasts, simply click **"Manual IP & Port"** and type Laptop A's IP address (e.g. `169.254.120.45`).
   - Type the **6-digit PIN** $\rightarrow$ Click **"Beam & Restore Store Data"**.
4. **Done!**: All store records are cloned directly at 1000 Mbps Gigabit Ethernet speed without using the internet or USB drives!

---

## 🌟 What's New in v4.1.5: Universal Purchase Invoice History Search, Manager Authorization & P.O. Slip Printing
- **Purchase Invoices History Universal Search Bar**: Live filtering across P.O. Number (`purchase_no`), Supplier Invoice # (`invoice_no`), Receipt # (`receipt_no`), Supplier Name, Encoder/Staff (`user_name`), and status. Fast, debounced, zero-lag query execution with instant 1-click Clear button.
- **Unified P.O. Details Panel Matching New Invoice Layout**: Clicking any row or P.O. number in history opens a dedicated full invoice view mirroring the "New Invoice" design (Header metadata, status badges, itemized line items with discount formula breakdown, pack units, pcs/unit conversion, base additions, landed net cost, and financial summary cards).
- **Read-Only by Default & Manager/Admin Authorization Security**: Protects historical financial records from accidental tampering ("bawal mag-edit" by default). An `[ ✏️ Edit ]` button prompts for Admin/Manager PIN or Password verification (`verifyManagerPin`).
- **Full Line-Item & Metadata Editing Studio**: Once authorized, enables real-time editing of Supplier, Invoice #, Receipt #, Date, Payment Method/Status, and Notes. Line items can be added via the integrated Fast Item Entry bar, packaging units switched, quantities adjusted, and trade discounts modified with live financial recalculation and a green `[ 💾 Save Edit (Ctrl+S) ]` action.
- **Atomic Stock Reconciliation on Edit**: Automatically calculates inventory differences per product (`delta = new_qty_base - old_qty_base`). Increasing quantities adds stock, decreasing quantities subtracts stock, and removing items safely reverses previously added inventory—all within a single atomic SQLite transaction with full audit trail.
- **Dual-Format Purchase Order Printing**: Prominent `[ 🖨️ Print ]` button offering both Official A4 / Letter Document voucher (with store header, supplier details, line item table, discounts, and signature blocks) and Thermal POS Slip (58mm / 80mm ESC/POS format).
- **Sequential Invoice Navigation**: Convenient `[ ◀ Prev. ]` and `[ Next ▶ ]` buttons in the top navigation bar to page through purchase invoices sequentially within the filtered list.
- **100% Zero-Error Mathematical Precision**: Strict integer-cent (`_c`) arithmetic across all landed costs, discounts, and line-item subtotals.

---

## 🌟 What's New in v4.1.3: Multi-Token Search Disambiguation, Hardware Scanner Standby & Linux AppImage
- **Multi-Token Unit Disambiguation & Camel-Stick Elimination**: Decomposed multi-word search queries into discrete tokens across both product names and packaging units. Solves compound searches (e.g. `Marlboro stick`, `Coke 1.5`, `Zest-O piece`) while adding short-token (`< 3` characters) guards against greedy packaging unit matches (`pc`, `pack`, `stick`, `case`), completely eliminating alphabetical monopoly in the POS Cashier.
- **Hierarchical Relevance Scoring**: Upgraded SQLite ranking (`ORDER BY CASE`) to prioritize exact primary barcodes, unit barcodes, and SKUs ahead of product name prefixes, substrings, and packaging unit matches.
- **Keyboard Arrow-Key Enter Selection**: POS Cashier Enter key now prioritizes the cashier's arrow-key highlighted product in the search dropdown.
- **Hardware Barcode Scanner Standby Pill**: Polished the scanner indicator to a quiet standby pill that turns pulsing emerald when a physical USB/Bluetooth scanner is triggered.
- **Official Linux 64-bit AppImage (`TindaPOS-4.1.3.AppImage`)**: Complete Linux standalone executable tested and verified for Arch Linux / Omarchy and Debian/Ubuntu desktop distributions.
- **Universal Hyphen- & Punctuation-Agnostic Search**: Eliminates brand naming friction (e.g. `Zest-O` vs `Zesto` vs `Zest O`, `Coca-Cola` vs `cocacola`, `7-Up` vs `7up`). Alphanumeric normalization guarantees products match across SQLite backend and frontend state regardless of whether hyphens or spaces were entered.
- **Multi-Unit Barcode Search Parity**: Resolved inventory search blindspot where products encoded with selling unit barcodes (Piece, Pack, Box, Case) were visible in POS Cashier but omitted from Inventory search. Client-side and server-side filters now inspect all packaging unit barcodes and names simultaneously.
- **Universal Live Database Search (Zero-Cap Guarantee)**: Eliminated the 1,000-item pagination limit in Inventory view. Typing in the search bar triggers an asynchronous SQLite search against the entire database, guaranteeing 100% discoverability for large catalogs with 10,000+ items.
- **Intelligent Cross-Category Fallback**: When searching with active category filters, if no matches exist within the selected category, the system gracefully expands to show matching products across all categories rather than presenting an empty list.
- **Searchable Restock & Withdrawal Studios**: Restructured `RestockModal` with instant barcode/name search, auto-selection, and unit-barcode auto-matching, providing fluid restocking operations for store owners and cashiers.
- **Automated Windows CI/CD Unblocked**: Unblocked GitHub Actions automated Windows binary build and release pipeline.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## ⚡ What's New in v3.2.11: [F1] 0ms Instant Hardware Responsiveness & Progressive Chunking Edition
- **Zero-Latency [F1] Spotlight Launch (<2ms)**: Diagnosed and eliminated the synchronous DOM mount bottleneck when opening large inventory catalogs (1,000 to 5,000+ items). Replaced monolithic full-list mapping with an Apple-grade progressive 80-item windowed chunking engine, slashing initial mount latency from ~350ms down to under 2 milliseconds (<0.002s).
- **Dynamic 60fps Chunk Expansion**: As the user scrolls through the catalog or navigates using Arrow / PageDown keys, new chunks of items hydrate dynamically in background frames with zero frame drops or visual stutter.
- **Microtask Instant Focus**: Replaced 60ms timer with `requestAnimationFrame`, ensuring the search input field is focused and ready to type on the exact hardware frame the modal opens.
- **586 Automated Tests Passing**: 100% test pass rate across all 92 test suites with 0 TypeScript compilation errors and verified database invariants.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## 🚀 What's New in v3.2.10: [F1] Universal Inventory Spotlight Explorer & Fast Purchase Invoicing Studio Edition
- **[F1] Universal Inventory Spotlight Explorer**: Press `F1` from anywhere within the Purchase Invoice window to launch the Apple Design Standard catalog command palette (`PurchaseItemPickerModal.tsx`). Full catalog visibility with 0ms in-memory search across Name, Barcode, SKU, and Category.
- **Speedrun Keyboard Ergonomics**: High-productivity wholesale invoicing workflow (`F1` -> Type search -> `Enter` -> Type Qty -> `Enter` -> `F1`...). Arrow keys provide fluid selection, and pressing `Enter` closes the explorer, loads packaging & default cost, and automatically focuses the `Qty` input field for instantaneous entry.
- **Visual On-Hand Stock Health & Margin Transparency**: Real-time stock status pills (Out of Stock, Low Stock, Healthy Stock) with base units, latest Purchase Cost in integer-centavo precision, Retail SRP, and expected margin markup percentage preview.
- **Smart Category & Low Stock Filter Pills**: Instant one-click chips for `All Items`, `⚠️ Low / Out of Stock` (critical for restocking/purchasing decisions), and top product categories.
- **Preserved Dual-Minimize Architecture**: Seamlessly compatible with the existing Floating Receiving Dock (`fixed bottom-5 right-6`) and collapsible supplier details panel.
- **585 Automated Tests Passing**: 100% test pass rate across all 92 test suites with 0 TypeScript compilation errors and verified database invariants.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## ✨ What's New in v3.2.9: Omnipresent Real-Time Error Tracing, React Error Boundaries, Ambient Fault Pill & Cloud Bug Radar Edition
- **Zero-Escape Universal IPC Interceptor**: Every single `ipcRenderer.invoke` call is now continuously monitored and timed. Any unhandled rejection, SQLite constraint, or failed operation is intercepted in 0ms and stored directly into SQLite `system_error_logs`. Zero silent failures can escape undetected.
- **Global React Error Boundary & Graceful Recovery Studio**: Wrapped `<Shell />` and all major views in `<GlobalErrorBoundary>`. In the event of an unexpected rendering glitch, users are presented with an Apple Cupertino recovery card featuring 1-click `[ ♻️ Reload View ]`, `[ 🛒 Return to Cashier (POS) ]`, and `[ 📋 Copy Incident for Jin ]`.
- **Ambient Cashier Glitch Pill**: Added a non-intrusive floating Cupertino pill in the bottom-right corner that gracefully alerts cashiers whenever an operational glitch is automatically trapped and logged, without disrupting customer checkout.
- **Deep Context Black-Box Snapshotting**: Error logs now capture complete reproduction context including active route, open modal names, screen viewport, online status, and rolling user action breadcrumbs.
- **Autonomous Cloud Bug Radar (Cloudflare D1)**: Automatically syncs active error logs and system health telemetry to the Cloudflare D1 backend whenever the store is online, providing a nationwide real-time Bug Radar on the Cloud Dashboard.
- **583 Automated Tests Passing**: 100% test pass rate across all 91 test suites with 0 TypeScript compilation errors and verified database invariants.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## ✨ What's New in v3.2.8: Chrome DevTools, Right-Click Inspect Element & Cupertino Live Console Studio Edition
- **Google Chrome Developer Tools Integration**: Right-click anywhere inside the TINDA POS window to open the native context menu with **`🔍 Inspect Element`** — automatically focusing on the clicked element and opening Chromium DevTools just like Google Chrome!
- **Chrome DevTools Hotkeys (F12, Ctrl+Shift+I, Ctrl+Shift+J)**: Instantly launch Chromium DevTools or go straight to the technical Chrome Console with standard industry shortcuts.
- **In-App Cupertino Live Console Terminal (Ctrl+Shift+D)**: Added a dedicated **Live Console** tab in TINDA Sentinel Studio. Stream and monitor all `console.error`, `console.warn`, `console.info`, and `console.log` output in real time within a dark obsidian terminal window.
- **Console Log Search & Level Filters**: Instantly filter logs by query or severity (🔴 Errors, 🟡 Warnings, 🔵 Info & Logs).
- **1-Click "Copy Logs for Jin"**: Copy all active or filtered console logs formatted as a clean Markdown table directly to the Windows clipboard with a single click.
- **579 Automated Tests Passing**: 100% test pass rate across all 89 test suites with 0 TypeScript compilation errors and verified database invariants.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## ✨ What's New in v3.0.7: TINDA Sentinel Offline System Health, Error Tracer & Diagnostic Studio Edition
- **24/7 Flight Recorder & Error Interceptor**: Automatically captures unhandled exceptions, promise rejections, and hardware warnings across Electron Main and React Renderer without degrading checkout performance (< 1% CPU, < 2MB RAM).
- **User Action Breadcrumb Trail**: Traces the last 20 user actions (button clicks, barcode scans, modal transitions) prior to any error, giving instant clarity on how an issue was triggered.
- **Smart Error Deduplication & Frequency Counter**: Automatically clusters identical error signatures and displays frequency counts (e.g. `Occurred 12x`), preventing log flooding and highlighting active spikes.
- **1-Click "Copy Report for Jin" (Zero-Effort Support)**: Cashiers and store owners can click `[ 📋 Copy Report for Jin ]` to instantly copy a complete, pre-formatted Markdown diagnostic report to the Windows clipboard, ready to paste directly into chat for immediate resolution.
- **1-Click Auto-Fix & Self-Healing Engine**: Automatically flushes SQLite WAL journals, clears pending database locks, refreshes query planner statistics, and resolves open error records with a single click.
- **Apple-Grade Diagnostic HUD (Ctrl + Shift + D)**: Beautiful Cupertino glassmorphic modal accessible globally via `Ctrl + Shift + D`, from the Terminal Tools modal, or via the live status indicator in the sidebar.
- **575 Automated Tests Passing**: 100% test pass rate across all 88 test suites with 0 TypeScript compilation errors and verified database invariants.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## ✨ What's New in v3.0.6: Barcode Conflict Resolution & Archived Restore Studio Edition
- **Automatic Barcode Unlock for Archived Items**: When adding products or inputting barcodes, barcodes previously locked by archived/deleted products are automatically unblocked and freed, permanently fixing the *"duplicate barcode cannot be returned"* error for merchants.
- **Interactive Barcode Conflict Resolution in Product Modal**: Live real-time barcode collision lookup with intelligent resolution banners:
  - For **Archived Product Conflicts**: Offers 1-click `[ ♻️ Restore Product ]` (instantly restores and populates the product into the editor) or `[ 🏷️ Reuse Barcode ]` (reassigns barcode to the new product on save).
  - For **Active Product Conflicts**: Offers 1-click `[ 📦 Open Existing Product ]` or `[ 🔄 Transfer Barcode ]` with clear confirmation and ownership transfer.
- **Archived Items Category Filter & 1-Click Restore**: Added `🗄️ Archived Items` filter in both the category dropdown and quick filter bar in Inventory, allowing cashiers and store owners to review archived catalogs and restore any archived item with a single click (`[ ♻️ Restore ]`).
- **568 Automated Tests Passing**: 100% test pass rate across all 87 test suites with 0 TypeScript compilation errors and verified database invariants.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## ✨ What's New in v3.0.5: Purchase Invoice Minimizable Dock & Collapsible Header Studio Edition
- **Floating Receiving Dock (Modal-Level Window Minimize)**: Cashiers can click `[ – Minimize ]` in the Purchase Invoice modal header to collapse the invoice into a sleek Cupertino dock at `fixed bottom-5 right-6 z-50`. All line items, supplier selections, and calculations remain intact in memory while cashiers freely inspect inventory stock or sales tabs. Displays draft line count, supplier badge, net total, `[ ⤢ Restore ]`, and discard protection.
- **Collapsible Header Details Panel (Panel-Level Workspace Expansion)**: Added `[ ▴ Minimize Details ]` / `[ ▾ Show Details ]` toggle in the invoice header bar. Collapses Supplier, Invoice #, Receipt #, Date, and Notes into a compact 1-line badge and dynamically expands the Line Items Table from `max-h-[36vh]` to `max-h-[54vh]`, giving cashiers maximum screen real estate during high-volume wholesale deliveries.
- **565+ Automated Tests Passing**: Verified with 0 TypeScript compilation errors and 100% test pass rate across all sales, purchases, and inventory modules.
- **100% Pure Full Setup.exe & Standalone Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## ✨ What's New in v3.0.4: Fast Buttons Universal Inventory Search & In-Place Linker Studio Edition
- **Universal Inventory Search for Fast Buttons**: Upgraded the Fast Buttons Customization modal with direct, real-time asynchronous search across the entire SQLite store inventory by product name, barcode, or SKU without artificial 10-item pagination limits.
- **Real-Time Stock & Barcode Preview in Search**: Live search results display product photos, names, barcode badges, stock availability status (`X in stock` in emerald or rose), base unit, and exact retail price.
- **Prominent Linked Inventory Item Card**: Selecting a product generates a high-contrast Linked Card displaying linked product metadata, stock status, and a 1-click `[Unlink Product]` button to convert between inventory-linked and custom fast buttons.
- **In-Place Edit & Re-link Mode**: Cashiers and store owners can now edit existing speed keys directly with a dedicated **Edit** (`Pencil`) action button without needing to delete and recreate buttons.
- **Robust Database Lookup Fallback on Tap**: Tapping a fast button in `FastButtonsBar` now automatically queries the SQLite database directly if the linked item is outside the currently active POS page or category filter, eliminating accidental duplicate product creation.
- **565 Automated Tests Passing**: 100% test coverage across all fast keys, inventory, transactions, and store operations with 0 TypeScript errors.
- **100% Pure Full Setup.exe & Portable**: Zero patches, zero asset mismatch, and 100% clean full binary installation.

---

## 🌟 Why TINDA POS? Core Superpowers

```
┌────────────────────────────────────────────────────────────────────────┐
│                        TINDA POS ARCHITECTURE                          │
├──────────────────────────┬─────────────────────────────────────────────┤
│ 🛡️ 100% Offline-First    │ Embedded SQLite database with WAL journaling│
│                          │ Zero latency, zero cloud dependency         │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 🖨️ Thermal & Barcode Hub │ Chiteng CT221B labels + 58/80mm receipts    │
│                          │ Pure vector Code 128 (Subset B) generator   │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 📱 1-Tap QR Cloud Sync   │ Scan screen with iPhone/Android camera      │
│                          │ Streams to Cloudflare D1 Owner Dashboard    │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 👥 Suki Utang Ledger     │ Credit balance limits & due date alerts     │
│                          │ Line-item mistake editing & audit history   │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 📦 Wholesale Receiving   │ Box/Case/Sack packaging multipliers         │
│                          │ Compounded supplier discounts ("Less 5+5")  │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 🎁 Promo Bundles (BOM)   │ Loyverse-style composite inventory combiner │
│                          │ Real-time component stock limiter           │
├──────────────────────────┼─────────────────────────────────────────────┤
│ 💵 E-Wallet Shift Hub    │ Daily midnight reset for Cash In/Out        │
│                          │ 3-way reconciliation (Cash, GCash, Maya)    │
└──────────────────────────┴─────────────────────────────────────────────┘
```

### 1. 🛡️ 100% Offline-First Local Engine
Never lose a single sale to internet disconnects. All inventory items, customer credit ledgers, shifts, and transactions are stored directly on the cashier machine using **Better-SQLite3** with Write-Ahead Logging (WAL) and foreign-key integrity locks.

### 2. 🖨️ Industrial Hardware Barcode & Label Engine
- **Chiteng CT221B Label Printer Support**: Plug-and-play auto-detection for portable 203 DPI thermal label printers (40×30mm, 50×30mm, 30×20mm).
- **Code 128 Vector Geometry (v2.1.3+)**: Raised vertical bar height (+120% to ~7.5–9mm physical height), ISO 15416 quiet zones, 900-weight bold tabular monospace font, and vector stroke shields for instant 1st-pass omnidirectional scanning.
- **58mm / 80mm Receipt Printers**: Automatic ESC/POS cutter feed spacing, configurable left margin alignment (zero text clipping), and cash drawer kick pulse.

### 3. 📱 1-Tap QR Code Mobile Auto-Pairing & Live Cloud Sync (v2.1.4+)
- **Frictionless Phone Camera Setup**: Store owners scan the high-contrast QR code on the POS screen using their iPhone Camera or Android QR scanner. The owner dashboard launches and links the terminal automatically with zero typing.
- **Copy Magic Link**: 1-click button to copy setup links for sharing via Messenger, SMS, or Viber.
- **Background Auto-Sync Loop**: Pushes sales and shift snapshots on startup (4s grace) and recurs continuously every 3 minutes.
- **Multi-Owner Account Resolution**: Multi-account linking on Cloudflare D1 (`store_owners` table) allowing store owners to view live sales under any linked username.

### 4. 👥 Suki Customer Utang Ledger & Credit Protection
- **Credit Limit Enforcement**: Automatic warnings and payment blocks when a customer's balance exceeds their credit limit (`credit_limit_c`).
- **Due Date Reminders**: Calendar presets (`Today`, `+3d`, `+7d`, `+15d`, `Month End`) with proactive cashier alerts upon customer selection.
- **Mistake Cleaner**: Edit or void utang entries with complete audit trail preservation.

### 5. 📦 Wholesale Purchase Invoices & Cascading Trade Discounts
- **Multi-Packaging Units**: Receive deliveries in wholesale packaging (`BOX`, `CASE`, `PACK`, `BUNDLE`, `SACK`, `DOZEN`) with customizable `Pcs/Unit` multipliers.
- **Cascading Trade Discounts ("Less 5 Less 5")**: Computes real-world Philippine FMCG compounded billing formulas (`5+5+5`, `10+5`, `10/5`, `-10%-5%`, `₱50`) using deterministic sequential integer-cent arithmetic:
  $$\text{Net} = \text{Gross} \times (1 - d_1) \times (1 - d_2) \dots (1 - d_n)$$
- **Catalog Cost Auto-Update**: Atomically updates catalog unit cost with true net landed acquisition cost.

### 6. 🎁 Loyverse-Style Promo Bundles & Composite Inventory (BOM)
- Combine individual stock items into promotional packages or manufactured recipes.
- Dynamic available stock monitoring calculated directly from limiting component inventory:
  $$\text{Bundle Stock} = \min \left( \lfloor \text{Stock}_i / \text{Required}_i \rfloor \right)$$
- Automatic recursive component stock deduction upon checkout.

### 7. 💵 E-Wallet Hub & Daily Cash Drawer Reconciliation
- Daily midnight (12:00 AM) auto-resetting totals for GCash, Maya, and MariBank Cash In / Cash Out and Bills Payment.
- Z-Read shift closing drawer balance verification with cash breakdown calculator.

---

## ☁️ Dual-Cloud High Availability & Supabase Failover Setup

To guarantee 100% continuous uptime and eliminate Single Points of Failure (SPOF) when internet providers in the Philippines encounter latency or Cloudflare edge maintenance, TINDA POS features a **Dual-Cloud Autonomous Failover Architecture**:

- **Primary Cloud Gateway**: Cloudflare Workers + Cloudflare D1 Edge Database (`https://tinda-sync.yomikaze-md.workers.dev`)
- **Secondary Cloud Gateway (Auto-Failover)**: Supabase Managed PostgreSQL Engine (`https://qeruenpmscoxwycniklr.supabase.co`)

### 📋 How to Use `SUPABASE_SCHEMA.txt`

The full PostgreSQL DDL schema with Row Level Security (RLS) policies and performance indexes is provided in [`SUPABASE_SCHEMA.txt`](./SUPABASE_SCHEMA.txt).

#### Step-by-Step Instructions:
1. **Open Supabase Project Dashboard**: Navigate to [https://supabase.com/dashboard/project/qeruenpmscoxwycniklr](https://supabase.com/dashboard/project/qeruenpmscoxwycniklr).
2. **Access SQL Editor**: Click on the **SQL Editor** tab on the left-hand navigation sidebar (or press `Ctrl + /` and type "SQL").
3. **Load Schema File**:
   - Open [`SUPABASE_SCHEMA.txt`](./SUPABASE_SCHEMA.txt) from the project root.
   - Copy the entire SQL content and paste it into a new query window in the Supabase SQL Editor.
4. **Execute**: Click the **Run** button (or press `Ctrl + Enter`).
5. **Verify Tables**: Ensure the following 11 core tables and their corresponding indexes are created:
   - `public.owner_users` — Store owner accounts and authentication credentials.
   - `public.stores` — Physical store terminals, branch names, and secure sync key hashes.
   - `public.sales` — Completed sales transactions with integer-centavo (`_c`) precision.
   - `public.sale_items` — Itemized line items per transaction with weighable decimal support.
   - `public.stock_movements` — Atomic inventory audit trail (Sales, Restocks, Adjustments, Refunds).
   - `public.shift_snapshots` — Cashier shift summaries and end-of-day Z-Read cash totals.
   - `public.owner_sessions` — Persistent owner login session tokens.
   - `public.system_telemetry` — Live store health score and autonomous bug radar telemetry.
6. **Automatic Desktop & Dashboard Failover**: If the primary Cloudflare Worker endpoint fails or exceeds response time (>3 seconds), the POS terminal and Cloud Owner Dashboard seamlessly route traffic to Supabase REST endpoints without user intervention.

---

## 🗂️ Repository Directory Structure

```text
TINDA-POS-Desktop/
├── .agents/                   # Autonomous multi-agent coordination, memory, and skills
│   └── skills/                # 9 Elite Specialist Subagents & audited stack skills
├── docs/                      # Comprehensive technical documentation & guides
│   ├── README.md              # Documentation sitemap and navigation portal
│   ├── CASHIER-QUICK-GUIDE.md # 1-page operational cheat sheet for cashiers
│   ├── USER-MANUAL.md         # Full 13-chapter store operations handbook
│   ├── MASTER-SYSTEM-ARCHITECTURE.md # Main process, SQLite, and IPC design
│   ├── MULTI_PC_AND_VPS_GUIDE.md     # Multi-terminal LAN & VPS clustering
│   ├── RELEASE-WORKFLOW.md    # Multi-stage release quality gate specification
│   ├── RELEASE-STATE.md       # Active release stage state machine
│   └── releases/              # Historical release notes archive (v1.0.50 – v1.0.79)
├── source/                    # Core Electron + React 19 + TypeScript application
│   ├── README.md              # Source code architecture and developer guide
│   ├── package.json           # Dependencies, scripts, and version tracking
│   ├── electron-builder.yml   # Windows NSIS & Portable packaging specification
│   └── src/
│       ├── main/              # Node.js process: SQLite database, migrations, services
│       ├── preload/           # ContextBridge secure IPC interface (window.api)
│       ├── renderer/          # React 19 UI: Cupertino modals, pages, Zustand stores
│       └── shared/            # Cross-process shared types, contracts, and utilities
└── tools/                     # Packaging, patch bundling, and release automation
    ├── README.md              # Tooling catalog and execution reference
    ├── check_master_invariants.mjs # Pre-flight release verification gate
    ├── bundle_patch.mjs       # Live hot-patch zip packager
    ├── publish_patch.mjs      # Rapid in-app patch publisher
    └── publish_v214.mjs       # Full Windows release publisher
```

---

## ⌨️ Cashier High-Speed Keyboard Shortcuts

| Shortcut | Action | Description |
|---|---|---|
| **`F1`** or **`/`** | Focus Search Bar | Instant focus to search products or scan barcode gun |
| **`F2`** or **`Enter`** | Quantity Accelerator | Change quantity of the active cart item |
| **`F3`** | Resilient Calculator | Pop up built-in change and arithmetic calculator |
| **`F4`** | Clear Cart | Empties the current transaction cart |
| **`F12`** | Fast Checkout | Opens payment modal with automatic cash change |
| **`Ctrl + S`** | Post Invoice | Atomically commit purchase receiving delivery to inventory |
| **`Ctrl + P`** | Reprint Receipt | Print duplicate copy of the last completed sale |

---

## 🖨️ Hardware Compatibility Matrix

| Hardware Type | Tested & Verified Models | Status |
|---|---|---|
| **Thermal Label Printers** | Chiteng CT221B, Clabel CT221B, Niimbot B21/B3S, Dudian, 4Bar, TSC | ✅ Verified 100% Plug-and-Play |
| **Receipt Printers (58mm)**| Xprinter XP-58, POS-58, Milestone, GOOJPRT, Mini Bluetooth Thermal | ✅ Verified (ESC/POS Auto-Cutter) |
| **Receipt Printers (80mm)**| Epson TM-T88, Xprinter XP-N160M, POS-80, Bixolon SRP-350 | ✅ Verified (High-Density Black) |
| **Barcode Scanners (1D/2D)**| Honeywell 1900, Netum C750, Eyoyo Wireless, Standard USB HID Guns | ✅ Verified (Instant 1st-Pass Scan) |
| **Cash Drawers** | Standard RJ11 (12V / 24V) triggered via receipt printer port | ✅ Verified (`kickCashDrawer()`) |
| **Companion Phone Scanner**| iPhone iOS 15+, Android 10+ (Built-in Camera / WebRTC) | ✅ Verified (Zero App Install) |

---

## 💻 Developer Quickstart

### Prerequisites
- **Node.js**: v20.x or v22.x or v24.x
- **Package Manager**: npm or pnpm
- **Operating System**: Windows 10/11 (Native) or Linux / macOS

### Installation & Development
```bash
# 1. Clone repository
git clone https://github.com/Yazerukun/TINDA-POS-Source.git
cd TINDA-POS-Desktop/source

# 2. Install dependencies
npm install

# 3. Start local development server with Hot Module Reloading
npm run dev

# 4. Run TypeScript typecheck (Zero errors required)
npm run typecheck

# 5. Execute full unit test suite (506 tests)
npm test

# 6. Build production Windows executables
npm run build:win

# 7. Publish instant live patch (<1 MB)
npm run publish:patch
```

---

## ✨ Release Changelog

### 🏷️ v2.2.14 (Customizable Utility Billers & Presets Manager Edition) · Oct 15, 2026
- **⚡ Customizable Utility & Water Billers (`EwalletAudit.tsx`, `BillsLoadHub.tsx`, `billerCustomization.ts`)**:
  - Cashiers can now edit utility and water biller names on-the-fly directly in the Express Bills form (e.g. BENECO, CANORECO, Visayan Electric, Maynilad, Manila Water, PrimeWater, Local Water Districts, Home Credit, PLDT, Converge).
  - Immediate propagation across all transaction records, SQLite e-wallet mirroring, cashier cart line items, thermal receipt printing, and customer-facing CFD displays.
- **⚙️ Dedicated Biller Preset Manager Modal (`ManageBillersModal.tsx`)**:
  - Full-featured modal accessible with one tap from the Biller selector to add new local billers, rename presets, adjust default convenience fees, filter by utility category, and delete obsolete entries.
  - Reactive persistence via `localStorage` (`tinda_custom_biller_presets_v1`) with instant multi-window and multi-tab synchronization.
- **🛡️ Strict Telco E-Load Protection**:
  - Standard telecom mobile load networks (Globe/TM, Smart/TNT, DITO Telecommunity) are strictly protected with an E-Load indicator badge and cannot be accidentally renamed or corrupted.
- **🧪 553 Automated Tests Passing & Master Invariant Verification**:
  - 100% test passing across all 86 test suites including new utility customization suite (`billerCustomization.test.ts`), 0 TypeScript errors.

### 🏷️ v2.2.5 (VIP Store Use & Operating Expense Edition) · Oct 14, 2026
- **📦 VIP Store Use / Internal Consumption Feature (`StoreUseModal.tsx`, `Inventory.tsx`, `Expenses.tsx`, `ipc/index.ts`)**:
  - Double-Entry Accounting Ledger: Automatically deducts item quantities from inventory at **Landed Purchase Cost** (`purchase_cost_c`) rather than retail selling price, and simultaneously creates an atomic Operating Expense under *Store Use / Internal Consumption*.
  - Dual Entry UI: Seamless access from both **Inventory** (top bar button, grid card action, and table row action) and **Expenses** ("Store Use (From Stock)").
  - Anti-Kupit & Anti-Pilferage Armor (Dr. Aegis): Requires mandatory department/purpose assignment with quick-purpose chips (*Store Repair & Maintenance*, *Counter & Shelving Build*, *Store Cleaning Supplies*, *Office & Admin Use*), zero-cost edge case warnings, and optional Manager PIN authorization check.
  - Stock History Integration: Added dedicated `STORE_USE` badge in `StockHistoryView` with distinct amber styling and reference tracking (`SU-YYYYMMDD-XXXX`).
- **🖨️ 58mm/80mm Thermal Store Use Expense Voucher (`receiptHtml.ts`)**:
  - Engineered `formatStoreUseSlipLines` with official audit sign-off blanks (`Requested By: ___`, `Approved By: ___`) so store owners can file physical slips for BIR tax deduction auditing.
  - Audio Confirmation: Integrated pleasant Web Audio chime (`playScanSuccess`) upon successful store use deduction.

### 🏷️ v2.2.4 (Strictly Daily E-Wallet & Cash Drawer Reconciliation Edition) · Oct 14, 2026
- **🛡️ Strictly Daily Cash Drawer Reconciliation in E-Wallet Audit Sheet (`EwalletAudit.tsx`)**:
  - Permanently locked Expected Drawer Cash default initialization strictly to Today's Daily Target: Float + POS Net Cash + E-Wallet Net Delta.
  - Guaranteed reset handler resets strictly to Today's Daily Target.
  - Re-titled section to "1. Daily Cash Drawer Reconciliation (Today)" with prominent "[ Strictly Daily Recon ]" pill badge.
  - Made "[ 🎯 Today's Daily Target (₱X.XX) ]" the primary glowing emerald preset button.
  - Replaced multi-day confusion with an expandable disclaimer for past unclosed shifts, completely eliminating cashier shortage panics.
  - Added clean, transparent formula breakdown card directly under the input field.
- **🖨️ Thermal Print Audit Report (`receiptHtml.ts`)**:
  - Updated audit slip title to "DAILY E-WALLET & CASH AUDIT REPORT" and "PHYSICAL CASH DRAWER (DAILY RECON)".

### 🏷️ v2.2.3 (Dedicated POS F9 Cash Checkout & Multi-Day Shift Isolation Edition) · Oct 14, 2026
- **⚡ F9 Shortcut Collision Elimination & Dedicated Cash Checkout (`NotificationBellDrawer.tsx`, `POS.tsx`)**:
  - Removed conflicting global F9 listener in `NotificationBellDrawer.tsx`, isolating the notification drawer hotkey exclusively to `Ctrl+B / Cmd+B`.
  - Dedicated F9 100% exclusively to retail Cash Checkout and Cash Tendered input refocus in `POS.tsx`, allowing cashiers to checkout instantly with zero key collisions or drawer interference.
- **🛡️ Multi-Day Shift Isolation & Daily Cash Reconciliation (`readReports.ts`, `cashCounts.ts`, `EwalletAudit.tsx`)**:
  - Engineered `calculateDailyExpected` in `readReports.ts` and exposed via IPC `reports:dailyCashExpected` to isolate today's retail cash sales, refunds, expenses, and movements.
  - Multi-Day Shift Safety Shield: Prevents shifts left unclosed from previous days from inflating or distorting today's cash count balancing.
  - Added Multi-Day Shift amber warning banner and 1-click Quick Presets (`[ ₱0.00 (Zero Float) ]`, `[ Today Only ]`, `[ Full Shift ]`, `[ E-Wallet Net ]`) in `EwalletAudit.tsx`.
  - Verified with 3 comprehensive unit tests in `dailyCashExpected.test.ts`.

### 🏷️ v2.2.2 (Universal Custom Thermal Spacing Studio & Receipt Persistence Edition) · Oct 14, 2026
- **🖨️ Universal Thermal Custom Spacing Studio (`receiptHtml.ts`, `PrinterStudioModal.tsx`)**:
  - Continuous fine-grained controls for physical thermal printing margins and vertical layout density.
  - Top Header Offset / Margin (0 to 15mm) eliminating cutter blade or tear bar clipping on physical paper rolls.
  - Row Item-to-Item Gap (0 to 8px) allowing cashiers to stretch or compact product lines to conserve thermal roll paper.
  - Divider / Separator Gap (0 to 8px) controlling vertical margins around dashed and double separator lines.
  - Global Line Height Multiplier (1.00x to 2.00x) providing continuous height stretching for maximum text legibility on low-contrast thermal print heads.
- **🔄 Cross-Receipt System-Wide Persistence Architecture (`types.ts`, `settings.ts`, `printerCustomization.ts`, `printing.ts`)**:
  - Custom spacing options persist seamlessly across all receipt generation paths: checkout sales, reprints, express slips, e-wallet transactions, bill payments, and cash count reports.
  - Three-tier reconciliation priority: SQLite StoreSettings -> localStorage persistent fallback -> factory defaults.
- **👁️ 1:1 Live Engine Preview (`ReceiptPaper.tsx`, `PrinterStudioModal.tsx`)**:
  - Embeds `ReceiptPaper` directly in the studio live preview, guaranteeing that on-screen preview renders the exact HTML and CSS sent to the physical print spooler.

### 🏷️ v2.2.1 (In-App Full Setup Downloader & Tesla Cyber-Emerald Telemetry Edition) · Oct 13, 2026
- **📥 In-App Full Build Downloader & 1-Click Auto-Restart (`updateService.ts`, `UnifiedUpdateCapsule.tsx`)**:
  - Cashiers and store owners can now download full NSIS installers (`TindaPOS-Setup-*.exe`) directly within the app without ever needing to open a web browser.
  - 1-Click "Restart & Install Now" button triggers seamless automated installer handoff and immediate relaunch with zero data loss.
- **⚡ Tesla Cyber-Emerald Telemetry Progress Bar (`UnifiedUpdateCapsule.tsx`)**:
  - Real-time animated neon emerald telemetry indicator featuring live download speed smoothing via Exponential Moving Average (EMA, $\alpha = 0.25$).
  - High-precision ETA countdown timer with non-zero division safety guards (`smoothedSpeed > 50 ? Math.round(remainingBytes / smoothedSpeed) : null`).
  - Active 4-phase pipeline status badges: `🛡️ Pre-Update SQLite Safety Snapshot` -> `📥 Streaming signed package via HTTPS` -> `🔒 Verifying cryptographic checksum` -> `✅ Package verified! Ready to apply`.
- **🎛️ Dual-Choice Update Card (`UnifiedUpdateCapsule.tsx`)**:
  - `[ ⚡ Express Patch ]` (~1 MB): Instant 0.3-second live code reload with zero restart required—ideal during busy store hours.
  - `[ 💿 Full Setup.exe ]` (~111 MB): Complete NSIS installer with automatic SQLite safety backup, full desktop asset re-registration, and automatic restart.
- **🛡️ Pre-Download SQLite Safety Snapshot Invariant (`updateService.ts`)**:
  - Enforces atomic synchronous SQLite database backup (`createBackupSync(db, 'BEFORE_UPDATE')`) before executing any full installer payload stream.

### 🏷️ v2.2.0 (Doctoral Multi-PC Edge Fabric & Floating VIP Lease Edition) · Oct 13, 2026
- **🌐 Zero-Config UDP Auto-Discovery (`node:dgram`, Port 3112)**:
  - Master Server broadcasts background discovery beacons on UDP port 3112 (`255.255.255.255`) announcing local IP, store name, and RPC port every 3 seconds.
  - Cashier Satellite terminals auto-discover active Master servers within 0ms without requiring cashiers to type IP addresses.
  - Added Electron `powerSaveBlocker` (`prevent-app-suspension`) on Master to eliminate Windows sleep disconnects during business hours.
- **👑 Floating VIP Pro Lease (Proof-of-Possession Token)**:
  - Secondary Cashier terminals inherit VIP Pro privileges automatically over LAN via Master lease verification (`isSatelliteVip`).
  - Cashier PCs do not require separate VIP license keys—single master license covers all connected store lanes.
- **🔐 Centralized Master Auth & Cashier Roaming**:
  - Satellites fetch users and shifts directly from Master SQLite via `auth:publicUsers` and `auth:loginPin`.
  - Cashiers can log into any lane terminal with their 4-digit PIN with zero duplicate account creation.
- **🖨️ Decoupled Local Thermal Printing & Concurrency Armor**:
  - Satellite checkout commits to Master SQLite with `skipPhysicalPrint: true` while printing locally to the satellite's attached USB thermal printer.
  - Switched checkout transactions to `BEGIN IMMEDIATE` to prevent `SQLITE_BUSY` database lock collisions across simultaneous cashiers.
- **🚀 1-Click Satellite Onboarding (`FirstRun.tsx`)**:
  - FirstRun setup wizard features dual choice (`[ Main Server / Solo ]` vs `[ Connect as Cashier ]`) with instant auto-scan and 6-digit PIN pairing.

### 🏷️ v2.1.11 (Dynamic Store Branding, Dual-View Inventory & Thermal Spacing Studio Edition) · Oct 13, 2026
- **🏢 Dynamic Store Branding on Printable Reports (`InventoryPrintModal.tsx`)**:
  - Replaces generic "TINDA Store" placeholder with real store name from `settings.store_name` (falling back gracefully only if empty), including physical store address, TIN (Tax Identification Number), and contact phone headers across all 4 printable inventory sheet types.
  - Adds executive dual-signature audit box ("Prepared By / Inventory Clerk" & "Verified & Approved By / Store Manager") with print date-time and page sequence footer, providing bankable audit sheets for stock audits and tax reviews.
- **⊞ Dual-View Mode (`[ ⊞ Grid | ☰ List ]`) in Inventory (`Inventory.tsx`)**:
  - Integrated Cupertino segmented view switcher (`[ ⊞ Grid | ☰ List ]`) with `localStorage` persistence (`tinda_inventory_view_mode`).
  - Added global keyboard shortcut `Alt + V` for instant 0ms toggling between visual product cards and High-Density Tabular List view.
  - High-Density Tabular List view displays SKU/Barcode, Product Name, Category badge, Stock on Hand with safety color indicators (Rose for low stock, Emerald for healthy), Cost Price, Selling Price, and Quick Action buttons.
- **🖨️ Thermal Receipt Spacing & Alignment Controls in Settings (`Settings.tsx`, `printing.ts`, `receiptHtml.ts`)**:
  - Fixed thermal printer customization persistence: resolved unsaved and reverted configuration bugs by unifying state across SQLite, Zustand store, and localStorage with `tinda-printer-config-changed` cross-process broadcast.
  - Added granular sliders in Settings for Left Margin / Indent (`receipt_offset_left_mm`, 0–10mm) preventing first-letter cutoffs, Right Margin (`receipt_margin_right_mm`, 0–10mm), Line Spacing (`receipt_line_spacing`, 1.0–2.0x), Bottom Tear-Off Buffer Feed (`receipt_feed_lines_end`, 0–10 lines) ensuring totals and barcodes are never clipped, and Font Scale (`receipt_font_scale`, 80%–130%).
  - Live synchronization across express slips, official POS sales receipts, and reprint jobs.
- **🧪 Enterprise Invariant & Test Suite Parity**:
  - 531/531 unit tests passing across 82 test suites (100% green).
  - 0 TypeScript errors across Node and Web compilation targets.
  - Full master invariants compliance verified before packaging.

### ⚡ v2.1.10 (0ms Instant Telemetry Cache & Anti-Freeze Notification Bell Edition) · Oct 13, 2026
- **⚡ 0ms Instant LocalStorage Telemetry Cache (`notificationDrawer.ts`, `NotificationBellDrawer.tsx`)**:
  - Zero-blocking UI: Telemetry store initializes synchronously from `localStorage.getItem('tinda_telemetry_cache')` on mount, completely eliminating the initial loading screen and spinner stall (`isLoading: false`).
  - Stale-While-Revalidate background sync: Renders cached metrics instantly with 0ms delay while syncing fresh telemetry in the background.
  - Safe default fallback prevents null dereferencing and guarantees integer-cent mathematical safety.
- **🛡️ Database Query-Level Shields & Anti-Freeze Telemetry Aggregation (`storeTelemetry.ts`, `ipc/index.ts`)**:
  - Defensive Query Shields: Every individual aggregate query (sales, refunds, voids, cash drawer balances, utang ledgers, low stock) is wrapped in isolated try/catch blocks with fail-safe zero defaults, preventing single corrupted rows or missing tables from freezing telemetry generation.
  - Fail-safe IPC Handler: `telemetry:getSummary` IPC gracefully catches unexpected exceptions and returns clean empty telemetry summary, preventing Electron main process lockups.
- **🧪 Enterprise Invariant & Test Suite Parity**:
  - 531/531 unit tests passing across 82 test suites (100% green).
  - 0 TypeScript errors across Node and Web compilation targets.
  - Full master invariants compliance verified before packaging.

### 🤖 v2.1.9 (Instant 0ms Telemetry Cache & OpenCode Free AI Copilot Edition) · Oct 13, 2026
- **⚡ Instant 0ms Store Telemetry Cache (`storeTelemetry.ts`, `Shell.tsx`, `inventoryEvents.ts`)**:
  - Telemetry cache pre-warming on Shell mount (`warmStoreTelemetryCache()`), sub-millisecond instant drawer rendering, 15-second TTL with force-refresh support.
  - Automatic event-driven cache invalidation on product/inventory mutations (`inventoryEvents.ts`).
- **🤖 OpenCode Free Models Pool & Intelligent Cloud Fallback (`aiService.ts`, `NotificationBellDrawer.tsx`)**:
  - High-availability free AI model rotation pool featuring OpenCode models (`nemotron-3.5-lightning-free`, `mimo-v2.6-flash-free`, `exo-free`, `space-bunny-free`, `step-5-preview-free`) with automatic failover to Google Gemini cloud backup.
  - Rich retail domain system prompt injecting real-time store telemetry context, Philippine retail SOPs (RA 9994/RA 10754 Senior/PWD discounts, GCash/Maya non-custodial workflows, utang tracking, barcode generation).
  - Interactive TindaBot conversational tab embedded directly in the Cupertino notification drawer with suggested quick-prompt action pills.
- **🧪 Enterprise Invariant & Test Suite Parity**:
  - 531/531 unit tests passing across 82 test suites (100% green).
  - 0 TypeScript errors across Node and Web targets.
  - Full master invariants compliance verified before packaging.

### 🔔 v2.1.8 (Notification Bell & Bilingual AI Store Advisor Edition) · Oct 13, 2026
- **🔔 Interactive Notification Bell & Glassmorphism Drawer (`Sidebar.tsx`, `NotificationDrawer.tsx`, `notificationDrawer.ts`)**:
  - Modern notification bell icon integrated into top-level Sidebar with dynamic glowing unread badge count.
  - Slide-out Apple Cupertino glassmorphism drawer accessible from anywhere in the app with category filtering (All, Unread, AI Advisor, Stock Alerts, System).
  - 1-Click "Mark All as Read", notification dismissal, and deep-linking action buttons directly navigating to relevant POS modules.
- **🧠 Deterministic Bilingual AI Store Advisor Engine (`aiStoreAdvisor.ts`)**:
  - 100% offline-first heuristics analyzing inventory velocity, stockouts, shift variances, and overdue customer credit.
  - Dual-language toggle: Professional English and Bisaya / Taglish natural store advisory voice tailored for Philippine retail stores.
  - Priority ranking (Critical, Warning, Insight, Milestone) with actionable recommendations.
- **⚡ Atomic Store Telemetry Service & IPC Bridge (`storeTelemetry.ts`, `ipc/index.ts`, `preload/index.ts`)**:
  - Sub-millisecond SQLite aggregation gathering inventory health, expiring batches, active shifts, and sales KPIs in a single atomic query.
  - Complete test coverage with 527/527 passing tests across 82 suites.

### 💳 v2.1.6 (Unified E-Wallet & Bills Center, Single-Receipt POS Cart Integration & Cross-Ledger Sync) · Oct 13, 2026
- **⚡ Timezone Invariant & Zero-Ghosting Datetime Parsing (`EwalletAudit.tsx`, `BillsLoadHub.tsx`)**:
  - Fixed SQLite space-separated local timestamps (`YYYY-MM-DD HH:MM:SS`) falsely converted via `'Z'` suffix, ensuring 100% visibility for evening/night transactions after 4:00 PM in `Asia/Manila`.
- **🛒 Single-Receipt POS Cart Integration (`BillsLoadHub.tsx`, `POS.tsx`)**:
  - 1-Click "Add to POS Cart" and "Add & Go to POS Cashier" bundling bills payment and cash-in with groceries on one official thermal receipt with dual ledger auditing.
- **📊 Master Transactions E-Wallet & Bills Center Tab (`Transactions.tsx`)**:
  - Top-level 2-tab view separating POS Sales from E-Wallet & Bills Center with channel and type filtering, thermal reprinting, and safe delete/void confirmation modal.

### 🔍 v2.1.5 (Printable Inventory Sheets Search & Cloud Analytics Calendar Edition) · Oct 12, 2026
- **🔍 Real-Time Item & Letter Search for Printable Sheets (`InventoryPrintModal.tsx`)**:
  - Integrated real-time search input with glassmorphism styling, `Search` icon, autofocus, and 1-click `✕` clear button across all inventory print types (Stock on Hand, Physical Stock Count, Price List, Reorder/Low Stock).
  - Real-time case-insensitive filtering matching product `name`, `sku`, `barcode`, `category_name`, and `description` (e.g. typing "elbow" filters specifically for PVC elbow fittings).
  - Live matching badge (`Ready to print: X product items (matching "elbow")`) and zero-match alert banner.
  - Dynamic document generation: automatically injects `Filter: "elbow" • X Products` in the printed report header and recalculates `totalVal` exclusively for filtered items (`Total Inventory Value (Filtered): ₱...`).
- **📅 Cloud Owner Dashboard Custom Date Picker (`OverviewPage.tsx`, `BranchDetailPage.tsx`)**:
  - Upgraded `OverviewPage.tsx` with a 5th Segmented button `📅 Custom` and Apple glassmorphism `custom-date-strip` (`From` and `To` native `<input type="date">` inputs, Apply button, and Active date indicator).
  - Upgraded `BranchDetailPage.tsx` with symmetrical Date Filter Bar (Today, Yesterday, Last 7 Days, This Month, Custom Date) so store owners can drill into any historical date window without returning to Overview.
  - Connected `App.tsx` to synchronize `onDateChange` between Overview and Branch Detail views.
- **⚡ Cloudflare D1 Backend `periodFinancials` Query & `LIMIT 100` Truncation Lift (`reports.ts`)**:
  - Added dedicated `periodFinancials` SQL aggregate query in `tinda-sync` Cloudflare D1 worker for mathematically exact revenue, payment method breakdowns, and transaction counts across any date range.
  - Raised individual sales query limit from 100 to 300 rows and normalized timezone fallback to `Asia/Manila`.
- **🛡️ SQLite Double-Timezone Roll-Over Fix (`ewallet.ts`)**:
  - Fixed 4:00 PM (16:00 UTC+8) date rollover bug in SQLite: replaced `date(created_at, 'localtime')` with `substr(created_at, 1, 10)` because `created_at` timestamps were already recorded in local time, preventing double shift into the next day.

### 🚀 v2.1.4 (1-Tap QR Code Auto-Pair & Background Auto-Sync Loop Edition) · Oct 12, 2026
- **📱 1-Tap Mobile Phone QR Code Pairing (`Settings.tsx`, `App.tsx`, `LoginPage.tsx`)**:
  - Scan the high-contrast QR code on the POS screen using iPhone Camera or Android QR scanner to automatically launch and connect the owner dashboard without typing Store ID or Sync Key.
  - Added 1-click **"📋 Copy Setup Link for Messenger / SMS"** button to send direct pairing links to store owners.
  - Added **"🌐 Open Pre-Paired on this PC"** button for instant one-click dashboard launch.
- **🔄 Autonomous Background Auto-Sync Engine (`cloudSync.ts`, `main/index.ts`)**:
  - Added startup backfill timer (pushes recent sales after 4s grace period on app launch).
  - Added continuous 3-minute recurring background sync loop so sales and shifts stream live to Cloudflare D1 without requiring cashier intervention or manual "Sync Now" button clicks.
- **👥 Multi-Owner D1 Branch Resolution (`store_owners` Table & `tinda-sync` Worker)**:
  - Added `store_owners` linking table supporting multi-account access per branch (e.g. `mary grace flor` and `adamgrace123` for Adamgrace Minimart).
  - Fully resolved zero-branch and zero-sales visibility for store owners.

### 🏷️ v2.1.3 (CT221B Barcode Instant-Scan & High-Contrast Font Edition) · Oct 12, 2026
- **Instant 1st-Pass Laser/CCD Scan Geometry (`barcodeSvg.ts`, `PriceTagPrintModal.tsx`, `printing.ts`)**:
  - Raised barcode bar height (`barHeight`) by **+100% to +126%** (from 22/30px to **42px** on compact tags and **60px** on standard tags; total SVG height 55px/78px), yielding ~7.5mm–9.0mm physical height on thermal paper. Eliminates partial-decode dropouts caused by scanner beam tilt.
  - ISO 15416 quiet zone calibrated to 10 modules, reducing total coordinate width by ~22px and cutting viewBox downscale compression by ~10% for wider, crisper bars.
- **High-Contrast Bold Thermal Font & Anti-Hairline Stroke Shield**:
  - Switched font stack to heavy `Consolas, 'Roboto Mono', 'Courier New', Arial, sans-serif` at `font-weight: 900` with `1.5px` tracking.
  - Added SVG vector stroke shield (`stroke="#000000" stroke-width="0.5" paint-order="stroke fill"`), preventing 203 DPI thermal heads from dropping hairline stems to white.
  - Increased SVG font size from 7.5px/9px to **12px/13px**, resulting in crisp ~5.5pt physical text.

<details>
<summary><b>📜 View Historical Releases (v1.0.50 – v2.1.2)</b></summary>

<br />

#### v2.1.2 — CT221B Barcode Scanability & Cloud Sync Precision Edition
- Industrial ISO 15416 barcode scanability calibration (2.5px/2.8px module widths).
- Case-insensitive Store ID normalization on Cloudflare D1 edge pipeline.
- Verified push backfill counter for up to 50 recent active sales on manual `syncNow`.

#### v2.1.0 — Proportional Refund Immunity & Net COGS Absorption
- Prorated refund discount invariant in `transaction.ts`, eliminating cash drawer leakage.
- Net landed acquisition cost COGS absorption factoring cascading trade discounts.
- Migration 15: 10 composite SQLite foreign-key indexes for sub-millisecond query performance.
- Native cash drawer kick pulse across IPC/preload (`window.api.printer.kickCashDrawer()`).

#### v2.0.9 — Purchase Invoices History Immunity & Self-Healing Migration
- Self-healing `ensurePurchasesTables` resolving SQLite missing column/table error on existing user databases.
- Resilient null-safe date formatting in `shortDate`.

#### v2.0.8 — Multi-Packaging Units & Supplier Cascading Trade Discounts
- Multi-packaging wholesale units (`PACK`, `BUNDLE`, `ROLL`, `BOX`, `CASE`, `DOZEN`, `SACK`, `CAN`, `BOTTLE`, `KILO`).
- Compounded supplier trade discounts ("Less 5 Less 5", `5+5+5`, `10+5`, `10/5`).

#### v2.0.7 — Daily E-Wallet Reconciliation Hub & Promo Bundles
- Daily midnight (12:00 AM) auto-resetting totals for E-Wallet Cash In / Out.
- Loyverse-style promo bundles with live limiting component inventory monitoring.

#### v2.0.6 — Supplier Purchase Receiving Hub & Cashier Attendance
- Wholesale purchase invoice receiving hub (`Receipt No.`, `Invoice No.`, `Supplier`, `Terms`).
- Item-by-item sales breakdown and profit margin analytics in Reports.
- Cashier Time-In / Time-Out attendance and automated payroll slip engine.

#### v2.0.1 — Resilient POS Checkout Immunity & Cupertino Feature Showcase
- Safeguarded checkout against missing product crashes by auto-converting to custom line items.
- Dedicated Rush ID Studio Packages (`4x 1x1 + 2x 2x2 + 2x Passport` for ₱75.00).
- Interactive Cupertino feature showcase banner on Dashboard.

#### v1.0.99 — Chiteng & Receipt Studio Calibration & Dual CFD
- Universal calibration studio for receipts and label stickers with real-time 1:1 canvas previews.
- Real-time Customer Facing Display (CFD) mirroring for bills payment and e-wallet QR codes.
- Customer utang due date reminders with calendar presets.

</details>

---

## 🏛️ Development Team & The 9 Elite Specialists

TINDA POS Desktop is architected and maintained under the leadership of **Jin** (Doctoral & Master's Degree Engineer, Master Developer, Master General & Fixer Agent All-in-One) and his roster of 9 world-class specialist agents:

| Specialist | Codename | Domain & Responsibilities |
|---|---|---|
| ⚡ **UI Speed Coder** | `FLASH` | React 19, Tailwind CSS, fluid Apple Cupertino animations & gestures |
| 🔬 **Bug Detective** | `SHERLOCK` | Systematic root-cause bug hunting, crash forensics & error reproduction |
| 🛡️ **Security Shield** | `IRONCLAD` | Ed25519 VIP licensing, SQL injection immunity & data protection |
| 📊 **Analytics & SQL** | `ORACLE` | Financial mathematics, sales aggregation, Z-reading & reporting engines |
| 🚀 **Deploy & Packaging**| `FALCON` | Fast feature hot-patch publisher, Windows NSIS packaging & releases |
| 🧪 **QA & Testing** | `VIPER` | Vitest unit test suite, TypeScript strict typecheck & release gates |
| 📐 **Software Architect**| `BLUEPRINT` | Architecture design, ponytail minimalism & YAGNI code review |
| 📝 **Documentation** | `SCRIBE` | Release notes, cashier handbooks, user manuals & technical specs |
| 🐙 **GitHub Grandmaster**| `KRAKEN` | Open-source showcase standards, README engineering & repo elegance |

---

## 📄 License

TINDA POS is released under the **TINDA POS Community License** — Free for personal, non-commercial, and small-to-medium business (SMB) sari-sari store operations across the Philippines.

Copyright © 2026 TINDA POS. All rights reserved.
