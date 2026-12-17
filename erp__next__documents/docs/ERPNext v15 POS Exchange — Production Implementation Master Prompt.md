# ERPNext v15 POS Exchange — Production Implementation Master Prompt

## ROLE

You are working as a senior ERPNext/Frappe v15 developer and production-grade software architect.

You are implementing a completely new **POS Exchange workflow** inside the existing custom ERPNext application:

```text
jahan_kodak
```

The implementation must be production-ready, maintainable, secure, atomic, auditable, and compatible with ERPNext v15.

Do NOT blindly modify ERPNext core.

Do NOT reuse or assume any previous Exchange implementation exists.

The previous Exchange implementation has been completely removed.

Currently, the POS has the existing **Return input/button**, and that existing entry point should become the entry point for the new Exchange workflow.

---

# 1. BUSINESS REQUIREMENT

The client operates a high-volume retail POS environment.

Customers may return products they purchased and immediately select replacement products.

The cashier must be able to perform the entire exchange in a single workflow.

Example:

Original invoice:

```text
Shirt       1 × 1,000 AFN
Pants       1 × 2,000 AFN
Total            3,000 AFN
```

Customer returns:

```text
Pants       1 × 2,000 AFN
```

Customer selects:

```text
Jacket      1 × 2,500 AFN
```

The exchange should calculate:

```text
Returned amount:      2,000 AFN
New item amount:      2,500 AFN
Difference:              500 AFN
```

The cashier should simply collect:

```text
500 AFN
```

and click:

```text
EXCHANGE & SUBMIT
```

The cashier should NOT manually create:

1. Return Invoice
2. Submit Return
3. Create new Sales Invoice
4. Submit Sales Invoice
5. Process payment

The custom Exchange workflow must orchestrate these operations automatically.

---

# 2. CRITICAL ARCHITECTURAL DECISION

ERPNext's standard Return Invoice behavior must NOT be changed to allow positive replacement quantities.

A standard ERPNext return is a return/credit transaction and must continue to use negative quantities.

Therefore:

```text
CUSTOMER EXCHANGE
       │
       ├── Returned items
       │       ↓
       │   ERPNext Return Sales Invoice
       │   negative quantities
       │
       └── Replacement items
               ↓
           ERPNext normal Sales Invoice
           positive quantities
```

The cashier sees ONE Exchange transaction.

ERPNext internally receives TWO proper standard transactions.

This architecture is mandatory unless you identify a concrete ERPNext v15 limitation that makes it impossible.

Do not replace this architecture with a mixed positive/negative Return Invoice.

---

# 3. CORE PRINCIPLE

Use:

```text
CUSTOM UI
+
CUSTOM EXCHANGE ORCHESTRATION
+
STANDARD ERPNext ACCOUNTING
+
STANDARD ERPNext STOCK
+
STANDARD ERPNext PAYMENT
```

Do NOT implement your own accounting engine.

Do NOT manually create GL Entries.

Do NOT manually create Stock Ledger Entries.

Do NOT manually manipulate ERPNext accounting tables.

Do NOT bypass ERPNext's standard document submission logic unless absolutely required and documented.

ERPNext must remain responsible for:

- GL entries
- Stock Ledger Entries
- stock movement
- taxes
- receivables
- payment accounting
- valuation
- serial numbers
- batch handling
- return accounting

The custom application is responsible for:

- Exchange UI
- Exchange business workflow
- validation
- calculation/orchestration
- idempotency
- audit record
- printing

---

# 4. FIRST TASK — INSPECT THE EXISTING PROJECT

Before writing any code, inspect the existing project thoroughly.

Do NOT start implementing immediately.

First identify:

### ERPNext version

Confirm that the system is ERPNext/Frappe v15.

### Custom application

Confirm the exact location and structure of:

```text
jahan_kodak
```

### Existing POS customization

Find:

