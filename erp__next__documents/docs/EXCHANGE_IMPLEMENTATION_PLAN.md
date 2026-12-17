One Exchange operation in the POS → one atomic backend operation → standard ERPNext Return Invoice + standard ERPNext Sales Invoice + payment/refund → one POS Exchange audit record.

This keeps ERPNext's inventory and accounting engine intact while giving your cashier the fast exchange experience your client needs.

Production Implementation Plan — ERPNext v15 POS Exchange
Phase 0 — Freeze the architecture

Before writing code, establish these rules.

0.1 Exchange is a custom business workflow

Do not create a mixed ERPNext Return Invoice containing:

- returned item
+ replacement item

Instead:

POS Exchange
    │
    ├── Return Sales Invoice
    │       └── negative quantities
    │
    └── New Sales Invoice
            └── positive quantities

The cashier sees this as one transaction.

0.2 ERPNext remains the source of truth

Do not manually calculate or create:

GL entries
Stock Ledger Entries
taxes
valuation
receivables
stock movements

unless ERPNext's standard APIs require you to provide the input.

Your custom code should create/submit standard ERPNext documents and let ERPNext generate the accounting and inventory consequences.

0.3 POS Exchange is an orchestration/audit document

It should answer:

"What did the customer exchange, which original invoice was involved, what did they receive, what did they return, and how was the difference settled?"

It should not replace ERPNext's accounting documents.

Phase 1 — Study the existing ERPNext POS implementation

Before touching the code, inspect your exact ERPNext v15 installation.

1.1 Identify the current POS files

Find:

POS Invoice
POS Invoice Item
Sales Invoice
Sales Invoice Item
Payment Entry
Sales Return

and the frontend POS code.

You want to understand:

how the Return button currently works
how invoices are searched
how items are loaded
how barcode scanning works
how pricing is obtained
how taxes are calculated
how payments are collected
how POS invoices are submitted
how returns are generated
1.2 Do not copy ERPNext code unnecessarily

Use ERPNext's APIs/classes where possible.

The custom app should override/extend only the behavior necessary for Exchange.

Phase 2 — Define the complete business rules

Before creating DocTypes, document the business rules.

2.1 Original invoice

An exchange must start from an existing submitted invoice.

Validate:

invoice exists
invoice is submitted
invoice belongs to current company
invoice is eligible for exchange
2.2 What can be returned?

Only items from the original invoice.

Example:

Original:

Item A × 5
Item B × 2

The cashier cannot return:

Item C

unless Item C actually exists in the original invoice.

2.3 Partial return

Original:

Item A × 5

Customer returns:

Item A × 2

Allowed.

Remaining returnable:

5 - 2 = 3
2.4 Prevent over-return

If:

Original = 5
Already returned = 3

maximum new return:

2

A request for:

3

must be rejected.

2.5 Replacement items

Replacement items can be:

same item
different item
multiple items
different quantities

Example:

Return:
Shirt × 1

New:
Pants × 1
Belt × 2
Phase 3 — Define exchange financial rules

This needs to be extremely clear.

Scenario A — Customer pays
Return = 500
New sale = 750

Difference = +250

Result:

Customer pays 250
Scenario B — Customer receives refund
Return = 750
New sale = 500

Difference = -250

Result:

Customer receives 250
Scenario C — Exact exchange
Return = 500
New sale = 500

Result:

Difference = 0
No payment/refund
Phase 4 — Decide pricing rules

This is one of the most important phases.

The exchange must determine whether the replacement item's price comes from:

current selling price
original invoice price
customer-specific price list
POS price list
promotional price
discount
tax-inclusive price

I recommend:

Replacement items should use the same POS pricing rules that a normal new POS sale would use at the moment of exchange.

For returned items:

Use the actual rate/discount/tax from the original invoice, rather than today's price.

Example:

Original:

Shirt
Original rate = 1,000
Discount = 100
Net = 900

Customer returns it one week later.

Do not calculate its return using today's price.

Return should reverse the original transaction correctly.

Phase 5 — Design the data model

Create the custom DocTypes.

5.1 POS Exchange

Parent DocType.

