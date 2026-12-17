# Tab 5 — Cash & Treasury

**Route:** `/app/ceo-command-center/cash_treasury`  
**Tab Key:** `cash_treasury`  
**Best For:** CEO, CFO, Treasury Officer, Chief Accountant (multi-currency safe & bank liquidity, cash inflows vs. outflows, customer receivables aging, and supplier payables aging).

---

## 1. Purpose of This Dashboard

The **Cash & Treasury** dashboard answers the four most critical liquidity questions for leadership:
1. **How much real cash do we hold right now** across every branch safe and bank account—both in **native currency** (e.g., `AFN`, `USD`, `PKR`, `EUR`) and converted to **company base currency**?
2. **Are we cash-flow positive or negative** during the selected period (Total Cash Inflows vs. Total Cash Outflows)?
3. **How much money do customers owe us (AR)**, and how much of it is overdue?
4. **How much do we owe suppliers (AP)**, and which bills are past due?

---

## 2. Tab-Specific Controls (Sub-Filter Bar)

| Control | What It Does |
|---|---|
| **Account Type (`All Liquid` / `Cash Safes` / `Banks`)** | Filters all liquidity cards, charts, currency strip, and ledger rows strictly by real Chart of Accounts `Account.account_type` (`Cash`, `Bank`, or both). |
| **All Currencies** | Filters to accounts holding a specific real `Account.account_currency` (for example, `AFN` or `USD`). |
| **All Cash & Bank Groups** | Filters to accounts nested under a specific Chart of Accounts group (`Account.is_group = 1`, `lft..rgt`), such as *Cash In Hand* or *Bank Accounts*. |

---

## 3. Hero KPI Cards (4 Cards) & Multi-Currency Holdings Strip

### Card 1: Cash & Bank Position
- **What it shows:** Total cumulative closing balance across all filtered Cash & Bank accounts as of **`To Date`** (in Company base currency).
- **How it is calculated:**  
  `Closing Balance = Opening Balance (<= From Date - 1) + Period Inflows (Debit) - Period Outflows (Credit)` across non-cancelled `GL Entry` rows.
- **Delta badge:** Percentage change comparing **`To Date`** closing balance against the **opening balance** right before `From Date` (Green `▲` = cash balance grew).
- **Sparkline:** Up to 14-point running closing balance curve across the period.
- **Footer:** Split between **Safes** (`account_type = 'Cash'`) and **Banks** (`account_type = 'Bank'`).

### Card 2: Period Net Cash Flow
- **What it shows:** Net cash generated or burned during the selected date range.
- **How it is calculated:**  
  `Net Cash Flow = Total Cash Inflows (Debit) - Total Cash Outflows (Credit)` during `[From Date, To Date]`.
- **Delta badge & Sparkline:** Compares current period Net Cash Flow against the comparison period's Net Cash Flow. Sparkline turns crimson if net flow is negative, emerald if positive.
- **Footer:** **Inflows** (`+` green) and **Outflows** (`-` red).

### Card 3: Accounts Receivable (AR)
- **What it shows:** Total closing **General Ledger** Receivable balance as of **`To Date`** (`SUM(Debit - Credit)` across `root_type = 'Asset'` and `account_type = 'Receivable'`).
- **Header pill (`% Overdue` / `Current`):** Live overdue percentage across open Sales Invoices (`Red` if `>= 30%` overdue, `Green` if `0%` overdue).
- **Footer:** **Overdue** unpaid invoice total and count of **Open Inv.** (submitted unpaid `Sales Invoice`s with `is_consolidated = 0` and `outstanding_amount > 0.005`).

### Card 4: Accounts Payable (AP)
- **What it shows:** Total closing **General Ledger** Payable balance as of **`To Date`** (`SUM(Credit - Debit)` across `root_type = 'Liability'` and `account_type = 'Payable'`).
- **Header pill (`% Overdue` / `Current`):** Live overdue percentage across open Purchase Invoices (`Red` if `>= 30%` overdue, `Green` if `0%` overdue).
- **Footer:** **Overdue** unpaid supplier bill total and count of **Open Bills** (submitted unpaid `Purchase Invoice`s with `outstanding_amount > 0.005`).