- current Return button/input
- POS frontend files
- existing custom JS
- existing custom API endpoints
- existing hooks
- existing DocTypes
- existing print formats
- existing POS customizations

### Important

The previous Exchange implementation has been removed.

Do not assume that any previous:

```text
POS Exchange
POS Exchange Item
POS Exchange Payment
pos_exchange.py
```

implementation still exists.

If remnants are discovered, inspect them carefully and determine whether they are actually active.

Do not revive old code automatically.

---

# 5. DO NOT MODIFY ERPNext CORE UNNECESSARILY

The preferred implementation location is:

```text
jahan_kodak
```

Avoid editing:

```text
erpnext/
frappe/
```

directly.

If an ERPNext core modification appears necessary:

1. Stop.
2. Explain why.
3. Identify whether a hook/override/custom API can achieve the same result.
4. Prefer the custom app.
5. Only modify core if there is absolutely no safe alternative.

Any unavoidable core modification must be explicitly documented.

---

# 6. REQUIRED EXCHANGE WORKFLOW

The final workflow must be:

```text
POS
 ↓
Existing Return button/input
 ↓
Exchange interface
 ↓
Select original invoice
 ↓
Load original invoice items
 ↓
Select items to return
 ↓
Add replacement/new items
 ↓
Calculate return amount
 ↓
Calculate new sale amount
 ↓
Calculate difference
 ↓
Customer pays / receives refund / no difference
 ↓
Exchange & Submit
 ↓
Backend validation
 ↓
Atomic transaction
 ↓
Create standard ERPNext Return Invoice
 ↓
Create standard ERPNext Sales Invoice
 ↓
Process payment/refund if required
 ↓
Create POS Exchange audit record
 ↓
Commit
 ↓
Print Exchange Receipt
```

---

# 7. EXCHANGE SCENARIOS

The system MUST support all three.

## Scenario A — Customer pays

```text
Return = 500
New Sale = 750

Difference = +250
```

Display:

```text
CUSTOMER PAYS
250 AFN
```

---

## Scenario B — Customer receives refund

```text
Return = 750
New Sale = 500

Difference = -250
```

Display:

```text
CUSTOMER REFUND
250 AFN
```

---

## Scenario C — Exact exchange

```text
Return = 500
New Sale = 500

Difference = 0
```

Display:

```text
NO PAYMENT REQUIRED
```

---

# 8. UI REQUIREMENTS

The existing Return input/button should become the entry point for Exchange.

Do not remove normal ERPNext functionality unless the business requirement explicitly requires replacing it.

Determine the safest integration point with the current POS implementation.

The Exchange interface should be clear and fast for a cashier.

---

# 9. EXCHANGE SCREEN

Create a clean Exchange interface.

## Header

Display:

```text
EXCHANGE
```

Then:

```text
Original Invoice
[ Search / Scan Invoice ]
```

Support invoice lookup using the existing ERPNext POS mechanisms wherever possible.

After selecting the invoice display:

```text
Invoice Number
Customer
Date
Time
Original Total
```

---

# 10. ORIGINAL ITEMS SECTION

Display all eligible items from the original invoice.

Example:

```text
ORIGINAL ITEMS

Item          Purchased    Already Returned    Returnable
---------------------------------------------------------
Shirt             3              1                  2
Pants             2              0                  2
Belt              1              0                  1
```

The cashier should be able to select a quantity to return.

The UI should show quantities naturally as positive values:

```text
Pants × 1
```

Do NOT force the cashier to understand ERPNext's negative return quantity convention.

The backend converts return quantities to negative ERPNext quantities.

---

# 11. RETURN QUANTITY RULE

For every original invoice item calculate:

```text
remaining_returnable_quantity =
original_quantity - already_returned_quantity
```

Requested quantity must satisfy:

```text
requested_quantity > 0
AND
requested_quantity <= remaining_returnable_quantity
```

Reject anything else.

Never trust the frontend's calculation.

