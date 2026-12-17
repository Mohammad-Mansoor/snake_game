# Jahan Kodak — Business Dashboards Documentation

Welcome to the official user and administrator guide for the **Business Dashboards** suite (`/app/ceo-command-center`) in `jahan_kodak`.

Every metric, chart, table, and alert across all **6 dashboard tabs** is **100% schema-backed** directly from your live ERPNext and HRMS database records (General Ledger, Stock Bins, Stock Ledger, POS & Sales Invoices, Purchase Orders, and HRMS records). **No figures are estimated or guessed from text names.**

---

## Dashboard Directory

| # | Dashboard Tab | Direct Route | Primary Audience | Documentation |
|---|---|---|---|---|
| 1 | **Executive Overview** | `/app/ceo-command-center/executive_overview` | CEO, Managing Director, General Manager | [01_Executive_Overview.md](./01_Executive_Overview.md) |
| 2 | **Profit, Loss & Expenses** | `/app/ceo-command-center/pnl_expenses` | CEO, CFO, Chief Accountant, Branch Managers | [02_Profit_Loss_and_Expenses.md](./02_Profit_Loss_and_Expenses.md) |
| 3 | **Inventory & Warehouses** | `/app/ceo-command-center/inventory_warehouses` | CEO, Inventory Manager, Warehouse Supervisors | [03_Inventory_and_Warehouses.md](./03_Inventory_and_Warehouses.md) |
| 4 | **Branch Sales & POS** | `/app/ceo-command-center/branch_sales_pos` | CEO, Sales Manager, Retail / POS Supervisors | [04_Branch_Sales_and_POS.md](./04_Branch_Sales_and_POS.md) |
| 5 | **Cash & Treasury** | `/app/ceo-command-center/cash_treasury` | CEO, CFO, Treasury / Finance Officer | [05_Cash_and_Treasury.md](./05_Cash_and_Treasury.md) |
| 6 | **Procurement & Workforce** | `/app/ceo-command-center/procurement_workforce` | CEO, Procurement Officer, HR / Admin Manager | [06_Procurement_and_Workforce.md](./06_Procurement_and_Workforce.md) |

---

## How to Open the Dashboards

1. **From the Desk Left Sidebar:** Look for the expandable **`Dashboards`** menu in the left navigation bar. Clicking it reveals only the specific dashboard tabs you have permission to view. Users without dashboard permissions do not see this menu at all.
2. **Direct URL:** Navigate to `/app/ceo-command-center` (opens your first permitted tab) or directly to any tab URL listed in the table above.
3. **Top Header Shortcuts:**
   - **Financial Statements** — Opens the CPA-grade Branch Profit & Loss and Balance Sheet page (`/app/branch-financial-statements`) with Excel export.
   - **Print Brief** — Prints a clean executive view of the active tab.
   - **Refresh** — Reloads live data from ERPNext immediately.
   - **Tab Permissions** *(System Manager / Administrator only)* — Opens `CEO Dashboard Access` to configure which roles or users can see which tabs.

---

## Shared Global Filter Bar (Applies to All 6 Tabs)

The filter bar at the top of the page stays synchronized as you switch between tabs:

| Control | What It Does |
|---|---|
| **Entity (`Company`)** | Switches the active ERPNext Company. All financial numbers display in that Company's `default_currency` (for example, `AFN`), except native foreign-currency treasury balances in Tab 5. |
| **Date Presets** | Quick ranges: **`Today`**, **`7D`** (last 7 days including today), **`MTD`** (Month-to-Date, default), **`Last Mo`** (full previous calendar month), **`QTD`** (Quarter-to-Date), **`YTD`** (from the active ERPNext `Fiscal Year` start date to today). |
| **Custom Dates (`From → To`)** | Pick any exact start and end date. Selecting a custom date automatically overrides the preset button. |
| **Comparison Mode** | Controls the percentage change (`▲ / ▼`) badges across comparison-enabled KPI cards:<br>• **`vs. Previous Period`**: Compares against the immediately preceding date range of the exact same number of days (e.g., if you pick 15 days, it compares against the 15 days right before it).<br>• **`vs. Last Year (YoY)`**: Compares against the exact same calendar dates one year earlier. |
| **Branch Scope Pills** | Click **`All Branches`** to see the whole company, or click one or more individual **Branch** pills to filter every card, chart, and table to those branches. Clicking **`Unassigned Branch`** *(visible to unrestricted HQ users)* isolates transactions posted without a Branch selected. |

> **Tip — Accounting Number Format:** Across all dashboards, negative numbers (losses, overdrafts, or negative balances) are shown in accounting parentheses and red text—for example, `(125,000.00)` means `-125,000.00`. Hover your mouse over any shortened KPI figure (like `1.45M`) to see the exact full number to 2 decimal places.

---

## One-Time Foundation Setup (Required for Accurate Data Across All Tabs)

Before diving into individual tab configurations, make sure these **two core setups** are completed once by your System Manager or Accountant:

### 1. Branch Accounting Dimension & Master Mapping

