# Tab 4 — Branch Sales & POS

**Route:** `/app/ceo-command-center/branch_sales_pos`  
**Tab Key:** `branch_sales_pos`  
**Best For:** CEO, Retail Operations Manager, Sales Manager, Branch Supervisors (live retail counter sales, peak shopping hours, cashier output, returns monitoring, and payment collection mix).

---

## 1. Purpose of This Dashboard

The **Branch Sales & POS** dashboard tracks real-time commercial sales performance across every retail counter (**POS**) and wholesale/B2B (**Direct Sales**) channel—even **before** end-of-day POS Closing consolidation runs.

> **Zero Double-Counting Architecture:**  
> In ERPNext, closing a POS shift creates consolidated `Sales Invoice` summary documents (`is_consolidated = 1`) from individual `POS Invoice` receipts. To guarantee **zero double-counting** while preserving exact receipt counts, cashier names, and hourly timestamps:
> - **POS Counter channel** reads **all submitted `POS Invoice`** documents.
> - **Direct / B2B channel** reads **submitted non-opening `Sales Invoice`** documents where **`is_consolidated = 0`** (completely excluding consolidated POS summary invoices).

---

## 2. Tab-Specific Controls (Sub-Filter Bar)

| Control | What It Does |
|---|---|
| **Channel (`All Channels` / `POS Counter` / `Direct / B2B`)** | Isolate retail counter transactions (`POS Invoice`), wholesale/direct invoicing (`Sales Invoice` with `is_consolidated = 0`), or view both combined. |
| **All POS Profiles** | Filters down to a single POS counter / register (`POS Profile`), scoped to your authorized branches. |
| **All Customer Groups** | Filters sales, heatmap, payment mix, and rankings by real ERPNext **`Customer Group`** hierarchy (`lft..rgt`)—e.g., *Walk-in / Retail*, *Wholesale*, *Corporate*. |

---

## 3. Hero KPI Cards (4 Cards)

### Card 1: Net Sales Revenue
- **What it shows:** Total net sales (`SUM(base_net_total)`, which automatically subtracts negative return invoices) across the selected channel(s), date range, and branches.
- **Delta badge & Sparkline:** Period-over-period % change and up to 14-point trend.
- **Footer:**
  - **Gross:** Sum of `base_net_total` on non-return sales bills (`is_return = 0`).
  - **Discounts:** Sum of `base_discount_amount` given on non-return sales bills.

### Card 2: Completed Sales Bills
- **What it shows:** Total number of completed non-return sales invoices (`is_return = 0`).
- **Delta badge & Sparkline:** Volume growth `%` vs. comparison period + bill-volume sparkline.
- **Footer:** Split between **POS** bills and **Direct B2B** bills.

### Card 3: Average Ticket Size
- **What it shows:** Average sale value per completed customer bill.
- **How it is calculated:**  
  `Average Ticket Size = Gross Sales / Completed Sales Bills`.
- **Delta badge & Sparkline:** Period-over-period change in basket size + sparkline.
- **Footer:** Separate **POS Avg** ticket vs. **B2B Avg** ticket so large wholesale orders don't mask retail counter basket size.

### Card 4: Return & Exchange Rate
- **What it shows:** Percentage of gross sales value refunded/returned through return/exchange invoices (`is_return = 1`).
- **How it is calculated:**  
  `Return Rate % = (ABS(Return Net Total) / Gross Sales) × 100%`.
- **Delta badge (Inverted Polarity, measured in `pp` = percentage points):** Green `▼` when return rate drops; Red `▲` when return rate rises. The main figure also turns **crimson red** automatically when Return Rate reaches **`>= 15%`**.
- **Footer:** Total count of **Return Bills** and exact **Refunded** amount.

---

## 4. Charts & Tables

### Chart 1: Sales Trajectory & Channel Mix
- **What it shows:** Auto-scaled (**Daily / Weekly / Monthly**) stacked bar chart showing **POS Counter** net sales (navy) + **Direct / B2B** net sales (teal).
- **Overlay Toggle Pills:**
  - **`Overlay: Bills`** — Adds an amber trend line showing number of completed sales bills on the right axis.
  - **`Return %`** — Switches the trend line to crimson showing the period-by-period Return Rate %.

### Chart 2: Payment Mode Mix
- **What it shows:** Donut chart breaking down net collections across every real ERPNext **`Mode of Payment`** (`tabSales Invoice Payment`), plus **`On Account (Credit)`** for unpaid Direct/B2B invoices.
- **Exact Drawer Math:** For Cash payment modes (`type = 'Cash'`), the dashboard automatically deducts `base_change_amount` (cash change handed back to customers) from gross cash tendered so **Net Collected** matches actual physical cash kept in the drawer!
- **Tooltip:** Displays Net Collected, Gross Collected, Refunds, Invoice Count, and `% Share`.

### Chart 3: Peak Trading Hours Heatmap
- **What it shows:** A full **7 days × 24 hours** matrix (**Saturday through Friday** × **00:00 through 23:00**) built from exact invoice `posting_date` and `posting_time`.
- **Automatic `Peak Slot` Chip:** Highlights your single busiest day & hour right in the panel header (e.g., `Peak Slot: Thu 16:00 · 420.5K AFN`).
- **Toggle Pills:** Switch cell shading between **`Gross Sales`** and **`Bills`** (foot traffic / transaction count).
- **How to use it:** Optimize cashier shift scheduling, lunch breaks, and stock replenishment around real peak customer traffic.