The backend must independently calculate this.

---

# 12. REPLACEMENT ITEMS SECTION

Provide a POS-style item search.

Support where possible:

- item search
- barcode scanning
- item selection
- quantity
- warehouse
- UOM
- standard ERPNext POS pricing behavior

Example:

```text
NEW ITEMS

Item             Qty       Rate        Amount
------------------------------------------------
Power Bank        1        750          750
Cable             2        100          200
```

New item quantities must remain positive.

---

# 13. PRICING RULES

Do not create a second custom pricing engine.

For returned items:

Use the original invoice's actual transaction values and pricing context.

Do not use today's price to calculate the value of an old returned item.

For replacement items:

Use the same pricing logic as a normal ERPNext POS sale.

Respect:

- price lists
- customer pricing
- discounts
- item discounts
- taxes
- UOM
- POS pricing configuration

The backend must be authoritative.

---

# 14. TAX RULES

The implementation must support ERPNext's normal tax behavior.

Test:

- tax-exclusive prices
- tax-inclusive prices
- tax templates
- item taxes
- multiple tax rows
- discounts affecting taxable amounts

Do not manually create GL/tax accounting logic unless ERPNext requires it.

---

# 15. EXCHANGE SUMMARY

Display a clear summary.

Example:

```text
EXCHANGE SUMMARY

Returned Items                 500 AFN
New Items                      750 AFN

--------------------------------------
CUSTOMER PAYS                  250 AFN
--------------------------------------

Payment Method
[ Cash ]

[ EXCHANGE & SUBMIT ]
```

If refund:

```text
CUSTOMER REFUND                250 AFN
```

If equal:

```text
NO PAYMENT REQUIRED
```

---

# 16. CUSTOM DATA MODEL

Create a parent DocType:

```text
POS Exchange
```

Suggested fields:

```text
exchange_id / name
posting_date
posting_time

original_invoice
customer
company
pos_profile

return_invoice
sales_invoice

return_amount
new_sales_amount
difference_amount

settlement_type
payment_status
status

cashier
remarks
```

Settlement type:

```text
Customer Pays
Refund Customer
No Difference
```

Status:

```text
Draft
Processing
Completed
Failed
Cancelled
```

Use an appropriate naming series such as:

```text
EXC-.YYYY.-.#####
```

or another project-approved naming convention.

Do not hard-code names if ERPNext naming series should control them.

---

# 17. POS EXCHANGE ITEM CHILD TABLE

Create:

```text
POS Exchange Item
```

Fields:

```text
item_code
item_name
transaction_type
qty
rate
amount
uom
warehouse

original_invoice_item

original_qty
already_returned_qty
remaining_returnable_qty
```

Transaction type:

```text
Return
New Sale
```

Important:

The exchange record may represent the returned quantity as positive for human readability, but when creating the ERPNext Return Invoice, convert it to negative quantity.

---

# 18. POS EXCHANGE PAYMENT CHILD TABLE

Create:

```text
POS Exchange Payment
```

Fields:

```text
mode_of_payment
amount
payment_type
reference
```

Payment type:

```text
Receive
Refund
```

Allow multiple payment rows if the client's POS requires split payments.

Example:

```text
Cash       100
Card       150
```

---

# 19. BACKEND API

Create a single authoritative backend operation.

For example:

```text
process_exchange()
```

or:

```text
POST /api/method/jahan_kodak.api.pos_exchange.process_exchange
```

Use the project's existing API conventions if different.

The API should receive only the necessary business inputs.

Example:

```json
{
  "original_invoice": "POS-2026-000125",

  "return_items": [
    {
      "item_code": "ITEM-001",
      "qty": 1
    }
  ],

  "new_items": [
    {
      "item_code": "ITEM-005",
      "qty": 1
    }
  ],

  "payments": [
    {
      "mode_of_payment": "Cash",
      "amount": 250
    }
  ],

  "idempotency_key": "unique-client-generated-key"
}
```

