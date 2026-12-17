# Tab 1 — Executive Overview

**Route:** `/app/ceo-command-center/executive_overview`  
**Tab Key:** `executive_overview`  
**Best For:** CEO, Managing Director, General Manager (daily morning brief across finance, cash, inventory, branches, and operational risks).

---

## 1. Purpose of This Dashboard

The **Executive Overview** gives leadership a complete, single-screen health check of the business in 30 seconds:
- How much did we sell, spend, and earn in profit during the selected period?
- How much liquid cash (safes + banks) and sellable inventory do we currently hold?
- Which branches are driving the highest sales and profit—from top to bottom?
- What urgent operational problems need immediate attention today (negative stock, overdue receivables, delayed purchase orders, unclosed POS shifts)?

---

## 2. Hero KPI Cards (Top 6 Cards)

All 6 cards respond to the **Company**, **Date Range**, **Comparison Mode**, and **Branch Scope** filters at the top of the page.

### Card 1: Net Revenue
- **What it shows:** Total net income posted to your Profit & Loss accounts during the selected date range.
- **How it is calculated:**  
  `Net Revenue = SUM(Credit - Debit)` across all non-cancelled `GL Entry` rows on accounts with `root_type = 'Income'` (excluding `Period Closing Voucher`).
- **Delta badge (`▲ / ▼ %`):** Percentage change compared to the chosen comparison period (Green `▲` = higher revenue, Red `▼` = lower revenue).
- **Sparkline:** Up to 14-point trend of net revenue across the selected period.
- **Footer metrics:**
  - **Gross Sales:** Total `Credit` posted to Income accounts (sales before returns/credit notes).
  - **Returns:** Total `Debit` posted to Income accounts (sales returns, credit notes, or income reversals).

### Card 2: Gross Profit
- **What it shows:** Profit remaining from Net Revenue after deducting the direct cost of goods sold (COGS).
- **How it is calculated:**  
  `Gross Profit = Net Revenue - COGS`, where `COGS = SUM(Debit - Credit)` on Expense accounts whose `account_type = 'Cost of Goods Sold'`.
- **Delta badge & Sparkline:** Period-over-period change and up to 14-point trend.
- **Footer metrics:**
  - **Gross Margin:** `(Gross Profit / Net Revenue) × 100%`. Tells you how many cents of gross profit you keep per 100 of sales.
  - **COGS:** Total Cost of Goods Sold for the period.

### Card 3: Operating Expenses
- **What it shows:** All business running expenses (salaries, rent, utilities, marketing, transport, etc.) **excluding** Cost of Goods Sold.
- **How it is calculated:**  
  `Operating Expenses = SUM(Debit - Credit)` on accounts where `root_type = 'Expense'` AND `account_type != 'Cost of Goods Sold'`.
- **Delta badge (Inverted Polarity):** Because lower spending is healthier, a **decrease** shows as Green (`▼`), while an **increase** shows as Red (`▲`).
- **Footer metrics:**
  - **OpEx / Revenue:** `(Operating Expenses / Net Revenue) × 100%` (overhead burden ratio).
  - **Total Costs:** `COGS + Operating Expenses` combined.

### Card 4: Net Profit / (Loss)
- **What it shows:** The true bottom-line profit (or loss, displayed in red parentheses) for the period.
- **How it is calculated:**  
  `Net Profit = Net Revenue - (COGS + Operating Expenses)`.
- **Delta badge & Sparkline:** Period-over-period comparison (sparkline turns crimson if Net Profit is negative, emerald if positive).
- **Footer metrics:**
  - **Net Margin:** `(Net Profit / Net Revenue) × 100%`.
  - **Prior:** Net Profit from the comparison period for instant side-by-side context.

### Card 5: Total Cash On Hand
- **What it shows:** Cumulative closing balance across all Cash and Bank accounts as of the selected **`To Date`**.
- **How it is calculated:**  
  `Total Cash = SUM(Debit - Credit)` across all non-cancelled `GL Entry` rows posted `<= To Date` on accounts with `account_type IN ('Cash', 'Bank')`.
- **Delta badge:** Percentage change comparing the closing balance on **`To Date`** against the opening balance the day before **`From Date`** (shows whether cash grew or shrank during the period).
- **Sparkline:** Running closing balance trajectory across up to 14 intervals in the period.
- **Footer metrics:**
  - **Cash Accounts:** Closing balance of accounts with `account_type = 'Cash'` (branch safes, petty cash, POS drawers).
  - **Bank Accounts:** Closing balance of accounts with `account_type = 'Bank'`.

### Card 6: Available Inventory
- **What it shows:** **Live** current valuation of all stock across your authorized leaf warehouses right now.
- **How it is calculated:**  
  `Total Stock Valuation = SUM(Bin.stock_value)` joined to leaf `Warehouse` (`is_group = 0`) scoped by `Warehouse.branch`.
