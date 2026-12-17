# POS Exchange Manual UAT Guide

This step-by-step guide walks you through executing a manual Point of Sale Exchange from start to finish.

## Phase 1: Prerequisites (Create a Sale)
Before you can perform an exchange, you need a completed POS Invoice to act as the original receipt.
1. Open the standard **Point of Sale** interface.
2. Select a customer (or Walk-in) and add a few items to the cart.
3. Click **Pay**, select your payment method (e.g., Cash), and click **Submit**.
4. Take note of the **Receipt Number** (e.g., `ACC-PSINV-2026-00001`). 
5. Close the receipt view to return to the empty POS cart.

---

## Phase 2: Initiating the Exchange
The Exchange workflow is injected directly into the standard POS interface for rapid cashier access.
1. Look at the top right of the POS interface, next to the standard page actions.
2. You will see an orange-bordered input field that says: `📷 Scan / Type Receipt # for Return...`
3. Scan the barcode of the receipt, or manually type the Receipt Number from Phase 1.
4. Click the orange **Return ↵** button.

---

## Phase 3: The Exchange Interface
A dedicated, full-screen **POS EXCHANGE** overlay will open, locking the background UI.

### Step A: Returning Items
1. On the left side under **Return Items**, you will see a list of all items from the original receipt.
2. The system displays the *Original Qty*, what has been *Already Returned*, and what is *Remaining*.
3. In the **Return Qty** column, type the quantity the customer is returning (e.g., `1`).

### Step B: Adding Replacements
1. Directly below in the **Replacement Items** section, locate the search bar: `📷 Scan barcode or search item...`
2. Scan the barcode of the new item the customer wants, or type its name to select it from the dropdown.
3. Adjust the quantity of the replacement item in the table below.

### Step C: Settlement
1. Look at the **Exchange Summary** on the right side.
2. The system automatically calculates the difference in real-time.
3. Depending on the totals, the summary will dynamically display:
   - **NO PAYMENT REQUIRED** (Exact Exchange)
   - **CUSTOMER PAYS** (Replacement is more expensive)
   - **CUSTOMER REFUND** (Return is more expensive)
4. If a payment or refund is required, a dropdown will appear asking you to select the **Payment Method** (e.g., Cash or Card).

---

## Phase 4: Submission & Receipt
1. Review the totals to ensure everything is correct.
2. Click the large blue **EXCHANGE & SUBMIT** button.
3. The system will securely process the atomic exchange.
4. Upon success, a green success screen will appear.
5. Click **PRINT RECEIPT** to view and print the 80mm thermal POS Exchange Receipt.
6. Click **NEW EXCHANGE / CLOSE** to return to the standard POS screen and serve the next customer.