Recommended fields:

Field	Type
Exchange ID	Naming Series / Name
Original Invoice	Link → Sales Invoice
Customer	Link → Customer
Company	Link → Company
POS Profile	Link → POS Profile
Posting Date	Date
Posting Time	Time
Return Invoice	Link → Sales Invoice
New Sales Invoice	Link → Sales Invoice
Return Amount	Currency
New Sale Amount	Currency
Difference Amount	Currency
Settlement Type	Select
Status	Select
Cashier	Link → User
Remarks	Small Text

Settlement:

Customer Pays
Refund Customer
No Difference

Status:

Draft
Processing
Completed
Failed
Cancelled
Phase 6 — Design POS Exchange Item

Child DocType:

POS Exchange Item

Fields:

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

Transaction type:

Return
New Sale

Internally:

Return → negative ERPNext quantity
New Sale → positive ERPNext quantity

But the cashier UI should normally display both quantities positively.

Phase 7 — Design POS Exchange Payment

Child DocType:

POS Exchange Payment

Fields:

mode_of_payment
amount
reference

Potentially:

payment_type

with:

Receive
Refund
Phase 8 — Add database constraints/indexes

Production systems should not depend entirely on application-level checks.

Consider indexes/uniqueness around:

exchange ID
original invoice
return invoice
new sales invoice

Most importantly, design for idempotency.

Phase 9 — Design the POS UI

The existing Return input/button becomes the Exchange entry point.

Do not immediately submit a return.

Instead:

Return
   ↓
Exchange Mode
Phase 10 — Exchange invoice search

First screen:

EXCHANGE

Original Invoice
[ Scan / Enter Invoice ]

[ Search ]

Support:

invoice number
barcode/QR if available
POS invoice reference

After finding it:

Customer
Invoice date
Invoice number
Original total
Payment information
Phase 11 — Display original items

Example:

ORIGINAL ITEMS

Item        Purchased    Returned    Available
------------------------------------------------
Shirt          3            1           2
Pants          2            0           2
Belt           1            0           1

The cashier selects quantities to return.

Phase 12 — Return item selection

Important UX rule:

The cashier sees:

Shirt × 1

not:

Shirt × -1

The negative quantity should be an internal ERPNext implementation detail.

Phase 13 — Add replacement items

Use the normal POS item search/barcode experience.

Support:

barcode scanning
item search
quantity
rate
discount
warehouse

The new items should behave as close as possible to a normal POS sale.

Phase 14 — Live exchange calculation

As the cashier changes items:

Returned Items
----------------
500 AFN

New Items
----------------
750 AFN

Difference
----------------
250 AFN

CUSTOMER PAYS
250 AFN

This should update immediately.

Phase 15 — Settlement screen

Depending on the difference:

Customer pays
Amount Due
250 AFN

Payment Method
Cash

[ PAY & EXCHANGE ]
Refund
Refund Amount
250 AFN

Refund Method
Cash

[ REFUND & EXCHANGE ]
Zero
No payment required

[ COMPLETE EXCHANGE ]
Phase 16 — Frontend must not be authoritative

The frontend can calculate totals for UX.

But the backend must recalculate:

prices
discounts
taxes
net amounts
return amount
new sale amount
difference
payment

Never trust a frontend request such as:

{
  "difference": 250
}

The backend should calculate it.

Phase 17 — Build the Exchange service layer

Don't put all logic inside one API method.

Create a service-oriented implementation.

Conceptually:

pos_exchange/
    service.py
    validators.py
    calculator.py
    return_handler.py
    sales_handler.py
    payment_handler.py
    idempotency.py

For example:

ExchangeService

could coordinate:

validate()
calculate()
create_return()
create_sale()
process_settlement()
create_exchange_record()

This will make the system much easier to maintain.

Phase 18 — Build original invoice validator

Create validation functions for:

invoice exists
invoice submitted
company matches
customer valid
POS invoice valid
invoice not cancelled
Phase 19 — Build return quantity validator

For every returned item:

original quantity
-
previously returned quantity
=
remaining returnable quantity

Then:

requested quantity <= remaining

If not:

Return quantity exceeds remaining returnable quantity.
Phase 20 — Build new-item validator

Validate:

item exists
item is enabled
warehouse exists
stock rules
UOM
serial/batch requirements

Don't rely only on frontend validation.

Phase 21 — Build price calculation

For new items, use ERPNext's standard pricing mechanisms wherever possible.

Do not implement a second pricing engine.

The goal is:

Normal POS sale price
=
Exchange replacement item price
Phase 22 — Build return document creation

Create a standard ERPNext return Sales Invoice.

Conceptually:

is_return = 1
return_against = original invoice

And returned items:

qty = -requested_qty

Use the original invoice's relevant item information.

Do not manually create stock ledger entries or GL entries.

Phase 23 — Build new Sales Invoice creation

Create a normal ERPNext Sales Invoice for replacement items.

Use:

positive quantities

and normal ERPNext POS/sales calculations.

Phase 24 — Handle taxes correctly

This deserves dedicated testing.

Test:

tax-exclusive
tax-inclusive
multiple tax templates
item taxes
discounts
invoice-level discounts

The return should reverse the original transaction correctly.

The new sale should calculate its own taxes correctly.

Phase 25 — Handle discounts

Example:

Original:

Item = 1,000
Discount = 100
Net = 900

Return should reverse:

900

not today's 1,000.

Replacement item should use current POS pricing/discount rules.

Phase 26 — Handle warehouse correctly

The exchange should know which warehouse the original return comes into and which warehouse the new item leaves from.

Do not hard-code a warehouse.

Use the POS Profile / invoice / configured warehouse rules.

Phase 27 — Serial-number handling

If your client sells serialized products, this must be implemented separately.

For a returned serial item:

original serial number

must be returned.

For a replacement:

new serial number

must be issued.

Never allow arbitrary serial numbers.

Phase 28 — Batch-number handling

Same principle for batch-controlled inventory.

Validate:

batch exists
batch belongs to item
batch has sufficient quantity

and ensure the return/new sale uses the correct batch behavior.

Phase 29 — Payment/refund processing

Determine:

difference > 0
→ receive payment

difference < 0
→ refund

difference = 0
→ no settlement

Use ERPNext's standard payment mechanisms.

Don't create fake accounting entries.

Phase 30 — Atomic transaction

This is mandatory.

The operation should behave as:

START
 │
 ├── Validate
 ├── Create return
 ├── Submit return
 ├── Create new sale
 ├── Submit new sale
 ├── Payment/refund
 ├── Create POS Exchange
 │
 └── COMMIT

Any critical failure:

ROLLBACK
Phase 31 — Idempotency

Generate a unique exchange identifier before processing.

Example:

EXC-2026-000001

If the same request arrives again:

Exchange already completed

Return the existing result instead of creating another transaction.

This protects against:

double-click
network retry
browser retry
POS timeout
cashier retry
Phase 32 — Concurrency protection

Test two cashiers trying to exchange the same invoice simultaneously.

The server must prevent:

Original qty = 1

Cashier A → return 1
Cashier B → return 1

Both succeeding.

Only one should succeed.

Phase 33 — Error handling

The API should return structured errors.

Examples:

Original invoice not found.

Invoice is not submitted.

Item is not available for return.

Requested return quantity exceeds available quantity.

Replacement item is out of stock.

Payment amount does not match exchange difference.

Exchange has already been processed.

Don't expose raw Python/Frappe stack traces to the cashier.

Phase 34 — Exchange audit record

After successful processing:

POS Exchange

should contain:

Original Invoice
Return Invoice
New Sales Invoice
Payment/Refund
Returned Items
New Items
Cashier
POS Profile
Date/Time
Difference
Status

This makes support and auditing much easier.

Phase 35 — Permissions

Create appropriate permissions.

Cashier should be able to:

Create Exchange
Read Exchange

But possibly not:

Cancel Exchange
Modify completed exchange

Manager/admin can have:

Cancel
Review
View reports
Phase 36 — Prevent editing completed exchanges

Once:

Status = Completed

make the document effectively immutable.

If correction is needed:

Cancel/Reverse