### Multi-Currency Holdings Strip (Directly Below KPI Cards)
Automatically displays one clean horizontal card for **each real currency** configured on your Cash & Bank accounts (e.g., `AFN`, `USD`):
- Shows the **exact Native Balance** (`debit_in_account_currency - credit_in_account_currency`), the **Base Currency Equivalent** (for foreign currencies), the number of accounts in that currency, and its `% of liquidity`.

---

## 4. Charts & Tables

### Chart 1: Cash Flow & Closing Balance Trajectory
- **What it shows:** Auto-scaled (**Daily / Weekly / Monthly**) dual-axis chart with **Cash Inflows** (emerald bars), **Cash Outflows** (red bars), and the running **Closing Balance** (navy line on the right axis).
- **How to read it:** Instantly spot heavy cash-outflow days (supplier settlements, payroll, cargo payments) and watch your cash cushion over time.

### Chart 2: Liquidity Distribution
- **What it shows:** Donut chart breaking down positive closing Cash & Bank balances with **4 instant toggles**:
  1. **`Currency`** — Breakdown by native `Account.account_currency` (hover shows both native balance and base currency equivalent).
  2. **`Group`** — Breakdown by parent COA group account.
  3. **`Branch`** — Breakdown by `GL Entry.branch` (shows how much cash is held per branch + `Unassigned Branch`).
  4. **`Cash/Bank`** — Split between physical Cash Safes vs. Bank Accounts.

### Table 1: Cash Safes & Bank Accounts Ledger
Detailed statement of every leaf Cash & Bank account. Includes **`Filter cash / bank accounts...`** live search and **`All Accounts` / `Active Only`** toggle (hides dormant zero-balance accounts). **Click any account row** to open ERPNext's **`General Ledger`** report pre-filtered to that account, date range, and single branch (if selected).

| Column | What It Shows & Means |
|---|---|
| **`Account`** | Account number & name, parent COA group, and visual liquidity share bar. |
| **`Type / Currency`** | Tags showing `Cash` or `Bank` + native account currency (`AFN`, `USD`, etc.). |
| **`Opening`** | Balance right before `From Date` (in base currency). |
| **`Inflows`** | Total `Debit` posted during the period (money received into this safe/bank). |
| **`Outflows`** | Total `Credit` posted during the period (money paid out from this safe/bank). |
| **`Native Balance`** | Exact closing balance in the account's **native currency** (for USD safes, shows exact USD amount!). |
| **`Closing`** | Exact closing balance in **Company base currency** + `% share` of total liquidity. |

### Chart 3: Receivables vs. Payables Overdue Aging
- **What it shows:** Side-by-side grouped bar chart comparing **Open Receivables (AR)** (navy) against **Open Payables (AP)** (amber) across **5 due-date aging buckets** as of **Today**:
  1. **`Current (Not Due)`** — `due_date >= Today`
  2. **`1–30 Days`** overdue
  3. **`31–60 Days`** overdue
  4. **`61–90 Days`** overdue
  5. **`90+ Days`** overdue
- **Header Chips:** Total live **`Open AR`** and **`Open AP`** open invoice amounts.

### Tables 2 & 3: Top Outstanding Customers (AR) & Top Outstanding Suppliers (AP)
- Displays the **Top 15 Customers** who owe you the most money and **Top 15 Suppliers** you owe the most, ranked by live unpaid `outstanding_amount`.
- Shows open invoice count, overdue invoice count, overdue amount, and maximum overdue days (`max_overdue_days`).
- **Click Action:**
  - Click any **Customer** row → opens ERPNext's **`Accounts Receivable`** report pre-filtered to that Customer.
  - Click any **Supplier** row → opens ERPNext's **`Accounts Payable`** report pre-filtered to that Supplier.

---

## 5. What Must Be Configured in ERPNext for Accurate Data

1. **Set `Account Type` Accurately on Every Treasury Account (`Account`):**
   - Every cash box, showroom safe, petty cash box, and POS cash drawer must have **`Account Type = Cash`**.
   - Every bank account must have **`Account Type = Bank`**.
   - Every customer control account must have **`Root Type = Asset`** and **`Account Type = Receivable`**.
   - Every supplier control account must have **`Root Type = Liability`** and **`Account Type = Payable`**.
