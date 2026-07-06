# MaGuru Checkbox Fiscal — User Guide

**Version:** 1.3.1  
**Compatible with:** Adobe Commerce / Magento Open Source 2.4.4 – 2.4.x  
**PHP:** 8.1 or higher  
**Requires:** MaGuru Core  
**License:** Paid

---

## Overview

MaGuru Checkbox Fiscal integrates your Adobe Commerce store with **Checkbox** — a cloud-based software cash register (ПРРО / програмний реєстратор розрахункових операцій) registered with the Ukrainian State Tax Service (ДПС). The module automatically creates fiscal receipts for every paid order and issues return receipts when refunds are processed.

Receipts are generated in the background via Magento's message queue, keeping your checkout experience fast. Each receipt is registered with the tax service and becomes available with a fiscal code, QR code, and PDF.

---

## What It Does

- Automatically creates **sale receipts** in Checkbox when a Magento invoice is created
- Automatically creates **return receipts** in Checkbox when a Magento credit memo (refund) is issued
- Manages cashier **shifts** — opens and closes shifts with auto-scheduling and async status polling
- Supports **PDF, QR code, PNG, HTML, and text** formats for every registered receipt
- Provides **X-Reports**, **Periodical Reports**, and advanced **report search** from the admin
- **Tax code synchronization** from your Checkbox account into a multiselect config field
- **Service receipts** for non-order cash transactions (cash deposit / withdrawal)
- Sends receipt data to customers via **email or SMS** directly through Checkbox (configurable)
- Receives real-time status updates from Checkbox via **webhook**, with HMAC-SHA256 signature verification
- **Webhook management from the admin panel** — register, inspect, or delete the Checkbox webhook without touching any API directly; the signing secret is captured and saved automatically
- **Selective fiscalization by payment method** — optionally restrict fiscalization to specific Magento payment methods, so this module doesn't double-fiscalize sales already handled by another fiscal integration
- Displays **Cash Register info** (ФН ПРРО, serial number, status) in the admin shift panel
- **Idempotency** — each receipt uses a UUID to prevent duplicate fiscal documents on retry
- **Return receipts** are automatically linked to the original sale receipt via `related_receipt_id`

---

## Requirements

| Requirement | Version / Note |
|---|---|
| Adobe Commerce / Magento Open Source | 2.4.4 or higher |
| PHP | 8.1 or higher |
| MaGuru Core | Must be installed first |
| Checkbox account | Active account with a registered cashier (касир) and license key |
| Magento Cron | Must be running for background receipt processing |

---

## Installation

```bash
composer require maguru/module-checkbox-fiscal
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

Verify:

```bash
bin/magento module:status MaGuru_CheckboxFiscal
```

---

## Configuration

Navigate to **Stores → Configuration → MaGuru → Checkbox Fiscal**.

---

### Section 1: General

| Setting | Description | Default |
|---|---|---|
| **Enable** | Activates the Checkbox integration | No |
| **API URL** | Checkbox API endpoint | `https://api.checkbox.in.ua/api/v1` |
| **Login** | Cashier login from your Checkbox account | — |
| **Password** | Cashier password (stored encrypted) | — |
| **License Key** | Your Checkbox license key (X-License-Key header, stored encrypted) | — |
| **Default Tax Codes** | Multiselect of tax codes from your Checkbox account to apply to all receipt items | — |
| **Debug Logging** | Writes detailed API activity to the log file | No |
| **Max Retry Attempts** | Number of times to retry a failed receipt before marking it FATAL | 5 |
| **Pending Receipt Timeout (minutes)** | Receipts stuck in PENDING status longer than this will be marked ERROR automatically | 30 |
| **API Request Timeout (seconds)** | Maximum time to wait for a Checkbox API response | 30 |
| **API Connect Timeout (seconds)** | Maximum time to wait while connecting to Checkbox API | 10 |
| **Webhook Secret Key** | HMAC-SHA256 secret used to verify incoming webhooks. **Auto-populated** — you never type this in yourself. | — |

> **Webhook Secret:** Don't fill this in manually. Register the webhook from **Shift Management → Webhook** (see the Webhook section below) — Checkbox generates the secret and the module saves it here automatically. If this field is empty, incoming webhooks are rejected outright (fail-closed) and logged as a warning — this is expected until you register the webhook once.

