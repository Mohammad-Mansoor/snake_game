# Tab 6 — Procurement & Workforce

**Route:** `/app/ceo-command-center/procurement_workforce`  
**Tab Key:** `procurement_workforce`  
**Best For:** CEO, Procurement Officer, Logistics/Cargo Coordinator, HR Manager, Operations Manager (supplier spend, incoming cargo shipments, branch stock requests, active headcount, attendance, payroll, and employee expense claims).

---

## 1. Purpose of This Dashboard

The **Procurement & Workforce** dashboard combines the two operational engines behind your stores—**supply chain / incoming goods** and **people / payroll**—with an instant **View Switcher** so a Procurement Officer can focus strictly on purchasing while an HR Manager can focus strictly on staff & payroll, and the CEO sees both together.

---

## 2. Tab-Specific Controls (Sub-Filter Bar)

| Control | What It Does |
|---|---|
| **View (`All Operations` / `Procurement` / `Workforce & HR`)** | Instantly shows both sections or focuses the screen strictly on **Procurement** panels or **Workforce & HR** panels (without needing a page reload). |
| **All Supplier Groups** | Filters Purchase Spend, PO Commitments, Top Suppliers, and Open POs by real **`Supplier Group`** hierarchy (`lft..rgt`). |
| **All Departments** | Filters Active Headcount, Attendance, Payroll, and Expense Claims by real HRMS **`Department`** hierarchy (`lft..rgt`). |
| **`Sync Outbox` Status Pill** *(Administrator & System Manager only)* | Read-only live health indicator querying `tabBranch Sync Outbox` from `jk_sync`:<br>• **Green (`Healthy`)**: `0` failed and `0` pending outbox rows.<br>• **Amber (`N Pending`)**: Pending/queued/retrying sync events waiting to dispatch.<br>• **Red (`N Failed · M Pending`)**: Failed/dead-letter sync events needing admin check. *(Strictly read-only; makes zero writes to `jk_sync`.)* |

---

## 3. Hero KPI Cards (4 Cards)

### Card 1: Purchase Spend (Period)
- **What it shows:** Total net purchase invoicing (`SUM(Purchase Invoice.base_net_total)`) posted during `[From Date, To Date]` (submitted, non-opening `Purchase Invoice`s).
- **Delta badge & Sparkline:** Period-over-period % change + up to 14-point spend sparkline. (Decrease shows green; increase shows neutral slate since higher purchasing may simply mean seasonal restocking.)
- **Footer:** Count of non-return **Purchase Bills** and distinct active **Suppliers** billed.

### Card 2: Open PO / Incoming Value
- **What it shows:** Live total unreceived monetary value across all currently open submitted `Purchase Order`s (`status NOT IN ('Completed', 'Closed', 'Cancelled')`).
- **How it is calculated:**  
  `Pending Receipt Value = SUM(base_grand_total × (100 - per_received) / 100)`.
- **Header pill:** Red **`N Delayed`** if any open PO is past its Expected Arrival / Schedule Date (`< Today` with `< 99.9%` received); otherwise Green **`On Track`**.
- **Footer:**
  - **Open POs:** Total open orders + count of orders carrying **`cargo`** tracking details.
  - **Open MRs:** Count of pending submitted `Material Request`s.

### Card 3: Active Workforce
- **What it shows:** Total count of **`Employee`** records where `status = 'Active'` in the selected Company, Branch(es), and Department.
- **Header pill (`% Attend.` / `No Logs`):** Weighted attendance rate across submitted HRMS **`Attendance`** records in the selected date range:
  - `Present` / `Work From Home` = `1.0`
  - `Half Day` = `0.5`
  - `Absent` / `On Leave` = `0.0`
  - Color: Green `>= 90%`, Neutral `75–89.9%`, Red `< 75%`.
- **Footer:** Count of active **Branches** and **Departments** having active employees.

### Card 4: Period Net Payroll
- **What it shows:** Total **`SUM(Salary Slip.net_pay)`** from submitted (`docstatus = 1`) HRMS `Salary Slip`s whose `posting_date` falls inside `[From Date, To Date]`.
- **Delta badge:** Period-over-period % change vs. comparison period Net Payroll.
- **Footer:** Total **Gross Pay** (`SUM(gross_pay)`) and count of **Pending Claims** (draft or pending-approval `Expense Claim`s).

---

## 4. Procurement Charts & Tables