2. **Configure Native Currency on Foreign Cash/Bank Accounts (`Account`):**
   - For USD safes or USD bank accounts (e.g., *USD Safe - Kabul*, *AIB Bank USD*), set **`Account Currency`** (`account_currency`) = `USD` on the `Account` record.
   - Maintain up-to-date **`Currency Exchange`** rates (`/app/currency-exchange`) so base currency conversions match market rates.
3. **Tag `Branch` on All Cash/Bank Movements:**
   - Ensure **`Branch`** is populated on **Payment Entries**, **Journal Entries** (such as safe-to-bank deposits or inter-branch cash transfers), **POS Profiles**, and **Sales/Purchase Invoices**.
   - Remember: when transferring cash from Branch A Safe to HQ Bank, tag Branch A on the credit line and HQ/Central on the debit line—ERPNext's `Accounting Dimension (Branch)` automatic balancing (`Inter-Branch Clearing`) will keep every branch's ledger balanced.
4. **Set Accurate `Due Date` / `Payment Terms` on Credit Invoices:**
   - The **Receivables vs. Payables Overdue Aging** chart groups open invoices strictly by `(Today - Due Date)`. Always verify `Due Date` on credit `Sales Invoice`s and `Purchase Invoice`s (if blank, it falls back to `Posting Date`).
5. **Reconcile Payments Against Invoices (`Payment Reconciliation`):**
   - When customers pay or you pay suppliers, link the `Payment Entry` against the actual invoice(s) (or run **`Payment Reconciliation`**). If payments are left unallocated as advances, the **GL AR/AP Balance** drops, but the individual invoice's `outstanding_amount` stays open in the Aging table!

---

## 6. Quick Troubleshooting

| Symptom | Likely Cause & Fix |
|---|---|
| **AR or AP KPI Card figure differs slightly from the `Open AR / Open AP` Aging chip** | Two normal reasons:<br>1. **Unallocated Advances / Credit Notes:** GL AR/AP includes unallocated customer/supplier advances and journal entries, whereas Invoice Aging only sums open unpaid invoices (`outstanding_amount > 0`). Run **Payment Reconciliation** to match advances to open invoices.<br>2. **Historical `To Date`:** The KPI cards show the GL closing balance as of your selected **`To Date`**, while the Invoice Aging chart reflects **live open invoices as of Today**. |
| **A USD safe shows under `AFN` in the Currency Strip** | Open that `Account` in Chart of Accounts and check **`Account Currency`**. If left blank, it defaults to the Company's base currency (`AFN`). |
| **A branch's Cash Safe shows a negative closing balance `(red)`** | Cash payments/deposits were recorded out of that safe before POS cash collections were closed/posted, or a safe transfer was posted with the wrong `Branch`. Click the row to inspect the General Ledger. |
| **A newly created Bank account doesn't show up** | Open the `Account` and confirm **`Account Type`** = `Bank` (not blank) and **`Is Group`** is unchecked. |

---

## 7. Technical Reference

- **API Method:** `jahan_kodak.api.ceo_dashboard.cash_treasury.get_cash_and_treasury`
- **Backend Source:** `apps/jahan_kodak/jahan_kodak/api/ceo_dashboard/cash_treasury.py`
- **Frontend Renderer:** `apps/jahan_kodak/jahan_kodak/jahan_kodak/page/ceo_command_center/ceo_command_center.js` (`load_cash_treasury`, `render_cash_treasury`)
- **Primary Database Tables Queried:**
  - `tabAccount` (`account_type IN ('Cash', 'Bank', 'Receivable', 'Payable')`, `account_currency`, nested-set `lft..rgt`)
  - `tabGL Entry` (`debit`, `credit`, `debit_in_account_currency`, `credit_in_account_currency`, `branch`, `is_cancelled = 0`)
  - `tabSales Invoice` (`docstatus = 1`, `is_consolidated = 0`, `outstanding_amount > 0.005`, `due_date`)
  - `tabPurchase Invoice` (`docstatus = 1`, `outstanding_amount > 0.005`, `due_date`)