---

### Section 2: Shift Management

| Setting | Description | Default |
|---|---|---|
| **Auto Open Shift** | Automatically opens a cashier shift before creating a receipt if no shift is currently open | Yes |
| **Auto Close Time** | Time (HH:MM) at which to automatically close the shift daily (leave blank to disable) | — |

> It is recommended to enable **Auto Open Shift** so that receipt creation is never blocked by an accidentally closed shift.

> **Async shift opening:** When a shift is opened, Checkbox processes it asynchronously (HTTP 202). The module automatically polls the shift status until it reaches OPENED (up to 10 attempts, 500ms interval). This is transparent and requires no manual action.

---

### Section 3: Receipt Settings

| Setting | Description | Default |
|---|---|---|
| **Fiscalize Only These Payment Methods** | Multiselect of Magento payment methods. Empty = fiscalize every payment method (default). Select specific methods to fiscalize only those. | (empty — all methods) |
| **Cash Payment Methods** | Magento payment method codes that map to the CASH type in Checkbox (e.g., `checkmo,free`). All others are treated as cashless. | checkmo, free |
| **Send Email** | Send the fiscal receipt link to the customer via email after successful fiscalization | No |
| **Send Phone / SMS** | Send the fiscal receipt to the customer's phone number via SMS/Viber | No |

> **Running another fiscal module too?** If you also use a module like **MaGuru MonoFiscal** that fiscalizes a specific payment method on its own (e.g. `monopay`), set **Fiscalize Only These Payment Methods** to every method *except* that one. Otherwise the same sale gets fiscalized twice — once by each module.

> **Sync Tax Codes first:** The Default Tax Codes multiselect is populated after you sync tax codes from Checkbox. See the **Tax Codes Sync** section in Shift Management below.

---

### Section 4: Billing Notifications

| Setting | Description | Default |
|---|---|---|
| **Low SMS Balance Threshold** | Send an admin notification when the Checkbox SMS balance drops below this number | 10 |
| **Billing Block Warning (days)** | Send an admin notification when the account's billing block date is within this many days | 3 |

---

## Admin Panels

### Receipts Grid

**MaGuru → Checkbox Fiscal → Receipts**

The Receipts grid shows every fiscal receipt record created by the module.

| Column | Description |
|---|---|
| **ID** | Internal record number |
| **Order #** | Magento order increment ID |
| **Invoice #** | Magento invoice increment ID (sale receipts) |
| **Credit Memo #** | Magento credit memo increment ID (return receipts) |
| **Type** | `sale` — payment receipt; `return` — refund receipt; `service` — manual service receipt |
| **Status** | Current receipt status (see table below) |
| **Amount** | Receipt amount in UAH |
| **Fiscal Code** | Receipt fiscal number assigned by the tax service (available once status is DONE) |
| **Shift ID** | Checkbox shift identifier at the time of receipt creation |
| **Retry Count** | Number of retry attempts for failed receipts |
| **Actions** | Download PDF; view QR code |

#### Receipt Statuses

| Status | Meaning |
|---|---|
| **PENDING** | Queued for processing by the message queue consumer; not yet sent to Checkbox |
| **CREATED** | Sent to Checkbox, awaiting fiscal registration with the tax service |
| **DONE** | Successfully registered with the tax service; receipt is fiscally valid |
| **ERROR** | Processing failed; will be retried automatically up to Max Retry Attempts |
| **FATAL** | Failed after maximum retry attempts; requires manual attention — admin notification is sent |

> **PENDING cleanup:** If a receipt stays in PENDING for longer than the configured timeout (default: 30 minutes), it is automatically moved to ERROR status by the cleanup cron and re-queued for retry.

#### Mass Action: Retry Failed

Select multiple ERROR or FATAL receipts in the grid and choose **Retry Failed** from the Actions dropdown to re-queue them for processing in one step.

> Retrying uses the same idempotency UUID that was assigned when the receipt was first created, preventing duplicate fiscal documents.

---

### Shift Management

**MaGuru → Checkbox Fiscal → Shift Management**

The Shift Management page is the operational control center for your cashier shift and Checkbox account.

---

#### Shift Status

Shows whether a cashier shift is currently **open** or **closed**, with the shift ID.