Do NOT trust client-provided:

```text
return_amount
new_sale_amount
difference_amount
tax_amount
grand_total
```

The backend must calculate authoritative values.

---

# 20. SERVICE ARCHITECTURE

Do not put hundreds of lines into one API method.

Separate responsibilities.

Suggested structure:

```text
jahan_kodak/
└── jahan_kodak/
    └── api/
        └── pos_exchange/
            ├── __init__.py
            ├── service.py
            ├── validators.py
            ├── calculator.py
            ├── return_handler.py
            ├── sales_handler.py
            ├── payment_handler.py
            ├── idempotency.py
            └── exceptions.py
```

Adapt the structure to the existing application architecture.

The logical responsibilities should remain separated even if the exact files differ.

---

# 21. VALIDATION LAYER

Before creating any ERPNext document validate:

### Original invoice

- exists
- submitted
- not cancelled
- correct company
- valid customer
- eligible for exchange

### Return items

- item exists on original invoice
- quantity > 0
- quantity <= remaining returnable quantity
- correct warehouse
- serial/batch rules satisfied

### New items

- valid item
- valid UOM
- valid warehouse
- stock rules satisfied
- serial/batch requirements satisfied

### Payment

- matches calculated difference
- valid payment mode
- valid POS Profile/payment configuration

---

# 22. SERIAL NUMBER SUPPORT

If the client uses serialized inventory, design explicit handling.

For returned serialized products:

- verify serial number belongs to original transaction
- verify it has not already been returned
- return the correct serial

For replacement products:

- validate selected serial
- ensure it is available
- submit using ERPNext's standard serial handling

Do not bypass ERPNext serial validation.

If the current client does not use serial items, still structure the code so support can be added safely.

---

# 23. BATCH SUPPORT

Similarly support batch-controlled items.

Validate:

- item
- batch
- warehouse
- available batch quantity
- returned batch where applicable

Use ERPNext's standard batch handling.

---

# 24. STOCK HANDLING

Do not manually manipulate:

```text
Stock Ledger Entry
```

For returns:

Create a proper ERPNext Return Sales Invoice.

For replacement items:

Create a normal ERPNext Sales Invoice/POS transaction.

Let ERPNext update stock.

---

# 25. RETURN INVOICE CREATION

Create a proper ERPNext return against the original invoice.

Use the standard ERPNext mechanism for:

```text
is_return = 1
return_against = original_invoice
```

Returned quantities must be negative.

Example:

```text
Original:
Item A × 2

Exchange:
Return Item A × 1

ERPNext Return:
Item A qty = -1
```

Do not bypass ERPNext's return validation.

---

# 26. NEW SALES INVOICE CREATION

Create a normal ERPNext Sales Invoice/POS transaction for replacement items.

Quantities must be positive.

Use ERPNext's normal:

- pricing
- taxes
- discounts
- warehouse
- stock
- accounting

logic.

---

# 27. PAYMENT/REFUND

Calculate:

```text
difference = new_sale_amount - return_amount
```

Then:

```text
difference > 0
    → customer pays

difference < 0
    → customer receives refund

difference == 0
    → no settlement
```

Use ERPNext's standard payment mechanisms.

Do not manually create GL entries.

---

# 28. ATOMIC TRANSACTION

The entire exchange must be treated as one business operation.

Conceptually:

```text
START
  │
  ├── Validate everything
  │
  ├── Create return
  │
  ├── Submit return
  │
  ├── Create new sale
  │
  ├── Submit new sale
  │
  ├── Process payment/refund
  │
  ├── Create POS Exchange record
  │
  └── COMMIT
```

If a critical step fails:

```text
ROLLBACK
```

Do not leave:

```text
Return created
Sale missing
Payment missing
```

or similar partial states.

Use Frappe/ERPNext transaction/savepoint mechanisms correctly for the installed version.