through a controlled process.

Don't let a cashier simply change:

return_amount = 500

after the accounting documents have been submitted.

Phase 37 — Exchange cancellation

Define a proper cancellation strategy.

You need to determine what happens if an exchange must be reversed after completion.

Potentially:

Exchange
   ↓
Cancel/Reverse
   ↓
Reverse associated transactions

This should be designed carefully rather than allowing normal document deletion.

Phase 38 — Print format design

Create a dedicated print format:

POS Exchange Receipt

Optimized for:

80mm thermal printer

I recommend including:

Company logo/name
Address/phone
Exchange number
Date/time
Cashier
Original invoice
Customer
Returned items
Replacement items
Returned total
New sale total
Difference
Payment/refund
Return invoice reference
New sales invoice reference
QR/barcode if useful
Thank-you message
Phase 39 — Print layout

Structure it:

================================
          COMPANY
       CONTACT INFO
================================

        EXCHANGE RECEIPT

Exchange: EXC-2026-000001
Date:     25-Aug-2026
Cashier:  John

Original:
POS-2026-000125

--------------------------------
RETURNED
--------------------------------
Item          Qty        Amount
Charger        1         500
--------------------------------
Returned Total          500 AFN

--------------------------------
NEW ITEMS
--------------------------------
Power Bank     1         750
--------------------------------
New Sale Total          750 AFN

================================
CUSTOMER PAYS             250 AFN
================================

Payment: Cash

Return:
RET-000001

New Sale:
SINV-000001

        THANK YOU
================================

Keep it compact for thermal printing.

Phase 40 — Optional QR code

The receipt can include a QR code containing something like:

Exchange ID
Original invoice
Exchange verification URL/reference

But don't put sensitive customer information into the QR unnecessarily.

Phase 41 — Logging

Server logs should record:

exchange_id
user
original_invoice
return_invoice
new_invoice
duration
success/failure
error category

Avoid logging sensitive payment/customer information unnecessarily.

Phase 42 — Performance

Because your client has heavy POS traffic:

The frontend should perform:

fast UI calculations

while the backend performs:

authoritative validation

Avoid unnecessary API requests.

For example, don't call the server every time the cashier increments quantity.

Instead:

Load invoice
       ↓
Load exchange data
       ↓
Cashier works locally
       ↓
One final authoritative API request

This keeps the cashier experience fast.

Phase 43 — Unit testing

Test the pure business logic independently.

Examples:

calculate_difference()
calculate_returnable_qty()
validate_return_qty()
validate_payment()

Example:

Return = 100
New Sale = 150
Expected = +50
Return = 150
New Sale = 100
Expected = -50
Return = 100
New Sale = 100
Expected = 0
Phase 44 — Integration testing

Test against an actual ERPNext database.

Verify:

Return
Sales Invoice
GL Entries
Stock Ledger
Returned quantity
Outstanding
New sale
Sales Invoice
GL Entries
Stock Ledger
Outstanding
Settlement
Payment
Cash account
Customer balance
Phase 45 — Accounting reconciliation testing

For every exchange scenario, verify:

Sales
Returns
Taxes
Receivable
Cash
Stock value

against the expected accounting result.

This is where you should involve someone who understands the client's accounting setup.

Phase 46 — Inventory reconciliation testing

Before/after:

Item stock
Warehouse stock
Stock value
Serials
Batches

must match the expected result.

Phase 47 — Failure testing

Intentionally make each stage fail.

For example:

Return succeeds
New Sale fails

Expected:

Return rolled back
New Sale doesn't exist
Exchange doesn't exist
Payment doesn't exist

Similarly:

Return succeeds
New Sale succeeds
Payment fails

The final behavior must match your chosen transaction boundary and ERPNext transaction semantics; verify this specifically in your environment.

Phase 48 — Duplicate request testing

Send exactly the same request twice.

Expected:

Request 1 → Exchange created
Request 2 → Existing exchange returned

No duplicate:

Return
Sale
Payment
Phase 49 — POS stress testing

Simulate:

50 exchanges
100 exchanges
500 exchanges

and monitor:

API response time
database locks
POS responsiveness
failed transactions
duplicate transactions
Phase 50 — Security testing

The API must not trust the frontend.

Test malicious requests such as:

change return amount
change price
change warehouse
change customer
return nonexistent item
return excessive quantity
submit another cashier's exchange
reuse exchange ID

The server must reject unauthorized manipulation.

Phase 51 — Migration/deployment

Create the custom DocTypes through the app so they are version-controlled.

For example:

jahan_kodak/
    hooks.py
    jahan_kodak/
        doctype/
            pos_exchange/
            pos_exchange_item/
            pos_exchange_payment/

Don't manually create production-only database structures.

Phase 52 — Staging installation

Before production:

Development
     ↓
Staging ERPNext
     ↓
Test
     ↓
User Acceptance Testing
     ↓
Production

Never test the first version directly on your live ERPNext database.

Phase 53 — User Acceptance Testing

Have an actual cashier test:

Find original invoice.
Return one item.
Add replacement.
Customer pays difference.
Print receipt.

Then:

Return expensive item.
Add cheaper item.
Refund difference.
Print receipt.

Then:

same-price exchange
multiple items
barcode scanning
serial items
batch items
discounts
taxes
Phase 54 — Accounting UAT

Have the accountant verify:

Return invoice
New sales invoice
Payment/refund
GL
Customer balance
Sales report
Tax report
Stock valuation

Do not consider the feature production-ready until accounting signs off.

Phase 55 — Production deployment

Deploy:

1. Backup database
2. Backup site/files
3. Install updated jahan_kodak
4. Run migrations
5. Clear cache
6. Build assets
7. Restart services
8. Verify POS
9. Verify Exchange
10. Monitor logs
Phase 56 — Production monitoring

For the first few days monitor:

Exchange count
Failed exchanges
Average exchange duration
Duplicate requests
Payment failures
Stock discrepancies
Accounting discrepancies
Print failures
Final production architecture

After all phases, the system should look like this:

                    ┌───────────────────┐
                    │    ERPNext POS    │
                    └─────────┬─────────┘
                              │
                         Return button
                              │
                              ▼
                    ┌───────────────────┐
                    │  Exchange UI      │
                    │  Jahan Kodak      │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ Exchange Service  │
                    │                   │
                    │ Validation        │
                    │ Pricing           │
                    │ Calculation       │
                    │ Idempotency       │
                    │ Transaction       │
                    └─────────┬─────────┘
                              │
                       Atomic operation
                              │
             ┌────────────────┴────────────────┐
             │                                 │
             ▼                                 ▼
   ┌────────────────────┐            ┌────────────────────┐
   │ ERPNext Return     │            │ ERPNext Sales      │
   │ Sales Invoice      │            │ Invoice            │
   │                    │            │                    │
   │ Negative qty       │            │ Positive qty       │
   └─────────┬──────────┘            └──────────┬─────────┘
             │                                  │
             ▼                                  ▼
       Stock + GL                         Stock + GL
             │                                  │
             └────────────────┬─────────────────┘
                              │
                              ▼
                    Payment / Refund
                              │
                              ▼
                    ┌───────────────────┐
                    │   POS Exchange    │
                    │   Audit Record    │
                    └─────────┬─────────┘
                              │
                              ▼
                    Exchange Print Format
                           80mm
The implementation principle

The most important rule for the whole project is:

Custom UI, custom orchestration, standard ERPNext accounting and inventory.

That gives you a fast exchange experience without taking responsibility for rebuilding ERPNext's accounting engine.

Recommended implementation order

Don't start with the POS UI. I would build it in this exact order:

1. Architecture/business rules
↓
2. DocTypes
↓
3. Backend validation/service
↓
4. Return transaction
↓
5. New Sales transaction
↓
6. Payment/refund
↓
7. Atomicity + idempotency
↓
8. Exchange audit record
↓
9. POS UI
↓
10. Print format
↓
11. Unit tests
↓
12. Integration tests
↓
13. Accounting/inventory UAT
↓
14. Staging
↓
15. Production

This ordering is deliberate: get the transaction engine correct before making the POS interface beautiful.