- **Open Shift** — opens a new cashier shift and waits for Checkbox to confirm it is OPENED
- **Close Shift** — closes the active shift and waits for confirmation
- **Refresh Status** — reloads the current shift status from Checkbox

> A shift must be open for receipts to be created. If Auto Open Shift is enabled, the module handles this automatically.

---

#### Test Connection

Verifies that your API credentials (Login, Password, License Key) are valid and that Checkbox is reachable.

- On success: displays the cashier name associated with the credentials
- On failure: displays an error message; check your credentials in the configuration

---

#### Ping ДПС

Checks whether the **State Tax Service (ДПС)** is currently available and accepting fiscal registrations.

A green response means the tax service is reachable. A red or warning response means the tax service is temporarily unavailable — receipts sent during this period will remain in CREATED status in Checkbox until connectivity is restored.

> Run this check if you suspect that receipts are not progressing from CREATED to DONE.

---

#### Cash Register Info

Displays technical information about the cash register associated with your License Key:

| Field | Description |
|---|---|
| **Title** | Cash register name from Checkbox |
| **ФН ПРРО** | Fiscal number of the software cash register (from the tax service) |
| **Serial** | Internal serial number |
| **Status** | Current registration status |
| **Type** | Cash register type |
| **Address** | Registered business address |
| **Offline mode** | Whether the register is currently in offline mode |

Click **Cash Register Info** to fetch and display the current data.

---

#### Service Receipt

Creates a **service receipt** — a manual cash transaction record not tied to a Magento order. Use this for:

- Recording a cash deposit into the register (cash reinforcement)
- Recording a cash withdrawal (collection)

Fill in the amount (UAH) and an optional comment, then click **Create Service Receipt**.

---

#### Tax Codes Sync

Fetches the list of available tax codes from your Checkbox account and stores them in Magento.

Click **Sync Tax Codes** to refresh. After syncing, the tax codes become available in the **Default Tax Codes** multiselect in the configuration.

---

#### X-Report

Generates an **X-Report** — a running summary of the current shift's transactions (totals, receipt counts, etc.) without closing the shift.

Click **Generate X-Report** to view the current shift summary.

---

#### Periodical Report

Generates a summary report for a specified date range. Enter **From** and **To** dates and click **Generate Report**.

---

#### Check Billing Status

Displays your Checkbox account's billing status and SMS balance on demand:

| Field | Description |
|---|---|
| **Billing Status** | Current account billing status |
| **Billing Units** | Remaining billing units |
| **Block Date** | Date the account will be blocked for non-payment, if applicable |
| **SMS Enabled** | Whether SMS/Viber receipt delivery is currently enabled for the account |
| **SMS Balance** | Remaining SMS credit |

A daily background check also runs automatically (see **Cron Jobs** below) and sends an admin notification before the account is blocked or SMS delivery stops — you don't have to check this manually to be warned.

---

#### Recent Shifts

A table showing the history of recent cashier shifts with their status, open time, close time, and shift ID.

---

### Admin Order View

A **Checkbox Fiscal Receipts (ПРРО)** section appears on every Magento order view page. It shows all receipts associated with that order:

| Column | Description |
|---|---|
| **Type** | `sale`, `return`, or `service` |
| **Status** | Current receipt status, shown as a colored badge |
| **Amount** | Receipt amount |
| **Fiscal Code** | Tax service fiscal code |
| **DPS / Actions** | Link to the tax service's public verification page; PDF download once fiscalized |
| **QR Code** | QR code image (DONE receipts only) |

**Create Receipt** / **Create Return Receipt** buttons appear above the table whenever the order has a paid invoice (or a credit memo) without a fiscalized receipt yet — use them to manually trigger fiscalization if the automatic queue/webhook path didn't produce one. Both buttons check Checkbox for an already-accepted receipt before submitting, so clicking them again on a receipt that's merely awaiting webhook confirmation won't create a duplicate.

**Validate Receipt** appears next to **Create Receipt** and checks the payload against Checkbox without creating anything — no shift, no database row, no submission. Use it to confirm a payload is well-formed before actually fiscalizing, or to diagnose why a receipt keeps failing.

### Customer-Facing Receipts

