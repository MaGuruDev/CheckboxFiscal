# Changelog — MaGuru_CheckboxFiscal

## 1.0.0 — 2026-05-19

### Added
- `AuthClientInterface` / `AuthClient` — cashier sign-in with encrypted password and license key; JWT stored via `TokenManager` in `core_config_data`
- `ReceiptClientInterface` / `ReceiptClient` — create sale and return fiscal receipts; fetch receipt by ID; PDF and QR endpoints
- `ShiftClientInterface` / `ShiftClient` — open, close, get current shift status, shift history
- `CashRegisterClientInterface` / `CashRegisterClient` — cash register info retrieval
- `TaxClientInterface` / `TaxClient` — pull VAT tax codes from Checkbox API
- `ReportClientInterface` / `ReportClient` — X-report and periodical report generation
- `WebhookClientInterface` / `WebhookClient` — webhook registration and management
- `CheckboxReceiptServiceInterface` / `CheckboxReceiptService` — orchestrates sale/return receipt creation with payload building and error handling
- `ShiftManagementInterface` / `ShiftManagement` — shift open/close orchestration with auto-open on first receipt
- `ReceiptRepositoryInterface` / `ReceiptRepository` — CRUD for `maguru_checkbox_fiscal_receipt` table
- Observer `CreateSaleReceiptAfterInvoicePay` — enqueues sale receipt on `sales_order_invoice_pay`
- Observer `CreateReturnReceiptAfterCreditMemo` — enqueues return receipt on `sales_order_creditmemo_save_after`
- Queue consumers: `SaleReceiptConsumer`, `ReturnReceiptConsumer` (async, default `db` backend)
- Admin receipt grid (`MaGuru → Checkbox → Receipts`): status column, QR view, PDF download, service receipt, mass retry
- Admin shift panel (`MaGuru → Checkbox → Shift`): open/close buttons, current status, shift history
- Admin order view: fiscal receipt block with status and QR code link
- Admin config: Test Connection button, Cash Register Info widget, Webhook management, Tax Codes sync
- `FatalReceiptNotifier` — admin email alert when receipt fails beyond max retries
- Webhook endpoint `POST /checkbox/webhook` with HMAC signature validation
- Cron: auto-close shift at configured time; cleanup stale pending receipts; retry failed receipts
- CLI: `checkbox:auth:ping`, `checkbox:shift:open`, `checkbox:shift:close`, `checkbox:shift:status`, `checkbox:receipts:retry`, `checkbox:report:x-report`, `checkbox:tax:sync`
- `AbstractCheckboxClient` — base Guzzle client with JWT auth header, error mapping, and debug logging
- Exception: `CheckboxApiException`
- Virtual logger → `var/log/checkbox_fiscal.log`
- 185 unit tests, PHPStan Level 8
