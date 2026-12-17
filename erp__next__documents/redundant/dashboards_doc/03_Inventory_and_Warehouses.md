# Tab 3 — Inventory & Warehouses

**Route:** `/app/ceo-command-center/inventory_warehouses`  
**Tab Key:** `inventory_warehouses`  
**Best For:** CEO, Inventory Manager, Warehouse Supervisors, Supply Chain & Merchandising Team.

---

## 1. Purpose of This Dashboard

The **Inventory & Warehouses** dashboard provides complete visibility into **where your inventory capital sits**, **how much stock is genuinely available to sell**, **which items move fast vs. sit idle**, and **which warehouse bins require urgent replenishment or reconciliation**.

> **Important Design Principle (100% Schema-Backed):**  
> This dashboard **never guesses** what a warehouse is used for based on its name. Every grouping uses real ERPNext fields: `Warehouse.branch`, `Warehouse.parent_warehouse`, `Warehouse.warehouse_type`, and active `POS Profile.warehouse` links.

> **Live Stock vs. Selected Date Range:**  
> - **Stock Quantities, Valuation, Aging & Health Exceptions** are **live right now** (`tabBin` as of today).  
> - **Valuation Change Sparkline, Fast-Moving Items, and Slow-Moving Turnover** use the **selected global Date Range** (`From → To`).

---

## 2. Tab-Specific Controls (Sub-Filter Bar)

| Control | What It Does |
|---|---|
| **All Parent Warehouses (`Warehouse Group`)** | Filters down to leaf warehouses nested under any real ERPNext Group Warehouse (`Warehouse.is_group = 1`) using tree bounds (`lft..rgt`). |
| **All Warehouse Types** | Filters by the real ERPNext **`Warehouse Type`** field (`Warehouse.warehouse_type`, plus `Unspecified` for warehouses where Warehouse Type is blank). |
| **All Item Groups** | Filters bins, charts, movers, and exceptions by real **`Item Group`** hierarchy (`lft..rgt`). |
| **POS Link (`All` / `POS-Linked` / `Non-POS`)** | Filters strictly by whether a warehouse is assigned in any active (non-disabled) **`POS Profile.warehouse`**.<br>• **`POS-Linked`**: Retail counter warehouses actively tied to a POS Profile.<br>• **`Non-POS`**: Backroom storage, central hubs, transit, or labeling warehouses not directly tied to a POS Profile. |

---

## 3. Hero KPI Cards (4 Cards)

### Card 1: Total Stock Valuation
- **What it shows:** Total live monetary value of inventory across all filtered leaf warehouses (`SUM(Bin.stock_value)`).
- **Delta badge & Sparkline:** Reconstructs stock valuation change across the selected date range strictly from `Stock Ledger Entry.stock_value_difference` (so you see whether inventory capital grew or shrank during the period).
- **Footer:**
  - **Stocked SKUs:** Number of distinct items with `actual_qty > 0`.
  - **Warehouses:** `Active Warehouses / Total Filtered Warehouses` (active = holding non-zero qty, value, or ordered qty).

### Card 2: Available Stock Units
- **What it shows:** Total unreserved stock units ready for sale or transfer.
- **How it is calculated:**  
  `Available Qty = SUM(Bin.actual_qty - Bin.reserved_qty)`.
- **Header pill (`% Free`):** `(Available Qty / Actual On-Hand Qty) × 100%`.
- **Footer:**
  - **On Hand:** `SUM(Bin.actual_qty)` · **Res:** `SUM(Bin.reserved_qty)` (locked by submitted Sales Orders).
  - **On Order:** `SUM(Bin.ordered_qty)` (incoming quantity from open Purchase Orders).

### Card 3: Idle Capital (90+ Days)
- **What it shows:** Total stock valuation tied up in warehouse bins that have had **zero stock movements for more than 90 days**.
- **How it is calculated:** For every stocked positive bin (`actual_qty > 0`), checks `MAX(Stock Ledger Entry.posting_date)` for that `(item_code, warehouse)`. If `(Today - Last Movement Date) >= 91 days`, its `stock_value` is summed here.
- **Header pill (`% of Stock`):** Share of total inventory value locked in 90+ day idle bins (turns **Red** at `>= 25%`, **Green** at `0%`).
- **Footer:** **Idle Units** and **Affected SKUs**.