### Table 1: Most Active Branches & POS Counters
Ranked top-to-bottom. Includes **2 view toggles** and **4 sort buttons**:
- **View Toggle:** **`By Branch`** or **`By POS Profile`**.
- **Sort Pills:** **`Net Sales`**, **`Bills`**, **`Avg Ticket`**, or **`Return %`**.
- **Click Action:**
  - In `By Branch` mode, clicking a row **filters the entire Command Center** to that branch.
  - In `By POS Profile` mode, clicking a row **filters this tab** to that specific POS counter (click again to clear).

### Table 2: Cashier & Sales User Activity
- **What it shows:** Ranked list of individual cashiers / sales users showing their Net Sales, Completed Bills, Return Bills, Average Ticket, and Return Rate %.
- **Attribution Rule:** Attributed strictly via the ERPNext document **`owner`** (logged-in user who created the invoice).
- **Click Action:** Click any cashier row to open the **`POS Invoice`** list filtered to that `owner` (`docstatus = 1`).

### Table 3: Top Customers & Categories
Switchable between two Top-15 rankings:
- **`Top Customers`** — Ranked by Net Sales; shows Customer Name, Customer Group, Bills, Avg Ticket, and Net Sales. **Click any customer row** to open their submitted **`Sales Invoice`** list.
- **`By Item Group`** — Ranked by Net Sales across real `Item.item_group` categories; shows Net Qty Sold, Net Sales, and `% Share`. **Click any category row** to open ERPNext's **`Item-wise Sales Register`** report pre-filtered to that Item Group and date range.

---

## 5. What Must Be Configured in ERPNext for Accurate Data

1. **Assign `Branch` to Every `POS Profile`:**
   - Open every **`POS Profile`** (`/app/pos-profile`) and set **`Branch`**. ERPNext automatically copies this `Branch` onto every `POS Invoice` created at that counter.
2. **Create Individual Login Accounts per Cashier (`User`):**
   - Because **Cashier & Sales User Activity** tracks `owner` (the logged-in ERPNext user), each cashier must log in with their own ERPNext user account rather than sharing a generic `cashier@` or `Administrator` account.
3. **Configure `Mode of Payment` Types Properly (`Mode of Payment`):**
   - Open every **`Mode of Payment`** (`/app/mode-of-payment`) and set **`Type`** accurately (`Cash`, `Bank`, or `General`). Setting `Type = Cash` on your Cash modes is essential so customer change (`base_change_amount`) is automatically deducted from the right Cash bucket in **Payment Mode Mix**.
4. **Verify Server / Site Timezone (`System Settings`):**
   - The **Peak Trading Hours Heatmap** reads `HOUR(posting_time)` from invoices. Make sure **`System Settings → Time Zone`** matches your stores' local timezone (e.g., `Asia/Kabul`) on both local branch servers and cloud servers so rush hours don't appear shifted by several hours.
5. **Tag `Branch` on Direct / B2B `Sales Invoice`s:**
   - When billing wholesale or corporate customers directly via **`Sales Invoice`**, select the right **`Branch`** so Direct / B2B revenue aligns with the branch that fulfilled the order.
6. **Maintain Clean `Customer Group` and `Item Group` Masters:**
   - Categorize customers (`Retail`, `Wholesale`, `Walk-In`, etc.) and items into clean groups so the **`All Customer Groups`** filter and **`By Item Group`** table give meaningful breakdowns.

---

## 6. Quick Troubleshooting

| Symptom | Likely Cause & Fix |
|---|---|
| **Tab 4 Net Sales is slightly higher than Tab 1 (`Executive Overview`) Net Revenue today** | Normal during business hours! Tab 4 includes **live submitted `POS Invoice`s immediately**, while Tab 1 reads the **General Ledger** (which updates for POS sales once the cashier submits their `POS Closing Entry`). Once all shifts are closed, both tabs match. |
| **Heatmap shows sales peaking at 03:00 AM** | Check **`System Settings → Time Zone`** (or local POS server clock) — `posting_time` is being recorded in UTC instead of local store time. |
| **All sales show under one user (`Administrator`) in Cashier Activity** | Multiple cashiers are sharing a single ERPNext login. Assign individual ERPNext User logins per cashier and link them in `POS Profile → Applicable for Users`. |
| **Cash collection in Payment Mode Mix looks too high** | Check **`Mode of Payment`** — if your Cash payment mode has `Type = General` instead of `Cash`, customer change returned (`base_change_amount`) won't be deducted from it. |
| **A POS counter appears under `Direct / No POS Profile`** | Invoices were created directly via `Sales Invoice` without selecting a POS Profile (expected for B2B), or `pos_profile` was blank. |

---

## 7. Technical Reference

- **API Method:** `jahan_kodak.api.ceo_dashboard.branch_sales_pos.get_branch_sales_and_pos`
- **Backend Source:** `apps/jahan_kodak/jahan_kodak/api/ceo_dashboard/branch_sales_pos.py`
- **Frontend Renderer:** `apps/jahan_kodak/jahan_kodak/jahan_kodak/page/ceo_command_center/ceo_command_center.js` (`load_branch_sales_pos`, `render_branch_sales_pos`)
- **Primary Database Tables Queried:**
  - `tabPOS Invoice` + `tabPOS Invoice Item` (POS Counter channel, `docstatus = 1`)
  - `tabSales Invoice` + `tabSales Invoice Item` (Direct / B2B channel, `docstatus = 1`, `is_opening != 'Yes'`, `is_consolidated = 0`)
  - `tabSales Invoice Payment` (Net collections by `Mode of Payment`, minus `base_change_amount` for Cash modes)
  - `tabPOS Profile`, `tabCustomer Group`, `tabItem`, `tabUser`