- **Header pill (`Avail. Units`):** `SUM(Bin.actual_qty - Bin.reserved_qty)` — total physical units not reserved for open Sales Orders.
- **Footer metrics:**
  - **In-Stock SKUs:** Distinct items with `actual_qty > 0`.
  - **Reserved** *(if any stock is reserved)* or **Warehouses** *(count of active warehouses holding non-zero stock/value)*.

> **Note:** Unlike the 5 financial cards above, **Available Inventory** is always a **live right-now snapshot** from `tabBin` (it filters by Company and Branch, not by historical date range).

---

## 3. Charts & Analytical Panels

### Chart 1: Revenue, Total Costs & Net Profit
- **What it shows:** A combined bar-and-line chart comparing **Net Revenue** (navy bars), **Total Costs** (amber bars), and **Net Profit** (emerald trend line) over time.
- **Automatic time scale:**
  - `1–35 days` selected → **Daily** bars.
  - `36–120 days` selected → **Weekly** bars.
  - `> 120 days` selected → **Monthly** bars.
- **How to read it:** Instantly spot slow days, expense spikes, or periods where the Net Profit line dips below zero.

### Chart 2: Profit & Loss Bridge (Waterfall)
- **What it shows:** Step-by-step financial waterfall from top-line sales down to final profit:
  1. **Gross Sales** (starting bar)
  2. **Less: Returns** (step down)
  3. **Less: COGS** (step down)
  4. **Gross Profit** (subtotal bar)
  5. **Less: Operating Exp.** (step down)
  6. **Net Profit** (final bottom-line bar — emerald if profit, red if loss)
- **Why it matters:** Shows at a glance whether weak profit was caused by high returns, low product margins (COGS), or excessive overhead (Operating Expenses).

### Table: Most Active Branches — Ranked Top to Bottom
- **What it shows:** Every active branch (plus `Unassigned Branch` if present) ranked from highest to lowest.
- **Interactive Sort Pills:** Switch ranking instantly between **`Revenue`**, **`Net Profit`**, **`Invoices`**, and **`Margin %`**.
- **Columns:**
  - **`#`** — Rank badge (Top 3 highlighted).
  - **`Branch`** — Branch name + visual revenue share progress bar.
  - **`Net Sales`** — GL Net Revenue + period growth `%` + `% share` of company revenue.
  - **`Invoices`** — Non-double-counted total submitted invoices (`Sales Invoice` + unconsolidated `POS Invoice`) + **`Avg`** ticket size (`Gross Sales / Sales Invoice Count`).
  - **`Net Profit`** — Branch Net Profit + **`GM`** (Gross Margin `%`).
  - **`Net Margin`** — Net Profit `%` of Net Revenue + **`Ret`** (Sales Return Rate `%`).
- **Click Action:** Clicking any branch row **filters the entire Command Center** to that branch (click again or click `All Branches` to clear).

### Panel: Executive Attention & Risk Watchlist
Monitors **9 live operational risk checks**, sorted automatically by severity (**Red = Critical**, **Amber = Attention**, **Blue = Info**). Clicking any alert jumps straight to the relevant ERPNext report or list to fix it.

| # | Alert Title | Severity | Exact Trigger Rule (Database Schema) | Click Opens |
|---|---|---|---|---|
| 1 | **Negative Stock Detected** | Critical (Red) | Any authorized warehouse bin with `Bin.actual_qty < 0`. | `Stock Balance` report |
| 2 | **Items Below Reorder Level** | Attention (Amber) | Any `Item Reorder` rule (`warehouse_reorder_level > 0`) where `Bin.projected_qty <= warehouse_reorder_level`. | `Stock Projected Qty` report |
| 3 | **Active Selling Items Out of Stock** | Attention (Amber) | Stock items sold on a submitted non-return `Sales Invoice` in the **last 30 days** whose total current `actual_qty - reserved_qty <= 0` in the selected branch scope. | `Stock Balance` report |
| 4 | **Open POS Shifts Over 24 Hours** / **Active Open POS Shifts** | Critical (if any shift `>= 24h`) / Info (otherwise) | Submitted `POS Opening Entry` with `status = 'Open'` (scoped via `POS Profile.branch`). | `POS Closing Summary` page |
| 5 | **Overdue Customer Receivables** | Critical (Red) | Submitted `Sales Invoice` with `outstanding_amount > 0.01` and `due_date < Today`. | `Accounts Receivable` report |
| 6 | **Overdue Supplier Payables** | Attention (Amber) | Submitted `Purchase Invoice` with `outstanding_amount > 0.01` and `due_date < Today`. | `Accounts Payable` report |
| 7 | **Delayed Open Purchase Orders** | Critical (Red) | Submitted `Purchase Order` not Completed/Closed/Cancelled where `COALESCE(expected_arrival_date, schedule_date) < Today`. Displays total unreceived value. | `Purchase Order` list |
| 8 | **Pending Material Requests** | Info (Blue) | Submitted `Material Request` with `status IN ('Pending', 'Partially Ordered', 'Partially Received')`. | `Material Request` list |
| 9 | **Unassigned Branch P&L Activity** *(Unrestricted HQ users only)* | Info (Blue) | Income or Expense GL entries posted in the selected period with a blank `branch`. | `Branch Financial Statements` page |

