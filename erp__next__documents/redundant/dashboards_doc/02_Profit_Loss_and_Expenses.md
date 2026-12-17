# Tab 2 — Profit, Loss & Expenses

**Route:** `/app/ceo-command-center/pnl_expenses`  
**Tab Key:** `pnl_expenses`  
**Best For:** CEO, CFO, Chief Accountant, Finance Team, Branch Managers (deep cost control, branch profitability benchmarking, and budget monitoring).

---

## 1. Purpose of This Dashboard

While **Executive Overview** shows top-level P&L totals, **Profit, Loss & Expenses** lets you dissect *where every Afghani of cost is going* and *which branches operate most efficiently*:
- Compare **Net Revenue, COGS, Operating Expenses, and Net Profit** side-by-side across all branches.
- Identify your **single largest expense driver** and top spending accounts.
- Track how your expense mix evolves over time alongside **Net Margin %**.
- Measure overhead discipline via **OpEx per 100 Sales** per branch.
- Audit every individual expense ledger account against the prior period—and against your **ERPNext Annual Budgets**—with one-click drill-down into the **General Ledger**.

---

## 2. Tab-Specific Controls (Sub-Filter Bar)

In addition to the global Company, Date Range, Comparison Mode, and Branch Scope filters, this tab provides:

| Control | What It Does |
|---|---|
| **COA Expense Group** | Filters the *Top Expense Accounts* chart, *Expense Mix Trajectory*, *Largest Cost Driver* card, and *Expense Ledger* table to a specific parent Expense Group from your real ERPNext Chart of Accounts (e.g., *Indirect Expenses*, *Direct Expenses*, *Administrative Expenses*). Uses COA tree hierarchy (`lft..rgt`) so all sub-accounts are included automatically. |
| **Operating Expenses Only** / **Include COGS** | By default, expense charts and the Expense Ledger **exclude** `Cost of Goods Sold` so pure overhead costs (rent, salaries, utilities) are not drowned out by merchandise purchases. Click **`Include COGS`** to view total expenses including Cost of Goods Sold. |
| **Open Full CPA Profit & Loss →** | Jumps directly to `/app/branch-financial-statements` for full multi-column CPA statements and formatted Excel exports. |
| **Filter expense accounts...** *(Search box)* | Instant client-side search inside the Expense Ledger table by account name, account number, or parent group. |

---

## 3. Hero KPI Cards (4 Cards)

### Card 1: Gross Profit
- **What it shows:** `Net Revenue - COGS` for the selected period and branch scope.
- **Delta badge & Sparkline:** Period-over-period % change and up to 14-point trend.
- **Footer:** **Gross Margin %** (`Gross Profit / Net Revenue × 100`) and total **COGS**.

### Card 2: Operating Expenses
- **What it shows:** Total Operating Expenses (`root_type = 'Expense'` excluding `account_type = 'Cost of Goods Sold'`).
- **Delta badge (Inverted Polarity):** Green `▼` when expenses decrease; Red `▲` when expenses increase.
- **Footer:** **OpEx / Rev** (`Operating Expenses / Net Revenue × 100`) and **Total Costs** (`COGS + OpEx`).

### Card 3: Net Profit / (Loss)
- **What it shows:** `Net Revenue - Total Expense`. Shown in red parentheses if a net loss.
- **Delta badge & Sparkline:** Period-over-period % change; sparkline turns crimson on loss, emerald on profit.
- **Footer:** **Net Margin %** and **Prior** period Net Profit.

### Card 4: Largest Cost Driver
- **What it shows:** The single highest-spending expense account matching your active **COA Expense Group** and **Include COGS** filters.
- **Header pill:** That account's **`% Share`** of the filtered expenses (or count of active expense accounts if none posted).
- **Footer:**
  - **Spend:** Exact spend posted to that top account.
  - **Top Branch:** The branch generating the highest Net Profit in the selected period.

---

## 4. Charts & Tables

### Chart 1: Branch Profitability Comparison
- **What it shows:** Grouped vertical bars comparing each active branch's **Net Revenue**, **Total Costs**, and **Net Profit** side-by-side.
- **Why it matters:** Immediately highlights high-revenue branches that produce low or negative profit because their local costs are too high.

### Chart 2: Top Expense Accounts
- **What it shows:** Horizontal ranked bar chart of the **Top 8 Expense Accounts** (plus an **`Other`** bucket combining remaining accounts), respecting your `COA Expense Group` and `Include COGS` toggles.
- **Tooltip:** Displays full account name, exact spend amount, and `% Share of Expenses`.

### Chart 3: Expense Mix & Net Margin % Trajectory
- **What it shows:** Auto-scaled (**Daily / Weekly / Monthly**) stacked bar chart of your **Top 5 Expense Accounts** (+ `Other`) overlaid with a green **`Net Margin %`** line on the right axis.
- **Why it matters:** Visually reveals which specific cost category jumped on days/months when Net Margin dropped (e.g., payroll posting day, rent day, or unexpected repair bills).

### Table 1: Branch Profitability & Overhead Efficiency Matrix
Ranked top-to-bottom by **Net Profit**. **Click any branch row** to filter the entire Command Center to that branch.

