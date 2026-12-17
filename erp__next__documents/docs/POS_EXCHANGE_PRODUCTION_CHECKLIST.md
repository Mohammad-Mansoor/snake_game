# POS EXCHANGE PRODUCTION CHECKLIST

## 1. Created Files
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/__init__.py`
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/service.py`
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/validators.py`
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/idempotency.py`
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/sales_handler.py`
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/return_handler.py`
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/payment_handler.py`
- `apps/jahan_kodak/jahan_kodak/api/pos_exchange/run_integration_tests.py`
- `apps/jahan_kodak/jahan_kodak/public/js/pos_exchange_ui.js`
- `apps/jahan_kodak/jahan_kodak/jahan_kodak/print_format/pos_exchange_receipt/pos_exchange_receipt.html`
- `apps/jahan_kodak/jahan_kodak/jahan_kodak/print_format/pos_exchange_receipt/pos_exchange_receipt.json`
- `apps/jahan_kodak/jahan_kodak/jahan_kodak/doctype/pos_exchange/pos_exchange.json`
- `apps/jahan_kodak/jahan_kodak/jahan_kodak/doctype/pos_exchange_item/pos_exchange_item.json`
- `apps/jahan_kodak/jahan_kodak/jahan_kodak/doctype/pos_exchange_payment/pos_exchange_payment.json`

## 2. Modified Files
- `apps/jahan_kodak/jahan_kodak/hooks.py` (Registered `pos_exchange_ui.js` and `pos_quick_return.js`)
- `apps/jahan_kodak/jahan_kodak/public/js/pos_quick_return.js` (Added EXCHANGE button natively into the Past Order Summary UI, calling `frappe.pos_exchange.show()`)

## 3. Created DocTypes
1. **POS Exchange** (`pos_exchange.json`) - Stores the immutable master record.
2. **POS Exchange Item** (`pos_exchange_item.json`) - Contains `is_return` distinction.
3. **POS Exchange Payment** (`pos_exchange_payment.json`) - Stores settlement lines.

## 4. Key Database Fields
`POS Exchange`:
- `idempotency_key` (Data, Unique)
- `payload_hash` (Data)
- `original_invoice` (Link to POS Invoice)
- `return_invoice` (Link to POS Invoice)
- `replacement_invoice` (Link to POS Invoice)
- `customer` (Link)
- `pos_profile` (Link)
- `status` (Select: Draft, Completed, Failed)
- `return_total` (Currency)
- `replacement_total` (Currency)
- `difference` (Currency)

`POS Exchange Item`:
- `item_code`
- `qty`
- `rate`
- `amount`
- `is_return` (Int / Checkbox)
- `serial_no`
- `batch_no`

## 5. API Endpoints
- `jahan_kodak.api.pos_exchange.service.calculate_exchange` (Whitelisted, Readonly)
- `jahan_kodak.api.pos_exchange.service.process_exchange` (Whitelisted, Transactional)

## 6. Permissions
- Standard ERPNext inherited mappings for `POS Profile`.
- Roles: `System Manager` and `Sales User` are naturally granted access to the UI based on POS profiles. Access to execute `process_exchange` relies entirely on frappe standard session permission checks over `POS Invoice`. No logic bypasses `frappe.has_permission()`.

## 7. Print Formats
- **POS Exchange Receipt** (`pos_exchange_receipt.html`): 80mm thermal CSS configuration mapped cleanly for Jinja `POS Exchange` documents. Zero business logic inside Jinja.

## 8. Dependencies
- Relies solely on native Frappe Framework & ERPNext (v15). No external python packages installed.

## 9. Migration & Asset Verification
- `bench migrate` executed successfully (Aug 26).
- `bench build` executed successfully (Aug 26).
- Print formats and DocTypes load dynamically via standard git tracking (`jahan_kodak` folder).

## 10. Security Checks
- **Passwords / Keys**: None.
- **SQL Injection**: Handled natively using Frappe's ORM and strictly parameterized `frappe.db.sql()`.
- **Privilege Escalation**: `frappe.only_for("System Manager")` or native POS profile checks where appropriate. Whitelisted endpoints actively use `frappe.has_permission()`.