If all 9 checks are clean, a green checkmark message appears: *"All monitored risk indicators are clean — no open exceptions detected."*

---

## 4. What Must Be Configured in ERPNext for Accurate Data

Follow this checklist so every card and alert on **Executive Overview** reflects reality:

1. **Chart of Accounts Classification (`Account`):**
   - All sales / revenue accounts must have `Root Type = Income`.
   - All direct product cost accounts (e.g., *Cost of Goods Sold*, *Stock Adjustment* if treated as direct cost) must have **`Account Type = Cost of Goods Sold`** under `Root Type = Expense`. If this is missing, COGS will show `0` and Gross Profit will be overstated while Operating Expenses will be overstated!
   - All cash safes/drawers must have **`Account Type = Cash`** and all bank accounts must have **`Account Type = Bank`**.
2. **Branch Tagging (`Accounting Dimension = Branch`):**
   - Ensure the **`Branch`** Accounting Dimension is active (see [README.md](./README.md)).
   - Select the correct **`Branch`** on Sales Invoices, POS Profiles, Purchase Invoices, Expense Journal Entries, and Payment Entries so each branch's Revenue, Costs, Profit, and Cash are attributed accurately rather than landing in `Unassigned Branch`.
3. **Warehouse → Branch Mapping (`Warehouse`):**
   - Open every leaf **`Warehouse`** and set **`Branch`** (`Warehouse.branch`). Otherwise, branch-filtered views will omit that warehouse's inventory valuation and stock alerts.
4. **POS Profile → Branch Mapping (`POS Profile`):**
   - Set **`Branch`** on every `POS Profile` so **Open POS Shifts** alerts and POS revenue map to the right branch.
5. **Item Reorder Levels (`Item → Reorder Level` table):**
   - To activate the **Items Below Reorder Level** alert, add rows in the **Auto Re-order** table on key `Item` records with `Warehouse` and `Re-order Level > 0`.
6. **Accurate Invoice Due Dates & PO Arrival Dates:**
   - Ensure `Payment Terms` / `Due Date` are set properly on credit Sales & Purchase Invoices (for Overdue AR/AP alerts).
   - Fill in **`Expected Arrival Date`** (or **`Required By / schedule_date`**) on Purchase Orders so delayed shipments trigger Alert #7 accurately.
7. **Close POS Shifts Daily:**
   - Cashiers should create and submit a **`POS Closing Entry`** at the end of every shift. Until consolidated, `POS Invoice` counts are still shown in the Leaderboard, but GL revenue is posted upon consolidation/Sales Invoice submission.

---

## 5. Quick Troubleshooting

| Symptom | Likely Cause & Fix |
|---|---|
| **COGS is `0` and Gross Margin is `100%`** | Either Perpetual Inventory is not posting COGS on delivery/POS closing, or your COGS account in Chart of Accounts does not have `Account Type = Cost of Goods Sold`. |
| **A branch shows sales in Tab 4 (`Branch Sales & POS`) but `0` Revenue here** | Cashiers have submitted `POS Invoice`s, but the **POS Closing Entry** has not been submitted yet (which posts GL entries), OR the consolidated Sales Invoice had a blank `Branch`. |
| **Branch Cash On Hand looks lower than expected** | Payment Entries or POS collections were posted without a `Branch` on the Cash/Bank GL line (check `Unassigned Branch`), or the safe account's `Account Type` is not set to `Cash` / `Bank`. |
| **Alert #9 (`Unassigned Branch P&L Activity`) keeps appearing** | Some Journal Entries, Expense Claims, or Invoices were posted without selecting a `Branch`. Click the alert to open Branch Financial Statements and inspect which vouchers are missing a Branch. |

---

## 6. Technical Reference

- **API Method:** `jahan_kodak.api.ceo_dashboard.overview.get_executive_overview`
- **Backend Source:** `apps/jahan_kodak/jahan_kodak/api/ceo_dashboard/overview.py`
- **Frontend Renderer:** `apps/jahan_kodak/jahan_kodak/jahan_kodak/page/ceo_command_center/ceo_command_center.js` (`load_executive_overview`, `render_overview`)
- **Primary Database Tables Queried:**
  - `tabGL Entry` + `tabAccount` (Net Revenue, COGS, OpEx, Net Profit, Cash/Bank Position)
  - `tabBin` + `tabWarehouse` (Live Available Inventory & Negative Stock)
  - `tabSales Invoice` + `tabPOS Invoice` (Non-double-counted Branch Invoice Volume & Overdue AR)
  - `tabItem Reorder`, `tabSales Invoice Item`, `tabItem` (Reorder Breaches & Active Selling Out-of-Stock)
  - `tabPOS Opening Entry` + `tabPOS Profile` (Open POS Shifts)
  - `tabPurchase Invoice`, `tabPurchase Order`, `tabMaterial Request` (Overdue AP, Delayed POs, Pending MRs)