### Card 4: Stock Health Exceptions
- **What it shows:** Total count of warehouse bins requiring immediate attention: **`Negative Stock Bins + Below Reorder Bins`**.
- **Header pill:** Green **`All Clear`** when `0`; Red **`Review Needed`** if any negative stock exists.
- **Footer:** Split count of **Negative** bins and **Below Reorder** bins.

---

## 4. Charts & Tables

### Chart 1: Warehouse Stock Distribution
- **What it shows:** Horizontal bar chart of the **Top 12 active leaf warehouses**.
- **Toggle:** Switch between **`Valuation`** (Company Currency) and **`Available Qty`** (Units).
- **Click Action:** Click any warehouse bar to open ERPNext's **`Stock Balance`** report pre-filtered to that warehouse.

### Chart 2: Stock Composition & Aging
- **What it shows:** Donut / breakdown chart with **4 instant dimension toggles**:
  1. **`Item Group`** — Top 7 item categories + `Other` by live stock value.
  2. **`Aging`** — Live stock value across 4 movement-age buckets: **`0–30 Days`**, **`31–60 Days`**, **`61–90 Days`**, **`90+ Days`** (calculated from last non-cancelled `Stock Ledger Entry` date per bin).
  3. **`Group Wh.`** — Breakdown by ERPNext `Parent Warehouse` group.
  4. **`Wh. Type`** — Breakdown by ERPNext `Warehouse Type` (or `Unspecified`).

### Table 1: Warehouse-Wise Available Stock & Valuation
Full ledger of every authorized leaf warehouse. Includes a live **`Filter warehouses...`** search input and sort pills (**`Value`**, **`Avail. Qty`**, **`SKUs`**). **Click any row** to open the **`Stock Balance`** report for that warehouse.
- Displays: Rank, Warehouse Name & Parent Group, Branch, Warehouse Type & linked POS Profile tag, Stocked SKUs, On Hand, Reserved, Available Qty, On Order, and Stock Value (`% share`).

### Table 2: Fast-Moving Stock Items (Top Sellers)
Shows the **Top 15 best-selling stock items** in the selected date range (using **non-double-counted** submitted `Sales Invoice Item` + unconsolidated `POS Invoice Item` rows).
- **Key Metric — `Days of Cover`:**  
  `Avg Daily Sales = Period Net Qty Sold / Days in Selected Period`  
  `Days of Cover = Available Qty / Avg Daily Sales`  
  - Tells you how many days your current stock will last at the current sales speed (e.g., `4.5d` = urgent restock needed!).
- **Click Action:** Click any item row to open the **`Stock Ledger`** report for that item.

### Table 3: Slow-Moving & Idle Stock
Shows the **Top 15 stocked items** (`is_stock_item = 1`, `actual_qty > 0`) tying up the highest capital with either:
- **Zero sales** in the selected date range, **OR**
- **Slow turnover** (`Period Qty Sold / On-Hand Qty < 25%`).
- Sorted to put **Zero-Sales highest-value capital traps** right at the top, along with **`Days Idle`** since last stock movement and warehouse count.
- **Click Action:** Click any item row to open the **`Stock Ledger`** report.

### Table 4: Stock Health Watchlist
Lists up to 100 individual `(Item, Warehouse)` exceptions, filterable by **`All Exceptions`**, **`Negative Stock`**, or **`Below Reorder`**. **Click any row** to open the **`Stock Ledger`** report pre-filtered to that exact Item and Warehouse.
- **Negative Stock (`Critical`):** Bins where `actual_qty < 0` (breaks FIFO/moving-average valuation accuracy and indicates unrecorded stock receipts or wrong warehouse sales).
- **Below Reorder (`Attention`):** Active stock items where `Bin.projected_qty < Item Reorder.warehouse_reorder_level` (displays configured Reorder Level and suggested Reorder Qty).

---

## 5. What Must Be Configured in ERPNext for Accurate Data