Do not blindly use `commit()` or `rollback()` without understanding Frappe's request transaction lifecycle.

---

# 29. IDEMPOTENCY

This is mandatory.

A cashier may click Submit twice.

The browser may retry a request.

The network may timeout after the server completes.

Therefore generate/use an idempotency key.

Example:

```text
EXCHANGE-CLIENT-UUID
```

Before processing:

```text
Does this exchange already exist?
```

If yes:

```text
Return the existing exchange result.
```

Do not create duplicate:

- return invoices
- sales invoices
- payments
- refunds

---

# 30. CONCURRENCY

Protect against two cashiers returning the same original item simultaneously.

Example:

```text
Original:
Item A × 1

Cashier A → Return × 1
Cashier B → Return × 1
```

Only one exchange should succeed.

The backend must re-check returnability immediately before creating the return transaction.

Do not rely only on the UI.

---

# 31. AUDIT TRAIL

After successful exchange, the `POS Exchange` record must link:

```text
Original Invoice
Return Invoice
New Sales Invoice
Payment/Refund
Cashier
POS Profile
Company
Date
Time
Returned Items
New Items
Amounts
Status
```

This provides a single audit point for customer service/accounting.

---

# 32. COMPLETED RECORD IMMUTABILITY

Once:

```text
status = Completed
```

do not allow a cashier to freely edit:

- returned quantities
- new quantities
- amounts
- invoices
- payments

If correction is required, use a controlled cancellation/reversal process.

---

# 33. CANCELLATION

Design a controlled exchange cancellation/reversal mechanism.

Do not simply delete submitted documents.

The cancellation process must respect ERPNext accounting and inventory rules.

Document the exact behavior before implementing it.

---

# 34. PERMISSIONS

Define appropriate permissions.

Cashier:

```text
Create Exchange
Read Exchange
```

Manager:

```text
Create
Read
Cancel/Review
```

Administrator:

```text
Full access
```

Never rely only on frontend hiding.

The API must enforce authorization.

---

# 35. SECURITY

The backend must reject manipulated requests.

Test attempts to:

```text
change return amount
change item rate
change customer
change company
change warehouse
return an item not in original invoice
return excessive quantity
submit exchange for another unauthorized POS profile
reuse completed exchange
```

Frontend values are never trusted.

---

# 36. ERROR HANDLING

Return user-friendly errors.

Examples:

```text
Original invoice not found.

Original invoice is not eligible for exchange.

Item is not available for return.

Requested return quantity exceeds remaining returnable quantity.

Replacement item is unavailable.

Insufficient stock.

Payment amount does not match the exchange difference.

Exchange has already been processed.

Exchange could not be completed. No accounting or stock changes were committed.
```

Do not expose raw stack traces to cashiers.

Log technical details server-side.

---

# 37. LOGGING

For each exchange log enough information for debugging:

```text
exchange/idempotency ID
user
original invoice
return invoice
new sales invoice
success/failure
processing duration
error category
```

Do not log unnecessary sensitive payment/customer information.

---

# 38. PRINT FORMAT

Create a dedicated print format:

```text
POS Exchange Receipt
```

Optimized for the client's thermal printer.

Primary target:

```text
80mm
```

The receipt should include:

```text
Company name/logo
Address
Phone
Exchange number
Date
Time
Cashier
Customer
Original invoice

RETURNED ITEMS

NEW ITEMS

Returned total
New sale total
Difference

Customer pays / Customer refund / No difference

Payment method

Return Invoice reference
New Sales Invoice reference

Thank-you message
```

Keep the design compact and professional.

---

# 39. PRINT EXAMPLE

Design approximately like:

```text
================================
          COMPANY NAME
       Address / Phone
================================

        EXCHANGE RECEIPT

Exchange: EXC-2026-00001
Date:     25-Aug-2026
Time:     10:42 PM
Cashier:  Cashier Name

Original:
POS-2026-000125

--------------------------------
RETURNED ITEMS
--------------------------------
Item              Qty     Amount

Charger             1      500

Returned Total:            500 AFN

--------------------------------
NEW ITEMS
--------------------------------
Item              Qty     Amount

Power Bank          1      750

New Sale Total:            750 AFN

================================
CUSTOMER PAYS:              250
================================

Payment: Cash

Return: RET-000001
Sale:   SINV-000001

        THANK YOU
================================
```

Use the actual company/POS data dynamically.

---

# 40. PRINTING REQUIREMENTS

Test:

- 80mm thermal printer
- long item names
- many returned items
- many replacement items
- long customer names
- large quantities
- large totals
- Arabic/Dari/Pashto text if the client's POS uses them
- QR/barcode if implemented
- page cutting behavior

The receipt must not break incorrectly across sections.

---

# 41. UNIT TESTING

Create tests for pure business logic:

```text
returnable quantity
difference calculation
settlement determination
payment validation
duplicate exchange detection
```

Test:

```text
500 → 750 = customer pays 250
750 → 500 = refund 250
500 → 500 = zero
```

---

# 42. INTEGRATION TESTING

Run against a real test ERPNext site.

Verify:

### Return

- Sales Invoice
- GL Entries
- Stock Ledger
- returned quantity

### New sale

- Sales Invoice
- GL Entries
- Stock Ledger

### Settlement

- Payment/refund
- customer balance
- cash/bank account

---

# 43. ACCOUNTING TEST MATRIX

Test:

```text
equal exchange
customer pays
customer refund
discounted original
discounted replacement
tax-inclusive
tax-exclusive
multiple taxes
different payment methods
multiple payment methods
```

For every scenario verify:

```text
Sales
Returns
Tax
Receivable
Cash
Stock valuation
Customer balance
```

---

# 44. INVENTORY TEST MATRIX

Test:

```text
normal stock item
serialized item
batch item
multiple warehouses
insufficient stock
partial return
full return
previously returned item
same item replacement
different item replacement
multiple returned items
multiple replacement items
```

---

# 45. FAILURE TESTING

Intentionally fail:

```text
return creation
return submission
sales creation
sales submission
payment
exchange record creation
```

Verify that the transaction does not leave inconsistent state.

The system must never silently continue after a critical failure.

---

# 46. DUPLICATE SUBMISSION TEST

Send the same request twice.

Expected:

```text
Request 1
    ↓
Exchange completed

Request 2
    ↓
Existing exchange returned
```

No duplicate accounting or stock transaction.

---

# 47. CONCURRENT EXCHANGE TEST

Use two users/processes against the same original invoice.

Verify that returned quantities cannot be exceeded.

---

# 48. PERFORMANCE TESTING

Because this is a high-volume POS:

Measure:

```text
invoice lookup
item search
exchange calculation
final exchange submission
receipt generation
```

The UI should remain responsive.

The final backend operation should perform the minimum necessary database/API calls.

Do not sacrifice correctness for a few milliseconds of optimization.

---

# 49. USER ACCEPTANCE TESTING

Have an actual cashier test:

### Test 1

```text
Return one item
Add more expensive item
Customer pays
```

### Test 2

```text
Return expensive item
Add cheaper item
Customer receives refund
```

### Test 3

```text
Equal-value exchange
```

### Test 4

```text
Multiple returned items
Multiple replacement items
```

### Test 5

```text
Barcode scanning
```

### Test 6

```text
Print receipt
```

---

# 50. ACCOUNTING UAT

An accountant must verify the resulting:

```text
GL entries
Sales
Returns
Taxes
Customer balance
Payment
Stock valuation
```

Do not declare production readiness until accounting validates the results.

---

# 51. STAGING DEPLOYMENT

Do not deploy the first version directly to production.

Use:

```text
Development
    ↓
Staging
    ↓
UAT
    ↓
Production
```