Once a receipt reaches **DONE**, a link to it also appears on the storefront, on the customer's order view page in **My Account**. Only fiscalized receipts are shown — pending or failed internal states are never exposed to the customer. The link opens Checkbox's `tax_url`, the State Tax Service's official public receipt-verification page (`cabinet.tax.gov.ua`) — this is the same destination every fiscal receipt in Ukraine links to, sandbox or production.

---

## Webhook

### What the Webhook Is For

Checkbox sends real-time status updates (receipt registered, receipt failed) to your store via webhook, so a receipt's status updates immediately instead of waiting for the next background cron cycle. Registering it is optional — without it, receipts still update via the sync cron every 15 minutes — but webhooks make status changes near-instant.

### Registering the Webhook (Admin UI)

Go to **MaGuru → Checkbox Fiscal → Shift Management** and scroll to the **Webhook** section:

1. The **Webhook URL** field is pre-filled with the correct URL for your store — you normally don't need to change it
2. Click **Set Webhook**
3. Checkbox registers the URL and generates a signing secret, which the module captures from the response and saves automatically into **Webhook Secret Key** (encrypted) — you never see or type the secret yourself
4. Use **Get Current** to inspect the currently registered webhook (URL, registration date, last delivery error if any) and **Delete** to remove it

The webhook receiver endpoint itself is:

```
POST https://yourstore.com/checkbox_fiscal/checkbox/webhook
```

You don't need to know this URL to use the feature — the admin UI handles it — but it's useful for troubleshooting (see FAQ below).

**Important:** The module also sets `callback_url` to this same URL on every receipt payload it sends to Checkbox, as a per-receipt fallback. Both paths point at the same place.

### Webhook Security (HMAC)

Every incoming webhook is verified using HMAC-SHA256 over the raw request body, using the secret saved in **Webhook Secret Key**. Requests with a missing or invalid signature are silently rejected and logged as a warning — this fails closed by design: if no secret is configured yet, **all** incoming webhooks are rejected until you register one via the admin UI.

---

## CLI Commands

| Command | Description |
|---|---|
| `bin/magento checkbox:receipt:retry` | Retry all ERROR receipts (up to the configured limit) |
| `bin/magento checkbox:receipt:retry --id=N` | Retry a specific receipt by its internal ID |
| `bin/magento checkbox:receipt:retry --force` | Retry both ERROR and FATAL receipts |
| `bin/magento checkbox:receipt:retry --limit=50` | Limit the number of receipts to retry in one run |
| `bin/magento checkbox:receipt:sync-status --id=N` | Fetch a receipt's real status from Checkbox and apply it locally (webhook fallback) |
| `bin/magento checkbox:receipt:sync-status --limit=50` | Sync all CREATED receipts still awaiting confirmation |
| `bin/magento checkbox:receipt:validate --order=<increment id>` | Check the order's receipt payload against Checkbox without creating anything — diagnostic only |
| `bin/magento checkbox:shift:status` | Show the current cashier shift status |
| `bin/magento checkbox:shift:open` | Open the cashier shift |
| `bin/magento checkbox:shift:close` | Close the cashier shift |
| `bin/magento checkbox:auth:ping` | Test API credentials and ping the tax service (ДПС) |
| `bin/magento checkbox:tax:sync` | Sync tax codes from Checkbox |
| `bin/magento checkbox:report:xreport` | Generate an X-Report and display in the terminal |

---

## Cron Jobs

| Job | Schedule | What It Does |
|---|---|---|
| Retry failed receipts | Every 6 hours | Automatically retries ERROR receipts up to Max Retry Attempts; marks as FATAL when limit is reached and sends admin notification |
| Sync CREATED receipts | Every 15 minutes | Fetches the real status of receipts still awaiting webhook confirmation — the safety net if a webhook is missed or fails to deliver |
| Auto-close shift | Every minute | Checks if the current time matches Auto Close Time and closes the shift |
| Cleanup stuck PENDING | Every 5 minutes | Moves PENDING receipts older than the configured timeout to ERROR status |
| Check billing status | Daily at 09:00 | Checks the account's billing block date and SMS balance; sends an admin notification if either is running low |

---

## Frequently Asked Questions

**Q: Receipts are showing PENDING and not progressing. What should I check?**