| Column | What It Shows & Means |
|---|---|
| **`#` / `Branch`** | Rank badge + Branch name + green bar showing share of total positive company profit. |
| **`Net Revenue`** | Total GL Income (`Credit - Debit`) for that branch. |
| **`COGS`** | Direct Cost of Goods Sold for that branch. |
| **`Gross Profit`** | `Net Revenue - COGS`, with **`GM %`** underneath. |
| **`Operating Exp.`** | All non-COGS expenses for that branch. |
| **`OpEx / 100`** | `(Operating Expenses / Net Revenue) × 100`. Shows how much overhead the branch spends to generate every 100 units of sales—**lower is more efficient**. |
| **`Net Profit`** | Bottom-line profit + period-over-period `%` change underneath. |
| **`Net Margin`** | `(Net Profit / Net Revenue) × 100` + **`% share`** of total company positive profit. |

### Table 2: Expense Ledger Variance Breakdown
Lists every posted expense account matching your filters, ranked from highest spend to lowest. **Click any account row** to open ERPNext's **`General Ledger`** report pre-filtered to that exact Account, Company, Date Range, and Branch (when a single branch is selected).

| Column | What It Shows & Means |
|---|---|
| **`Expense Account`** | Account number & name + parent COA group name underneath. |
| **`Current Period`** | Net expense (`Debit - Credit`) in the selected date range. |
| **`Previous Period`** | Net expense in the comparison period. |
| **`Change`** | Exact currency difference (`Current - Previous`) and `%` variance. **Red `+`** = cost rose; **Green `-`** = cost dropped. |
| **`% of Exp.`** | This account's share of total filtered expenses. |
| **`% of Rev.`** | This account's cost as a percentage of total Net Revenue. |
| **`Annual Budget`** *(Appears automatically when budgets exist)* | Total submitted ERPNext **`Budget`** amount for overlapping Fiscal Year(s), plus a visual utilization bar (`Current Period / Annual Budget × 100%`). Bar turns red when utilization exceeds `100%`. |

---

## 5. What Must Be Configured in ERPNext for Accurate Data

1. **Clean Chart of Accounts Hierarchy (`Account`):**
   - Organize Expense accounts logically under clear parent **Group** accounts (`is_group = 1`, `root_type = 'Expense'`), such as *Direct Expenses*, *Payroll & Benefits*, *Store Rent & Utilities*, *Logistics & Freight*, *Marketing*. These parent groups automatically populate the **`COA Expense Group`** filter dropdown.
   - Ensure COGS accounts have **`Account Type = Cost of Goods Sold`** so the **`Operating Expenses Only` / `Include COGS`** switch separates merchandise cost from operating overhead cleanly.
2. **Tag Branch on Every Expense Voucher:**
   - Train accounting staff to fill in **`Branch`** on all Expense **Journal Entries**, **Purchase Invoices** (for non-stock services like rent, electricity, internet), **Salary Slips / Payroll Entries**, and **Expense Claims**.
   - Without `Branch`, expenses fall under `Unassigned Branch`, making branch-level `OpEx / 100` and `Net Margin` artificially high.
3. **Optional — Enable the `Annual Budget` Column (`Budget`):**
   - If you want the **Annual Budget** column and progress bars to appear automatically in the Expense Ledger:
     1. Go to **`Budget`** (`/app/budget`) → **Add Budget**.
     2. Choose **`Company`** and **`Fiscal Year`** (must overlap your dashboard date range).
     3. Set **`Budget Against`**:
        - For **branch-specific filtering**, set **`Budget Against = Branch`** and select the **`Branch`** (this is what the dashboard filters on when a specific branch or branch-restricted user is active!).
        - For company-wide budgets (when viewing all branches unrestricted), budgets across Cost Center / Project / Branch are summed by account.
     4. Add rows in the **Budget Accounts** table with each Expense Account and its annual `Budget Amount`.
     5. **Submit** the Budget (`docstatus = 1`).
4. **Active Fiscal Years (`Fiscal Year`):**
   - Ensure your current **`Fiscal Year`** is not disabled and has accurate `year_start_date` and `year_end_date` (required for `YTD` preset and `Budget` matching).

---

## 6. Quick Troubleshooting

| Symptom | Likely Cause & Fix |
|---|---|
| **`Annual Budget` column is not visible** | No submitted (`docstatus = 1`) `Budget` records exist for the Company and Fiscal Year overlapping your selected dates—or if you filtered to a specific Branch, the Budgets were created against `Cost Center` instead of `Budget Against = Branch`. |
| **COGS accounts show up in `Operating Expenses Only` mode** | Open those COGS accounts in Chart of Accounts and set **`Account Type`** = `Cost of Goods Sold`. |
| **All expenses appear under `Unassigned Branch`** | Expense vouchers (Journal Entries, Payroll, Utility bills) were posted without selecting a **`Branch`**. Enable `Branch` on vouchers going forward, or use Branch Accounting backfill for historical cleanup. |
| **Expense total is slightly negative on one account** | A credit note, vendor rebate, or expense reversal exceeded debits in that date range (`Debit - Credit < 0`). Click the row to inspect the General Ledger entries. |

---

## 7. Technical Reference

- **API Method:** `jahan_kodak.api.ceo_dashboard.pnl_expenses.get_pnl_and_expenses`
- **Backend Source:** `apps/jahan_kodak/jahan_kodak/api/ceo_dashboard/pnl_expenses.py`
- **Frontend Renderer:** `apps/jahan_kodak/jahan_kodak/jahan_kodak/page/ceo_command_center/ceo_command_center.js` (`load_pnl_expenses`, `render_pnl_expenses`)
- **Primary Database Tables Queried:**
  - `tabGL Entry` + `tabAccount` (`root_type IN ('Income', 'Expense')`, `account_type`, nested-set `lft`/`rgt`, excluding `Period Closing Voucher` and cancelled entries)
  - `tabBudget` + `tabBudget Account` + `tabFiscal Year` (optional Annual Budget integration)
