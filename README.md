<a id="ukrainian"></a>

# Checkbox ПРРО для Magento 2 — автоматична фіскалізація замовлень

**Українська** · [English](#english)

**MaGuru CheckboxFiscal** — модуль інтеграції інтернет-магазину на Magento 2 (Magento Open Source та Adobe Commerce) із сервісом **Checkbox (Чекбокс) ПРРО**. Він автоматично створює **фіскальні чеки** продажу і повернення для оплачених замовлень, відкриває й закриває касові зміни, показує статус кожного чека в адмінці та сповіщує, якщо чек не пройшов фіскалізацію. Працює з будь-яким способом оплати: картка, післяплата, готівка, Monobank, LiqPay та інші.

Якщо ви шукали «ПРРО для Magento», «РРО для інтернет-магазину на Magento 2», «інтеграція Checkbox з Magento», «фіскалізація чеків Magento» або «Magento Checkbox ПРРО для ФОП» — це саме те, що потрібно.

> Модуль комерційний. Питання щодо роботи й підтримки — maguru.sup@gmail.com.

---

## Що вирішує модуль

Інтернет-магазин, який приймає оплату від покупців, зазвичай має реєструвати розрахунки через РРО/ПРРО (точні вимоги з'ясуйте у вашого бухгалтера). Без інтеграції фіскальні чеки доводиться створювати вручну або окремою програмою, а це помилки, дублі й загублені чеки. Модуль бере це на себе:

- чек створюється автоматично, коли рахунок (invoice) оплачений, і чек повернення — коли створено кредит-мемо (credit memo);
- **чек не дублюється і не губиться**: ідентифікатор чека створюється до запиту й не змінюється при повторах, повтор не створює другий чек, а чек, який завис, повторюється й синхронізується автоматично;
- менеджер бачить стан каси й чеків в одному місці та отримує сповіщення, коли щось пішло не так.

## Можливості

**Чеки**
- Чеки продажу та повернення, створення через чергу повідомлень (за замовчуванням `db`, можна `amqp`), а не під час оформлення замовлення.
- Баланс чека: знижки, доставка, податки; збіг суми рядків і оплати гарантується.
- Податкові літери за податковим класом товару, код УКТЗЕД з атрибута товару.
- Чек для клієнта: на сторінці замовлення покупець бачить посилання на перевірку чека в ДПС.
- Відстеження доставки чека клієнту (email/SMS) і кнопка «Надіслати ще раз».
- Грід чеків в адмінці: QR-код, PDF, службові чеки (внесення/винесення), масовий повтор.

**Зміни та каса**
- **Автоматичне відкриття зміни** — коли чеку потрібна зміна, і/або щодня о заданий час.
- **Автоматичне закриття зміни** щодня о заданий час (за часовим поясом сайту), із запасом на запізнення cron.
- Ручне керування зміною, історія змін, X-звіт, періодичний звіт, інформація про касу.
- Кілька кас: окрема каса (логін, ліцензійний ключ) на кожен вебсайт.

**Надійність і контроль**
- Webhook від Checkbox із перевіркою підпису HMAC-SHA256, а як запасний варіант — синхронізація статусів за cron.
- Сповіщення адміністратору: чек завис і не підтверджений Checkbox, чек остаточно не вдався (FATAL), закінчується баланс SMS, наближається блокування рахунку.
- **Майстер першого запуску**: ввели логін, пароль і ліцензійний ключ — модуль перевірив зʼєднання, завантажив податкові коди й запропонував увімкнути фіскалізацію.
- Блок «Готовність каси» зі зрозумілими підказками, що ще налаштувати.
- Інтерфейс і підказки українською та англійською.

## Швидкий старт

1. Встановіть модуль (нижче) і відкрийте **MaGuru → Checkbox Fiscal → Shift Management**.
2. У картці «Налаштування цієї каси» введіть логін касира, пароль і ліцензійний ключ каси з кабінету Checkbox, натисніть «Зберегти й перевірити зʼєднання».
3. Натисніть «Увімкнути фіскалізацію». Далі кожен оплачений рахунок автоматично отримає фіскальний чек.

> **Тестування.** Тестовий касир і тестова каса Checkbox дають повністю тестове налаштування: реальні чеки до податкової не надсилаються. Модуль показує, чи підключений тестовий касир.

> **Валюта.** Чеки формуються в гривнях (UAH) за сумами у валюті замовлення; базова валюта магазину значення не має, конвертація не виконується. Для замовлення в іншій валюті чек не створюється.

## Вимоги

| Компонент | Версія |
|-----------|--------|
| Magento Open Source / Adobe Commerce | 2.4.4+ |
| PHP | 8.1 – 8.5 |
| ext-json | будь-яка |
| guzzlehttp/guzzle | ^7.4 |
| MaGuru_Core | ^1.0 |

Обліковий запис Checkbox із тестовим або реальним касиром і ліцензійним ключем каси.

## Встановлення

```bash
composer require maguru/module-checkbox-fiscal
bin/magento module:enable MaGuru_CheckboxFiscal
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

Для роботи черг і щоденних завдань на сервері мають працювати cron Magento і споживачі черг.

## Налаштування

**Stores → Configuration → MaGuru → Checkbox ПРРО Fiscal**

| Поле | Опис |
|------|------|
| Enabled | Увімкнути інтеграцію |
| Cashier Login / Password | Логін і пароль касира (пароль зберігається зашифрованим) |
| License Key | Ліцензійний ключ каси (зашифровано) |
| Default Tax Letter Codes | Літери податків за замовчуванням |
| Tax Codes by Product Tax Class | Таблиця «податковий клас товару → літери податків Checkbox»; порожні літери = без податку; доставка за податковим класом доставки |
| UKTZED Code Attribute | Атрибут товару з кодом УКТЗЕД (порожньо = не надсилати) |
| Fiscalize Only These Payment Methods | Порожньо = фіскалізувати всі способи оплати; оберіть конкретні, якщо частину фіскалізує інший модуль |
| Cash Payment Methods | Способи оплати, які вважаються готівкою |
| Send Receipt by Email / SMS | Передавати email і телефон клієнта в чек |
| Auto-open Shift | Відкривати зміну автоматично, коли чеку вона потрібна |
| Open Shift Every Day At | Час (ГГ:ХХ) щоденного відкриття зміни; порожньо = вимкнено |
| Auto-close Shift Time | Час (ГГ:ХХ) щоденного закриття зміни; порожньо = вимкнено |
| Catch-up Window | Скільки хвилин після заданого часу ще виконувати пропущене відкриття/закриття (за замовчуванням 15) |
| Webhook Secret Key | Секрет підпису webhook; заповнюється автоматично після реєстрації webhook у Shift Management |
| Max Retry Attempts, Pending Timeout, Alert About Receipts Waiting for Fiscalization, API timeouts | Повтори, таймаути, сповіщення про зависші чеки (за замовчуванням 60 хв) |
| Debug Logging | Детальний лог запитів у `var/log/checkbox_fiscal.log` |

Кожне поле має підказку на сторінці налаштувань. Час відкриття й закриття зміни читається за годинником часового поясу вебсайту (Stores → Configuration → General → Locale Options).

### Кілька кас (по одній на вебсайт)

Кожен вебсайт може мати власну касу Checkbox: перемкніть область налаштувань на вебсайт і задайте його логін, пароль, ліцензійний ключ, податки, способи оплати та параметри змін. Вебсайт, який нічого не задає, успадковує область за замовчуванням.

- Чек, його зміна й токен належать вебсайту замовлення; повтори, синхронізація й webhook працюють з касою цього вебсайту.
- Вебсайти з однаковими логіном і ліцензійним ключем ділять одну касу: зміна відкривається раз, щоденні завдання виконуються раз.
- У Shift Management є перемикач каси; кожна CLI-команда приймає `--website=<id|code>`; REST-методи керування зміною приймають необов'язкове поле `website`.

## Питання і відповіді

**Як підключити Checkbox до Magento 2?**
Встановіть модуль через Composer, відкрийте Shift Management і пройдіть майстер першого запуску: логін, пароль, ліцензійний ключ, перевірка зʼєднання, увімкнення.

**Чи потрібен окремий РРО для інтернет-магазину на Magento?**
Модуль сам створює фіскальні чеки через ПРРО Checkbox, окрема програма для чеків замовлень не потрібна. Які саме розрахунки підлягають фіскалізації у вашому випадку, уточніть у бухгалтера.

**Чи працює модуль з будь-яким способом оплати?**
Так, модуль не залежить від платіжного методу. Можна обмежити фіскалізацію вибраними способами оплати, якщо частину чеків створює інший модуль.

**Що буде, якщо Checkbox тимчасово недоступний?**
Чек не втрачається: його буде повторено автоматично, а якщо він надто довго не підтверджується, адміністратор отримає сповіщення.

**Чи можна використовувати кілька кас або кілька вебсайтів?**
Так, окрема каса на кожен вебсайт; вебсайти з однаковими обліковими даними діляться однією касою.

**Чи є тестовий режим?**
Використайте тестового касира й тестову касу Checkbox: чеки не потраплятимуть до податкової.

## Для розробників

Використовуйте інтерфейси, а не конкретні класи:

```php
use MaGuru\CheckboxFiscal\Api\CheckboxReceiptServiceInterface;
use MaGuru\CheckboxFiscal\Api\ShiftManagementInterface;
```

Токен зберігається зашифрованим у `core_config_data` (`TokenManager`). Усі виклики API йдуть через типізовані клієнти (`AuthClientInterface`, `ReceiptClientInterface`, `ShiftClientInterface`, `TaxClientInterface`, `ReportClientInterface`, `WebhookClientInterface`, `CashRegisterClientInterface`).

**CLI:** `checkbox:auth:ping`, `checkbox:shift:open`, `checkbox:shift:close`, `checkbox:shift:status`, `checkbox:receipt:retry`, `checkbox:receipt:sync-status`, `checkbox:receipt:validate`, `checkbox:report:x-report`, `checkbox:tax:sync` (усі приймають `--website`).

**REST:** `POST /V1/checkbox-fiscal/shift/open` і `/close` (необов'язкове поле `website`).

**Webhook:** `POST /checkbox_fiscal/checkbox/webhook` з підписом HMAC-SHA256.

**Події:**

| Подія | Дані | Коли |
|-------|------|------|
| `checkbox_fiscal_before_sale_receipt` | `transport` (`payload`, `receipt`) | перед відправкою чека продажу; змініть `payload` у transport |
| `checkbox_fiscal_before_return_receipt` | `transport` (`payload`, `receipt`) | те саме для чека повернення |
| `checkbox_fiscal_receipt_done` | `receipt` | **один раз**, коли чек продажу чи повернення стає `DONE` (перша відправка, повтор, синхронізація або webhook) |
| `checkbox_fiscal_receipt_fatal` | `receipt`, `receipt_id`, `order_id` | чек вичерпав кількість повторів і став `FATAL` |
| `checkbox_fiscal_shift_opened` | `shift_id` | зміну відкрито |
| `checkbox_fiscal_shift_closed` | `result` | зміну закрито |

## Якість

```bash
bin/clinotty php vendor/bin/phpunit -c app/code/MaGuru/CheckboxFiscal/Test/Unit/phpunit.xml
```

828 юніт-тестів · 385 інтеграційних тестів (реальна БД, підроблений Checkbox API, два вебсайти) · PHPStan рівень 8. Інтеграційні тести ніколи не звертаються до мережі. Додатково модуль перевірено на тестовій касі Checkbox.

## Підтримка

- Email: maguru.sup@gmail.com
- Звернення: через сторінку замовлення на Magento Marketplace

## Ліцензія

Proprietary (комерційна). Див. `LICENSE.txt`.

---

<a id="english"></a>

# Checkbox PRRO (fiscal receipts) for Magento 2

[Українська](#ukrainian) · **English**

**MaGuru CheckboxFiscal** integrates a Magento 2 store (Magento Open Source and Adobe Commerce) with **Checkbox PRRO**, the Ukrainian cloud cash register service. It automatically creates **fiscal receipts** for paid orders and returns, opens and closes cash register shifts, shows the status of every receipt in the admin, and alerts you when a receipt does not go through. It works with any payment method.

If you were looking for "Magento 2 Checkbox integration", "Ukraine fiscal receipts for Magento", "PRRO / RRO for a Magento store" or "Checkbox.ua Magento module" — this is it.

> This is a commercial module. For questions about how it works and for support write to maguru.sup@gmail.com.

---

## What it solves

An online store that takes payments in Ukraine usually has to register sales through an RRO/PRRO (check the exact obligations with your accountant). Without an integration, fiscal receipts are created by hand or in a separate program, which means mistakes, duplicates and lost receipts. The module does this for you:

- a receipt is created automatically when an invoice is paid, and a return receipt when a credit memo is created;
- **no receipt is duplicated or lost**: the receipt id is generated before the request and never changes on retries, a retry never makes a second receipt, and a receipt that got stuck is retried and synchronized automatically;
- a manager sees the state of the cash register and receipts in one place and is notified when something goes wrong.

## Features

**Receipts**
- Sale and return receipts, created through a message queue (`db` by default, `amqp` possible) rather than during checkout.
- Balanced receipts: discounts, shipping and taxes; the sum of the lines always matches the payment.
- Tax letters per product tax class, UKTZED code from a product attribute.
- Customer-facing receipt: the order page links the customer to the tax service verification page.
- Delivery tracking of the receipt to the customer (email/SMS) and a "Send again" button.
- Receipt grid in the admin: QR code, PDF, service receipts (cash deposit/withdrawal), mass retry.

**Shifts and cash register**
- **Automatic shift opening** — when a receipt needs a shift and/or every day at a set time.
- **Automatic shift closing** every day at a set time (in the website's time zone), with a catch-up window for a late cron run.
- Manual shift control, shift history, X-report, periodical report, cash register info.
- Several cash registers: its own register (login, license key) per website.

**Reliability and control**
- Checkbox webhook with HMAC-SHA256 signature check, and a cron status sync as a fallback.
- Admin notifications: a receipt stuck unconfirmed by Checkbox, a receipt that failed for good (FATAL), a low SMS balance, an approaching billing block.
- **First-run wizard**: enter the login, password and license key — the module checks the connection, loads the tax codes and offers to turn fiscalization on.
- A "register readiness" checklist with plain hints on what is left to set up.
- Interface and hints in Ukrainian and English.

## Quick start

1. Install the module (below) and open **MaGuru → Checkbox Fiscal → Shift Management**.
2. In the "Set up this cash register" card enter the cashier login, password and the cash register license key from your Checkbox dashboard, then press "Save and check connection".
3. Press "Turn on fiscalization". From then on every paid invoice gets a fiscal receipt automatically.

> **Testing.** A Checkbox test cashier and test cash register give a fully test setup: no real receipts reach the tax service. The module shows whether a test cashier is connected.

> **Currency.** Receipts are made in hryvnias (UAH) from the amounts in the order currency; the shop's base currency does not matter and nothing is converted. No receipt is created for an order in another currency.

## Requirements

| Component | Version |
|-----------|---------|
| Magento Open Source / Adobe Commerce | 2.4.4+ |
| PHP | 8.1 – 8.5 |
| ext-json | any |
| guzzlehttp/guzzle | ^7.4 |
| MaGuru_Core | ^1.0 |

A Checkbox account with a test or real cashier and a cash register license key.

## Installation

```bash
composer require maguru/module-checkbox-fiscal
bin/magento module:enable MaGuru_CheckboxFiscal
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

Magento cron and the queue consumers must run on the server for the queues and the daily jobs to work.

## Configuration

**Stores → Configuration → MaGuru → Checkbox ПРРО Fiscal**

| Field | Description |
|-------|-------------|
| Enabled | Turn the integration on |
| Cashier Login / Password | Cashier login and password (the password is stored encrypted) |
| License Key | Cash register license key (encrypted) |
| Default Tax Letter Codes | Default tax letters |
| Tax Codes by Product Tax Class | Table "product tax class → Checkbox tax letters"; empty letters = not taxable; shipping follows the shipping tax class |
| UKTZED Code Attribute | Product attribute holding the UKTZED code (empty = not sent) |
| Fiscalize Only These Payment Methods | Empty = fiscalize every payment method; pick specific ones if another module fiscalizes some of them |
| Cash Payment Methods | Payment methods treated as cash |
| Send Receipt by Email / SMS | Pass the customer's email and phone to the receipt |
| Auto-open Shift | Open a shift automatically when a receipt needs one |
| Open Shift Every Day At | Time (HH:MM) of the daily opening; empty = off |
| Auto-close Shift Time | Time (HH:MM) of the daily closing; empty = off |
| Catch-up Window | Minutes after the set time during which a missed open/close is still done (default 15) |
| Webhook Secret Key | Webhook signing secret; filled in automatically after you register the webhook in Shift Management |
| Max Retry Attempts, Pending Timeout, Alert About Receipts Waiting for Fiscalization, API timeouts | Retries, timeouts, stuck-receipt alert (default 60 min) |
| Debug Logging | Detailed request log in `var/log/checkbox_fiscal.log` |

Every field has a hint on the settings page. Shift opening and closing times are read on the clock of the website's time zone (Stores → Configuration → General → Locale Options).

### Several cash registers (one per website)

Each website can have its own Checkbox cash register: switch the configuration scope to a website and set its own login, password, license key, taxes, payment-method options and shift options. A website that sets nothing inherits the Default scope.

- The receipt, its shift and its access token belong to the website of the order; retry, status sync and the webhook use that website's cash register.
- Websites with the same login and license key share one register: the shift is opened once and the daily jobs run once.
- Shift Management has a cash-register selector; every CLI command takes `--website=<id|code>`; the shift REST endpoints take an optional `website` field.

## FAQ

**How do I connect Checkbox to Magento 2?**
Install the module with Composer, open Shift Management and go through the first-run wizard: login, password, license key, connection check, turn on.

**Do I need a separate RRO for a Magento store?**
The module creates fiscal receipts through Checkbox PRRO by itself, so no separate program is needed for order receipts. Which payments must be fiscalized in your case is a question for your accountant.

**Does it work with any payment method?**
Yes, it does not depend on the payment method. You can limit fiscalization to chosen methods if another module creates part of the receipts.

**What happens if Checkbox is temporarily unavailable?**
The receipt is not lost: it is retried automatically, and if it stays unconfirmed for too long the administrator is notified.

**Can I use several cash registers or websites?**
Yes, a separate register per website; websites with the same credentials share one register.

**Is there a test mode?**
Use a Checkbox test cashier and test cash register: receipts do not reach the tax service.

## For developers

Inject interfaces, never concrete classes:

```php
use MaGuru\CheckboxFiscal\Api\CheckboxReceiptServiceInterface;
use MaGuru\CheckboxFiscal\Api\ShiftManagementInterface;
```

The token is stored encrypted in `core_config_data` (`TokenManager`). All API calls go through typed clients (`AuthClientInterface`, `ReceiptClientInterface`, `ShiftClientInterface`, `TaxClientInterface`, `ReportClientInterface`, `WebhookClientInterface`, `CashRegisterClientInterface`).

**CLI:** `checkbox:auth:ping`, `checkbox:shift:open`, `checkbox:shift:close`, `checkbox:shift:status`, `checkbox:receipt:retry`, `checkbox:receipt:sync-status`, `checkbox:receipt:validate`, `checkbox:report:x-report`, `checkbox:tax:sync` (all take `--website`).

**REST:** `POST /V1/checkbox-fiscal/shift/open` and `/close` (optional `website` field).

**Webhook:** `POST /checkbox_fiscal/checkbox/webhook`, HMAC-SHA256 signed.

**Events:**

| Event | Data | When |
|-------|------|------|
| `checkbox_fiscal_before_sale_receipt` | `transport` (`payload`, `receipt`) | before a sale receipt is sent; change `payload` on the transport |
| `checkbox_fiscal_before_return_receipt` | `transport` (`payload`, `receipt`) | the same for a return receipt |
| `checkbox_fiscal_receipt_done` | `receipt` | **once**, when a sale or return receipt becomes `DONE` (first request, retry, status sync or webhook) |
| `checkbox_fiscal_receipt_fatal` | `receipt`, `receipt_id`, `order_id` | a receipt exceeded the retry limit and became `FATAL` |
| `checkbox_fiscal_shift_opened` | `shift_id` | a shift was opened |
| `checkbox_fiscal_shift_closed` | `result` | a shift was closed |

## Quality

```bash
bin/clinotty php vendor/bin/phpunit -c app/code/MaGuru/CheckboxFiscal/Test/Unit/phpunit.xml
```

828 unit tests · 385 integration tests (real database, scripted Checkbox API, two websites) · PHPStan level 8. The integration tests never reach the network. The module has also been verified against a Checkbox test cash register.

## Support

- Email: maguru.sup@gmail.com
- Issues: through the order page on Magento Marketplace

## License

Proprietary (commercial). See `LICENSE.txt`.