1. **Assign `Branch` to Every Leaf Warehouse (`Warehouse`):**
   - Open every leaf **`Warehouse`** (`is_group = 0`) and set **`Branch`** (`Warehouse.branch`). Without this, branch-filtered dashboards and branch managers will not see that warehouse's stock.
2. **Configure `Warehouse Type` & Parent Warehouse Groups (`Warehouse` / `Warehouse Type`):**
   - Create meaningful **`Warehouse Type`** records (e.g., `Retail Store`, `Central Hub`, `Labeling / QC`, `Transit`, `Damaged / Quarantine`) and assign them to each warehouse.
   - Group warehouses cleanly under **`Parent Warehouse`** groups (e.g., by region or function). This powers the **`All Warehouse Types`**, **`All Parent Warehouses`**, **`Wh. Type`**, and **`Group Wh.`** filters and charts with 100% accuracy.
3. **Link Retail Warehouses in `POS Profile`:**
   - Ensure each active **`POS Profile`** has the correct **`Warehouse`** set. This automatically drives the **`POS-Linked`** vs **`Non-POS`** filter without hardcoding warehouse names.
4. **Configure `Item Reorder` Rules (`Item` → Inventory → Auto Re-order):**
   - If the Stock Health Watchlist shows *"No ERPNext Item Reorder rules are currently configured"*, open your key `Item` records and fill in the **Auto Re-order** table:
     - `Check in (group)` / **`Warehouse`** = target leaf warehouse
     - **`Re-order Level`** (`warehouse_reorder_level > 0`)
     - **`Re-order Qty`** (`warehouse_reorder_qty`)
     - **`Material Request Type`** (`Purchase` or `Material Transfer`)
5. **Maintain Accurate `Item Group` & `Maintain Stock` (`Item`):**
   - Ensure physical products have **`Maintain Stock` (`is_stock_item`)** checked and are placed in proper **`Item Group`** categories (not all dumped into `All Item Groups`).
6. **Keep Stock Receipts Up to Date (Prevent Negative Stock):**
   - Always post **Purchase Receipts** / **Stock Entries** *before* selling items from a warehouse, and keep **`Stock Settings → Allow Negative Stock`** unchecked unless temporarily necessary.

---

## 6. Quick Troubleshooting

| Symptom | Likely Cause & Fix |
|---|---|
| **Warehouse appears under `Unassigned Branch`** | Open that `Warehouse` record and set its **`Branch`** field. |
| **`Wh. Type` chart shows 100% `Unspecified`** | None of your leaf warehouses have **`Warehouse Type`** filled in. Create `Warehouse Type` records and tag each warehouse. |
| **`Below Reorder` always shows `0`** | No `Item Reorder` rows exist with `warehouse_reorder_level > 0` for the selected warehouses. Configure them inside each `Item` form. |
| **`POS-Linked` filter returns no warehouses** | Active (non-disabled) `POS Profile` records do not have their `Warehouse` field set, or they are disabled. |
| **Fast-Moving `Days of Cover` is blank (`—`)** | The item had sales returns offsetting sales (`qty_sold <= 0`) or zero positive velocity in the chosen date range. |

---

## 7. Technical Reference

- **API Method:** `jahan_kodak.api.ceo_dashboard.inventory_warehouses.get_inventory_and_warehouses`
- **Backend Source:** `apps/jahan_kodak/jahan_kodak/api/ceo_dashboard/inventory_warehouses.py`
- **Frontend Renderer:** `apps/jahan_kodak/jahan_kodak/jahan_kodak/page/ceo_command_center/ceo_command_center.js` (`load_inventory_warehouses`, `render_inventory_warehouses`)
- **Primary Database Tables Queried:**
  - `tabBin` + `tabWarehouse` + `tabItem` + `tabItem Group` (Live qty, reserved, ordered, valuation)
  - `tabPOS Profile` (`warehouse`, `disabled` — POS-Linked schema scope)
  - `tabStock Ledger Entry` (`MAX(posting_date)` for aging; `stock_value_difference` for valuation sparkline)
  - `tabSales Invoice Item` + `tabSales Invoice` UNION ALL unconsolidated `tabPOS Invoice Item` + `tabPOS Invoice` (Non-double-counted item velocity)
  - `tabItem Reorder` (Reorder threshold exceptions)
