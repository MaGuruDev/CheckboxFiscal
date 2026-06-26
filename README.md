# MaGuru CheckboxFiscal — Checkbox ПРРО Direct Fiscal Integration for Magento 2

**PAID** fiscalization module. Standalone, payment-method-agnostic integration with Checkbox ПРРО API: sale and return receipts, shift lifecycle, tax sync, webhook, and admin receipt management.

---

## Requirements

| Component | Version |
|-----------|---------|
| Magento Open Source / Adobe Commerce | 2.4.4+ |
| PHP | 8.1+ |
| ext-json | any |
| guzzlehttp/guzzle | ^7.5 |
| MaGuru_Core | ^1.0 |

---

## Installation

```bash
composer require maguru/module-checkbox-fiscal
bin/magento module:enable MaGuru_CheckboxFiscal
bin/magento setup:upgrade
bin/magento cache:flush
```

---

## Configuration

**Stores → Configuration → MaGuru → Checkbox Fiscal**

| Field | Description |
|-------|-------------|
| Enabled | Enable/disable the integration |
| API URL | Checkbox API base URL |
| Login | Cashier login |
| Password | Cashier password (encrypted) |
| License Key | Cash register license key (encrypted) |
| Tax Codes | Tax code mapping (VAT groups) |
| Debug | Write detailed request/response logs to `var/log/checkbox_fiscal.log` |
| Max Retries | Number of retry attempts for failed receipts |
| Pending Timeout | Minutes before a pending receipt is considered stale |
| HTTP Timeout / Connect Timeout | Guzzle request and TCP timeouts |
| Webhook Secret | HMAC secret for incoming Checkbox webhook validation |
| Auto Open Shift | Automatically open shift on first receipt of the day |
| Auto Close Time | Cron time for automatic shift close (HH:MM) |
| Cash Payment Methods | Magento payment method codes treated as cash for fiscal purposes |
| Send Email / Phone | Include customer email/phone in the fiscal receipt |

---

## Features

- **Sale receipts** — fiscal receipt created automatically on `sales_order_invoice_pay`; async via message queue
- **Return receipts** — fiscal return created automatically on `sales_order_creditmemo_save_after`; async via message queue
- **Shift management** — open and close shifts from admin panel (`MaGuru → Checkbox → Shift`); shift history; auto-open on first receipt; cron-based auto-close
- **Cash register info** — view connected cash register details from admin config
- **Tax sync** — pull tax codes from Checkbox API via admin action or CLI
- **Webhook** — `POST /checkbox/webhook` for incoming Checkbox status pushes with HMAC signature validation; admin webhook registration UI
- **Receipt grid** — dedicated admin grid (`MaGuru → Checkbox → Receipts`) with QR code view, PDF download, service receipt creation, and mass retry
- **Order view** — fiscal receipt block on admin order page with receipt status and QR code link
- **Fatal notifications** — admin email alert when a receipt fails beyond max retries (`FatalReceiptNotifier`)
- **Queue** — `SaleReceiptConsumer`, `ReturnReceiptConsumer` (async, default `db` backend; switchable to `amqp` via `env.php`)
- **Cron** — auto-close shift; cleanup stale pending receipts; retry failed receipts
- **CLI** — `checkbox:auth:ping`, `checkbox:shift:open`, `checkbox:shift:close`, `checkbox:shift:status`, `checkbox:receipts:retry`, `checkbox:report:x-report`, `checkbox:tax:sync`
- **Exception hierarchy** — `CheckboxApiException`

---

## Developer Notes

Inject interfaces, never concrete classes:

```php
use MaGuru\CheckboxFiscal\Api\CheckboxReceiptServiceInterface;
use MaGuru\CheckboxFiscal\Api\ShiftManagementInterface;
```

Token is stored encrypted in `core_config_data` and managed via `TokenManager`. All API calls go through typed client interfaces (`AuthClientInterface`, `ReceiptClientInterface`, `ShiftClientInterface`, `TaxClientInterface`, `ReportClientInterface`, `WebhookClientInterface`, `CashRegisterClientInterface`).

---

## Tests

```bash
bin/clinotty php vendor/bin/phpunit -c app/code/MaGuru/CheckboxFiscal/Test/Unit/phpunit.xml
```

185 unit tests · PHPStan Level 8 ✅

---

## Support

- Email: maguru.sup@gmail.com
- Issues: via Magento Marketplace order page

---

## License

Proprietary