The dashboards group financial, sales, stock, cash, purchasing, and HR data using the ERPNext **`Branch`** DocType (not `jk_sync`'s technical `User.branch_id`).

1. **Create Branches:** Go to **`Branch`** list (`/app/branch`) and ensure every physical retail store, showroom, or office exists (e.g., `Kabul Main`, `Herat Branch`, `Mazar Branch`).
2. **Verify Accounting Dimension (`Branch`):**
   - Go to **`Accounting Dimension`** → open **`Branch`**.
   - Ensure **`Disabled`** is **unchecked** and your Company is listed under **`Dimension Defaults`**.
   - Keep **`Automatically Post Balancing Accounting Entry`** checked with **`Offsetting Account`** set to **`Inter-Branch Clearing`** so inter-branch transfers stay balanced on Balance Sheets.
   - *(Optional later)* Once your staff consistently select Branch on vouchers, you may enable **`Mandatory for P&L`** / **`Mandatory for Balance Sheet`** to prevent future `Unassigned Branch` entries.
3. **Link Warehouses to Branches:**
   - Open every leaf **`Warehouse`** (`/app/warehouse`) and set its **`Branch`** field (`Warehouse.branch`).
4. **Link POS Profiles to Branches & Warehouses:**
   - Open every active **`POS Profile`** (`/app/pos-profile`) and verify both **`Branch`** (`POS Profile.branch`) and **`Warehouse`** (`POS Profile.warehouse`) are filled in.
5. **Tag Dedicated Branch Accounts (Optional):**
   - For branch-specific Cash or Bank accounts, you may optionally tag **`Account → Branch`** (`Account.custom_branch`). Leave it blank for company-wide shared accounts.
6. **Clean Historical `Unassigned Branch` Records:**
   - Any historical transaction posted before `Branch` was tagged automatically appears under **`Unassigned Branch`** so company-wide totals remain 100% accurate and reconciled.

---

### 2. Configuring User Access (3-Layer Security Model)

By default, **only `Administrator` and `System Manager`** can see the `Dashboards` sidebar menu and open all 6 tabs. To grant specific tabs to other staff (for example, giving the **Accountant** only *Profit, Loss & Expenses* + *Cash & Treasury*, or giving the **Procurement Officer** only *Procurement & Workforce* + *Inventory & Warehouses*), follow these **3 layers**:

#### Layer 1 — Grant Page Access (Who can open `/app/ceo-command-center`)
1. Open **`Role Permission for Page and Report`** (`/app/permission-manager` or search **`Role Permission for Page and Report`** in Awesome Bar).
2. Set **`Set Role For`** = `Page`, and **`Page`** = `ceo-command-center`.
3. Add the ERPNext Role(s) that should be allowed to open the Dashboards page (e.g., `Accounts Manager`, `Purchase Manager`, `Stock Manager`, `HR Manager`, or a custom role like `CEO`).
4. Click **Update**.

#### Layer 2 — Assign Specific Tabs (`CEO Dashboard Access`)
1. Search for **`CEO Dashboard Access`** in the Awesome Bar (or click the **Tab Permissions** button in the dashboard header as a System Manager).
2. In the **Tab Permissions** child table, add rows defining who gets which tab:
   - **`Enabled`**: Checked (`✓`).
   - **`Assign By`**: Choose `Role` (recommended) or `User` (for individual overrides).
   - **`Role` / `User`**: Pick the Role or specific User email.
   - **`Tab`**: Pick a single tab name (`Executive Overview`, `Profit, Loss & Expenses`, `Inventory & Warehouses`, `Branch Sales & POS`, `Cash & Treasury`, `Procurement & Workforce`) or **`All Tabs`** (e.g., for the CEO).
3. Click **Save**. The user's left sidebar **`Dashboards`** menu updates automatically on their next page reload (the boot cache clears automatically on save).

> **Important:** `Administrator` and `System Manager` always have access to all 6 tabs automatically. For all other users, **both Layer 1 AND Layer 2 must be granted**—passing Layer 1 without any enabled tab in Layer 2 will block access.

#### Layer 3 — Restrict a User to Specific Branch(es) (Optional)
If a Branch Manager should only see their own branch's numbers (and never see other branches or `Unassigned Branch`):
1. Open **`User Permission`** (`/app/user-permission`) → click **Add User Permission**.
2. Set **`User`** = the manager's email.
3. Set **`Allow`** = `Branch`.
4. Set **`For Value`** = their Branch name (add multiple rows if they oversee 2+ branches).
5. Save. Every single card, chart, table, watchlist alert, and dropdown across all 6 tabs will automatically lock to their permitted Branch(es).

> **Note on `jk_sync` Safety:** Branch dashboard isolation strictly uses standard ERPNext **`User Permission (Allow = Branch)`**. It **never reads or alters** `User.branch_id`, which is exclusively reserved for `jk_sync` local-to-cloud POS synchronization.

---

## Technical Reference (Shared Architecture)

| Component | File Path (`apps/jahan_kodak/jahan_kodak/...`) |
|---|---|
| **Page Controller & UI** | `jahan_kodak/page/ceo_command_center/ceo_command_center.js` & `.css` |
| **Desk Sidebar Menu** | `public/js/ceo_sidebar_link.js` (powered by `extend_bootinfo` in `hooks.py`) |
| **Shared Filters & Date/Delta Helpers** | `api/ceo_dashboard/common.py` (`get_command_center_context`, `resolve_date_range`, `resolve_comparison_range`, `compute_delta`) |
| **3-Layer Permissions & Sidebar Boot** | `api/ceo_dashboard/permissions.py` (`TAB_DEFINITIONS`, `has_ceo_page_access`, `get_allowed_tabs`, `assert_tab_access`, `get_sidebar_access_info`) |
| **Tab Permission DocTypes** | `jahan_kodak/doctype/ceo_dashboard_access/` & `ceo_dashboard_tab_permission/` |
| **Branch Scope & Accounting Setup** | `branch_accounting/permissions.py` & `branch_accounting/setup.py` |
| **Bundled Charting Engine** | `public/js/vendor/echarts.min.js` (Apache ECharts, bundled locally—works 100% offline) |