Create backups before deployment.

---

# 52. PRODUCTION DEPLOYMENT

Before deployment:

```text
Database backup
Site backup
Files backup
Custom app backup
```

Then:

```text
Install/update jahan_kodak
Run migrations
Clear cache
Build assets
Restart required services
Verify POS
Verify Exchange
Verify printing
```

Do not deploy database schema changes manually if they can be represented through the custom app/DocTypes.

---

# 53. PRODUCTION SMOKE TEST

Immediately after deployment test:

```text
1. Open POS
2. Click Exchange/Return
3. Search invoice
4. Select returned item
5. Add replacement
6. Verify difference
7. Submit
8. Verify Return Invoice
9. Verify New Sales Invoice
10. Verify payment
11. Verify stock
12. Verify GL
13. Print receipt
```

---

# 54. POST-PRODUCTION MONITORING

For the first production period monitor:

```text
Exchange count
Successful exchanges
Failed exchanges
Duplicate requests
Payment failures
Return failures
Stock discrepancies
Accounting discrepancies
Print failures
Average processing time
```

---

# 55. CODE QUALITY REQUIREMENTS

The implementation must be:

- readable
- modular
- typed where practical
- documented
- testable
- maintainable

Avoid:

```text
giant functions
duplicated logic
hard-coded company names
hard-coded warehouses
hard-coded payment methods
hard-coded item prices
hard-coded ERPNext document names where configuration should be used
```

Use constants/configuration where appropriate.

---

# 56. IMPORTANT: DO NOT OVERENGINEER

Do not create an independent accounting system.

Do not create an independent inventory system.

Do not duplicate ERPNext functionality unnecessarily.

The custom application should remain a thin business workflow layer around ERPNext.

---

# 57. REQUIRED DEVELOPMENT DELIVERABLES

At the end of implementation provide:

### Backend

```text
Exchange API
Validation layer
Calculation layer
Return handler
Sales handler
Payment/refund handler
Idempotency handling
Error handling
```

### DocTypes

```text
POS Exchange
POS Exchange Item
POS Exchange Payment
```

### Frontend

```text
Exchange entry point
Invoice selection
Return item selection
Replacement item selection
Exchange summary
Payment/refund UI
Success/failure states
```

### Print

```text
POS Exchange Receipt
80mm thermal layout
```

### Tests

```text
Unit tests
Integration tests
Accounting tests
Inventory tests
Idempotency tests
Concurrency tests
```

### Documentation

Create developer documentation describing:

```text
architecture
API
DocTypes
transaction flow
validation
accounting behavior
stock behavior
payment behavior
printing
error handling
deployment
testing
```

---

# 58. IMPLEMENTATION RULE — DO NOT CODE EVERYTHING AT ONCE

Work phase by phase.

Before moving to the next phase:

1. Inspect the existing implementation.
2. Explain what you found.
3. Implement only the current phase.
4. Test the phase.
5. Verify the result.
6. Then proceed.

Do not make massive unrelated changes.

Do not modify unrelated ERPNext POS functionality.

Do not refactor unrelated code.

---

# 59. REQUIRED IMPLEMENTATION ORDER

Follow this order:

```text
PHASE 1
Project inspection
        ↓
PHASE 2
Architecture confirmation
        ↓
PHASE 3
Business rules
        ↓
PHASE 4
DocTypes
        ↓
PHASE 5
Backend validators
        ↓
PHASE 6
Calculation engine
        ↓
PHASE 7
Return transaction
        ↓
PHASE 8
New Sales transaction
        ↓
PHASE 9
Payment/refund
        ↓
PHASE 10
Atomic transaction
        ↓
PHASE 11
Idempotency
        ↓
PHASE 12
Exchange audit record
        ↓
PHASE 13
POS UI
        ↓
PHASE 14
Print format
        ↓
PHASE 15
Unit testing
        ↓
PHASE 16
Integration testing
        ↓
PHASE 17
Accounting/inventory UAT
        ↓
PHASE 18
Staging
        ↓
PHASE 19
Production
```