PENDING receipts are processed by the Magento background queue consumer. Check:
1. Magento cron is running: `bin/magento cron:status`
2. The queue consumer is active (for `db` queue, cron handles this automatically)
3. The Checkbox integration is **Enabled** in configuration
4. If PENDING for longer than the configured timeout (default: 30 min), the cleanup cron will move them to ERROR automatically and they will be retried

---

**Q: A receipt shows ERROR with "Shift is closed". How do I fix it?**

Open the shift from the Shift Management page, or enable **Auto Open Shift** in configuration. After the shift is open, use the **Retry Failed** mass action in the Receipts grid, or run `bin/magento checkbox:receipt:retry`.

---

**Q: A receipt reached FATAL status. What should I do?**

FATAL means the receipt failed after reaching the maximum retry limit:
1. Find the receipt in the Receipts grid — check the error message
2. Resolve the underlying issue (shift, credentials, tax service availability)
3. Retry: `bin/magento checkbox:receipt:retry --id=N --force`
4. Or select it in the grid and use **Retry Failed** (FATAL receipts are included)

---

**Q: What is the License Key and where do I find it?**

The License Key (`X-License-Key`) comes from your Checkbox account under **Settings → Licenses**. It is specific to a cash register (каса) — different registers have different license keys.

---

**Q: Can I issue a receipt for a cash transaction that did not go through the online store?**

Yes. Use the **Service Receipt** form on the Shift Management page to create a manual cash deposit or withdrawal receipt.

---

**Q: The QR code on a DONE receipt — what does it link to?**

It links to `cabinet.tax.gov.ua`, the Ukrainian State Tax Service's online portal, where the fiscal receipt can be publicly verified by its fiscal code. This is the standard Ukrainian fiscal receipt verification mechanism.

---

**Q: Does this module work with all Magento payment methods?**

By default, yes — it fiscalizes every Magento invoice regardless of payment method. The payment type on the receipt (CASH vs CASHLESS) is determined by your **Cash Payment Methods** configuration — payment method codes listed there produce CASH receipts; all others produce CASHLESS receipts.

If you want to *exclude* certain payment methods entirely (for example because another module already fiscalizes them), use **Fiscalize Only These Payment Methods** to select exactly which methods this module should handle.

---

**Q: What happens if the tax service (ДПС) is temporarily unavailable?**

The receipt is sent to Checkbox and stays in CREATED status while Checkbox waits for the tax service. Checkbox handles the ДПС retry automatically. Once registered, the module updates the receipt via webhook or on the next background cron run. Use **Ping ДПС** to check current availability.

---

**Q: I changed my credentials. How do I test the new settings before any orders come in?**

Use the **Test Connection** button on the Shift Management page. It signs in with the configured credentials and displays the cashier name on success, or an error message on failure.

---

**Q: I got an admin notification about billing or SMS balance. What do I do?**

Log into your Checkbox account and top up the balance or resolve the billing issue there — this module only reads and reports the status, it cannot pay or adjust billing on your behalf. Use **Check Billing Status** on the Shift Management page to confirm the issue is resolved; the notification thresholds (days before block, minimum SMS balance) can be adjusted under **Billing Notifications** in the configuration.

---

**Q: Webhooks are not updating receipt statuses. What should I check?**

1. Go to **Shift Management → Webhook** and click **Get Current** — confirm a webhook is actually registered and the URL is correct (`https://yourstore.com/checkbox_fiscal/checkbox/webhook`)
2. If none is registered, click **Set Webhook** — this also fixes a missing **Webhook Secret Key**, since the secret is only ever populated by registering through this button
3. Verify your store is publicly accessible from the internet (Checkbox must be able to reach it to deliver webhooks)
4. Check `var/log/checkbox_fiscal.log` (if Debug Logging is enabled) for incoming webhook entries and rejection warnings
5. Even without webhooks, receipts update automatically via the sync cron every 15 minutes

---

## Support

Before contacting support, please gather:

1. Receipt ID from the Receipts grid, its status, and the error message
2. Whether the shift was open at the time (visible in Recent Shifts)
3. Result of **Test Connection** and **Ping ДПС** on the Shift Management page
4. Contents of `var/log/checkbox_fiscal.log` if Debug Logging is enabled

---

*MaGuru Checkbox Fiscal — part of the MaGuru Extension Suite for Adobe Commerce*