### Chart 1: Procurement Spend vs. PO Commitments
- **What it shows:** Auto-scaled (**Daily / Weekly / Monthly**) grouped bar chart comparing **Invoiced Spend** (`Purchase Invoice` posted by `posting_date`, navy) against **PO Commitments** (new submitted `Purchase Order`s raised by `transaction_date`, teal).
- **Why it matters:** Shows upcoming cash/inventory commitments *before* supplier invoices even arrive.

### Chart 2: Top Suppliers by Spend
- **What it shows:** Horizontal ranked bar chart of your **Top 8 Suppliers** (plus `Other Suppliers`) by net `Purchase Invoice` spend in the period.
- **Click Action:** Click any supplier bar to open ERPNext's **`Purchase Invoice`** list filtered to that Supplier.

### Table 1: Open Purchase Orders & Incoming Cargo Shipments
Live tracker of up to 100 open Purchase Orders sorted by earliest arrival date first. Includes **`Search PO, supplier, cargo...`** box and filter pills (**`All Open`**, **`Delayed`**, **`Cargo Tracked`**). **Click any row** to open the `Purchase Order` form directly.

| Column | What It Shows & Means |
|---|---|
| **`Purchase Order`** | PO number, transaction date, and ERPNext workflow status (`To Receive and Bill`, `To Receive`, etc.). |
| **`Supplier / Branch`** | Supplier name and assigned `Branch`. |
| **`Cargo & Tracking`** | Displays Jahan Kodak's custom **`Cargo Company`** (`cargo_company`) and **`Cargo Tracking Number`** (`cargo_tracking_number`) if entered. |
| **`Expected Arrival`** | Target date (`expected_arrival_date` if filled, otherwise `schedule_date`, otherwise `transaction_date`) + live status pill:<br>• **Red (`Delayed Nd`)** — Past target date and `< 99.9%` received.<br>• **Amber (`Due in Nd`)** — Arriving within `0–5` days.<br>• **Green (`On Track`)** — More than 5 days away. |
| **`Received`** | Visual progress bar showing `per_received %`. |
| **`Billed`** | `per_billed %`. |
| **`Pending Value`** | Remaining unreceived value + full order total underneath. |

### Table 2: Pending Material & Branch Transfer Requests
Live queue of up to 60 submitted `Material Request`s awaiting fulfillment (`status NOT IN ('Stopped', 'Cancelled', 'Transferred', 'Issued', 'Received', 'Manufactured')`). Filterable by **`All`**, **`Transfers`** (`Material Transfer`), or **`Purchases`** (`Purchase`). **Click any row** to open the `Material Request` form.
- Displays Request #, Type tag, Target Warehouse (`set_warehouse`) & Branch, Required By date (highlights **Red `Overdue Nd`** if past `schedule_date`), Progress bar (`per_received %` for Transfers/Issues; `per_ordered %` for Purchases), and Status.

---

## 5. Workforce & HR Charts & Tables

*(Gracefully shows clean empty-state messages if HRMS tables or Attendance/Payroll records are not yet populated.)*

### Chart 3: Workforce Headcount & Payroll Distribution
- **What it shows:** Dual-axis chart displaying **Active Headcount** (navy bars, left axis) alongside **Period Net Payroll** (emerald trend line, right axis).
- **Toggle Pills:** Switch instantly between **`By Branch`** and **`By Department`**.

### Chart 4: Attendance Status Breakdown
- **What it shows:** Donut chart of submitted HRMS **`Attendance`** records in `[From Date, To Date]`, color-coded by status (`Present`, `Work From Home`, `Half Day`, `On Leave`, `Absent`), with the overall weighted **Attendance %** displayed in the center.

### Table 3: Branch Workforce & Payroll Matrix
Summarizes every branch's HR footprint: **Branch**, **Active Staff**, **Attend. %**, **Gross Pay**, **Net Pay**, and approved period **Claims**. **Click any branch row** to filter the entire Command Center to that branch.

### Table 4: Employee Expense Claims
Lists up to 15 **Pending Approval** (`docstatus = 0` or `approval_status = 'Draft'`) and period-posted **`Expense Claim`** documents, sorted with pending approvals at the top. **Click any row** to open the `Expense Claim` form for review and approval.

---

## 6. What Must Be Configured in ERPNext & HRMS for Accurate Data

### A. Procurement & Cargo Setup
1. **Use Purchase Order Cargo Fields (`Purchase Order`):**
   - When creating or updating an import/inter-city **`Purchase Order`**, fill in Jahan Kodak's custom fields:
     - **`Cargo Company`** (`cargo_company`)
     - **`Cargo Tracking Number`** (`cargo_tracking_number`)
     - **`Expected Arrival Date`** (`expected_arrival_date`) — this overrides `Required By` (`schedule_date`) when determining whether a shipment is **Delayed** or **Due Soon**.