---

# 60. FINAL ACCEPTANCE CRITERIA

The feature is NOT considered complete until all of the following are true:

- [ ] Cashier can start Exchange from the existing Return entry point.
- [ ] Cashier can select the original invoice.
- [ ] Cashier can select return items.
- [ ] Cashier can add replacement items.
- [ ] Returnable quantities are validated server-side.
- [ ] Replacement items are validated server-side.
- [ ] Prices are calculated correctly.
- [ ] Discounts are handled correctly.
- [ ] Taxes are handled correctly.
- [ ] Customer-pay scenario works.
- [ ] Customer-refund scenario works.
- [ ] Zero-difference scenario works.
- [ ] Standard ERPNext Return Invoice is created.
- [ ] Standard ERPNext Sales Invoice is created.
- [ ] Inventory is correct.
- [ ] GL/accounting is correct.
- [ ] Customer balance is correct.
- [ ] Payment/refund is correct.
- [ ] Serial items are handled if applicable.
- [ ] Batch items are handled if applicable.
- [ ] Duplicate submissions are prevented.
- [ ] Concurrent exchanges are protected.
- [ ] Failed transactions do not leave inconsistent state.
- [ ] Completed exchanges cannot be casually edited.
- [ ] Audit trail exists.
- [ ] Exchange receipt prints correctly.
- [ ] 80mm thermal printing works.
- [ ] Unit tests pass.
- [ ] Integration tests pass.
- [ ] Accounting UAT passes.
- [ ] Inventory UAT passes.
- [ ] Staging test passes.
- [ ] Production smoke test passes.

---

# 61. MOST IMPORTANT RULES — KEEP THESE IN MIND

### RULE 1

Never make the standard ERPNext Return Invoice contain positive replacement quantities.

### RULE 2

Never manually create GL Entries or Stock Ledger Entries unless there is a documented ERPNext-required reason.

### RULE 3

Never trust frontend financial totals.

### RULE 4

Always validate returnable quantity on the server.

### RULE 5

The entire Exchange must behave as one atomic business operation.

### RULE 6

Protect against duplicate submission.

### RULE 7

Protect against concurrent returns.

### RULE 8

Completed exchanges must be auditable and effectively immutable.

### RULE 9

Do not modify ERPNext core unless absolutely necessary.

### RULE 10

The cashier should experience:

```text
ONE SCREEN
    ↓
ONE CALCULATION
    ↓
ONE PAYMENT/REFUND
    ↓
ONE SUBMIT
    ↓
ONE RECEIPT
```

while the backend maintains:

```text
ONE EXCHANGE
    │
    ├── ORIGINAL INVOICE
    ├── RETURN INVOICE
    ├── NEW SALES INVOICE
    └── PAYMENT/REFUND
```

---

# 62. START NOW

First, DO NOT write implementation code.

Start with **Phase 1: Project Inspection**.

Inspect the existing ERPNext v15 installation and `jahan_kodak` app.

Identify:

1. ERPNext/Frappe versions.
2. Existing POS implementation.
3. Existing Return button/input.
4. Existing custom POS JavaScript.
5. Existing hooks.
6. Existing custom APIs.
7. Existing DocTypes related to POS/returns.
8. Existing print formats.
9. Current POS payment flow.
10. Current warehouse behavior.
11. Current item pricing behavior.
12. Whether serial/batch items are used.
13. Whether the existing Return functionality is standard ERPNext or already customized.

Then provide a concise **Phase 1 Inspection Report** before making modifications.

After the report, proceed phase-by-phase.

Do not skip the inspection.

Do not implement the Exchange by guessing the existing code structure.

The final implementation must be production-grade and must preserve ERPNext v15's standard accounting and inventory correctness.