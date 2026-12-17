# ERPNext v15 Offline POS — Execution Implementation Plan

This is the exact step-by-step roadmap for creating the `jk_sync` Frappe application. 
Please review every step. Once you confirm, we will begin executing Phase 1.

---

## Phase 1 — Application Initialization & Core Schema
*Goal: Bootstrap the new application and create the required database tables.*

1. **Initialize App**: Run `bench new-app jk_sync` to create the application structure.
2. **Install App**: Run `bench --site development.localhost install-app jk_sync` (and similarly for production).
3. **DocType: Branch Sync Config**
   - Fields: `branch_id` (Data, Unique), `api_key` (Data), `api_secret` (Password), `cloud_url` (Data), `is_cloud` (Check).
   - Purpose: Stores the HMAC credentials and identifies if the server is the Cloud or a Branch.
4. **DocType: Branch Sync Outbox** (Branch-side)
   - Fields: `event_id` (Data, Primary Key), `event_type` (Select), `payload` (JSON), `status` (Select: PENDING, PROCESSING, SUCCESS, RETRYABLE_FAILED, PERMANENT_FAILED), `locked_by` (Data), `claim_token` (Data), `locked_at` (Datetime), `error_log` (Text).
5. **DocType: Branch Sync Inbox** (Cloud-side)
   - Fields: `event_id` (Data, Primary Key), `payload_hash` (Data), `branch_id` (Data), `status` (Select: PROCESSED, FAILED).
6. **DocType: Customer Merge Log** (Cloud-side)
   - Fields: `old_customer_uuid` (Data, Unique), `new_customer_uuid` (Data), `merged_at` (Datetime).

---

## Phase 2 — Identity & Distributed Constraints
*Goal: Establish safe identity tracking across the distributed systems.*

1. **Custom Field: Customer Sync ID**
   - Add `customer_sync_id` (Data, Unique) to the standard `Customer` DocType.
2. **Custom Field: User Branch Mapping**
   - Add `branch_id` (Link -> Branch Sync Config) to the `User` DocType to strictly bind cashiers to a specific branch.
3. **Naming Series Configuration**
   - Enforce branch-scoped document naming (e.g., `BR01-POS-.#####`) for `POS Invoice`, `POS Return`, and `POS Closing Entry` to mathematically prevent distributed Primary Key collisions.
4. **Customer Merge Hook**
   - Inject an `after_rename` hook in `hooks.py` for the `Customer` DocType.
   - When the Cloud merges Customer A into Customer B, this hook automatically inserts a record into the `Customer Merge Log`.

---

## Phase 3 — Outbox & Background Leasing (Branch Side)
*Goal: Implement the background workers that transmit data.*

1. **Create `jk_sync/sync/outbox.py`**
   - Implement the atomic leasing SQL query: `UPDATE Branch_Sync_Outbox SET status='PROCESSING', locked_by=..., claim_token=...`
   - Implement the explicit retrieval SQL query: `SELECT * FROM Branch_Sync_Outbox WHERE claim_token=...`
2. **Implement HTTP Transmission**
   - Write the `requests.post` logic that generates the HMAC signature (`X-Branch-ID`, `X-Timestamp`, `X-Signature`) and transmits the JSON payload.
3. **Scheduler Integration**
   - Add a background worker in `hooks.py` (`scheduler_events: {"cron": {"* * * * *": "jk_sync.sync.outbox.process_outbox"}}`) to run the sync every minute.

---

## Phase 4 — Cloud Receiver & Security (Cloud Side)
*Goal: Securely accept incoming events and enforce idempotency.*

1. **Create API Endpoint**
   - Implement `@frappe.whitelist(allow_guest=True)` inside `jk_sync/api/receiver.py`.
2. **HMAC Authentication**
   - Validate `X-Signature`. Reject if invalid.
   - Validate `X-Timestamp` (must be within 5 minutes of Cloud UTC).
3. **Identity Verification**
   - Assert `User.branch_id == X-Branch-ID` for the `payload.owner`.
   - Execute `frappe.set_user(payload.owner)`.
4. **Inbox Idempotency**
   - Check if `event_id` exists in `Branch Sync Inbox`.
   - If exists and `payload_hash` matches -> Return `DUPLICATE_ACK`.
   - If exists and `payload_hash` differs -> Reject instantly.

---

## Phase 5 — Transaction Handlers
*Goal: Recreate the business documents on the Cloud safely.*

1. **Implement `jk_sync/handlers/pos_invoice.py`**
   - Handle dependencies (Customer, Items). 
   - Apply canonical Customer Mapping (query `Customer Merge Log` if `DoesNotExistError` occurs).
   - Use `frappe.db.savepoint()` for batch integrity.
   - Execute `doc.insert(set_name=True)`. Catch `DuplicateEntryError`.
2. **Implement `jk_sync/handlers/pos_exchange.py`**
   - Handle composite returns and new sales in one atomic step, just like the local branch does.
3. **Implement `jk_sync/handlers/pos_closing.py`**
   - Accept POS Closing Entry. Let Frappe natively generate the consolidated `Sales Invoice`, `GL Entries`, and `Stock Ledger Entries`.

---

## Phase 6 — Master Data Synchronization
*Goal: Keep the branch updated with Cloud changes.*

1. **Create `jk_sync/sync/master_data.py`**
   - Implement a polling worker on the Branch that requests updated Items, Prices, Customers, and Users from the Cloud.
2. **Offline Customer Merge Logic**
   - When the branch polls and receives new `Customer Merge Log` entries from the Cloud, it natively executes `frappe.rename_doc(merge=True)` locally to keep historical references mathematically synchronized with the Cloud.

---

## Phase 7 — Dead Letter UI & Monitoring
*Goal: Provide visibility to System Administrators.*

1. **Workspace / Dashboards**
   - Create a basic Frappe Workspace for `jk_sync`.
2. **Retry Controls**
   - Add a button "Replay Event" on the `Branch Sync Outbox` form to allow manual override for events stuck in `PERMANENT_FAILED`.

---

## Next Steps

**If you confirm this step-by-step roadmap, I will immediately begin executing Phase 1 (Initializing the App and Schema).**