2. **Tag `Branch` on Procurement Vouchers:**
   - Select **`Branch`** on every **`Purchase Order`**, **`Purchase Invoice`**, and **`Material Request`** so branch-scoped procurement analytics and branch managers see the right incoming shipments and transfer requests.
3. **Close Completed / Cancelled Purchase Orders & Material Requests:**
   - If a vendor short-shipped the final few units and no more stock is coming, click **Status → Close** on the **`Purchase Order`** (or **Stop** on the **`Material Request`**). Otherwise, that old order will stay permanently in **Delayed Open POs** and inflate **Open PO / Incoming Value**.
4. **Categorize Suppliers (`Supplier → Supplier Group`):**
   - Assign every **`Supplier`** to an accurate **`Supplier Group`** (e.g., *International Imports*, *Local Wholesale*, *Logistics & Cargo*, *Utilities*) so the `All Supplier Groups` filter works cleanly.

### B. Workforce & HRMS Setup
5. **Maintain Active `Employee` Masters (`Employee`):**
   - Keep **`Status = Active`** strictly for current staff (mark departed staff as `Left` so headcount stays accurate).
   - Fill in both **`Branch`** (`Employee.branch`) and **`Department`** (`Employee.department`) on every active Employee! Note that **Attendance** is scoped to Branches by joining `Attendance.employee → Employee.branch`.
6. **Submit Daily `Attendance` Records (`Attendance`):**
   - Mark and **Submit** (`docstatus = 1`) daily Attendance (manually, via **Employee Attendance Tool**, or via **Auto Attendance / Shift Type** check-in logs). Draft attendance records are intentionally ignored.
7. **Submit Monthly `Salary Slip`s (`Payroll Entry` / `Salary Slip`):**
   - Ensure **`Branch`** and **`Department`** are populated on submitted `Salary Slip`s (`docstatus = 1`). Make sure your selected dashboard date range includes the `Salary Slip.posting_date` (e.g., select `MTD`, `Last Mo`, or `YTD`).
8. **Use `Expense Claim` for Staff Reimbursements (`Expense Claim`):**
   - Ensure `Branch` and `Department` are set on `Expense Claim`s. Draft / unapproved claims immediately surface in the **Pending Claims** KPI footer and top of the **Employee Expense Claims** table.

---

## 7. Quick Troubleshooting

| Symptom | Likely Cause & Fix |
|---|---|
| **`Active Workforce` shows `No Logs` badge and Attendance chart is empty** | No submitted (`docstatus = 1`) `Attendance` documents exist inside the selected date range. Verify Attendance records are **Submitted** (not left in Draft). |
| **`Period Net Payroll` shows `0` for `Today` or `7D`** | Payroll is typically posted once per month. Switch the date preset to **`MTD`**, **`Last Mo`**, or **`YTD`** so the `Salary Slip.posting_date` falls inside the selected range. |
| **Old Purchase Orders still appear as `Delayed`** | Those POs were partially received (`per_received < 100%`) and never closed. Open the PO and click **Status → Close** if no remaining delivery is expected. |
| **Cargo columns show `—` on Open Purchase Orders** | The PO doesn't have `Cargo Company` or `Cargo Tracking Number` filled in yet. Click the row to open the PO and update the cargo details. |
| **`Sync Outbox` pill is not visible to a Procurement Manager** | By design, the `Sync Outbox` status pill is visible **only to `Administrator` and `System Manager`** (checked via `is_ceo_admin()`). |

---

## 8. Technical Reference

- **API Method:** `jahan_kodak.api.ceo_dashboard.procurement_workforce.get_procurement_and_workforce`
- **Backend Source:** `apps/jahan_kodak/jahan_kodak/api/ceo_dashboard/procurement_workforce.py`
- **Frontend Renderer:** `apps/jahan_kodak/jahan_kodak/jahan_kodak/page/ceo_command_center/ceo_command_center.js` (`load_procurement_workforce`, `render_procurement_workforce`)
- **Primary Database Tables Queried:**
  - `tabPurchase Invoice` + `tabSupplier` + `tabSupplier Group` (Spend & Top Suppliers)
  - `tabPurchase Order` (including custom columns `cargo_company`, `cargo_tracking_number`, `expected_arrival_date`)
  - `tabMaterial Request` (Pending Purchases & Branch Transfers)
  - `tabEmployee`, `tabDepartment`, `tabAttendance`, `tabSalary Slip`, `tabExpense Claim` (HRMS Workforce metrics)
  - `tabBranch Sync Outbox` (Admin-only read-only `jk_sync` health indicator)
