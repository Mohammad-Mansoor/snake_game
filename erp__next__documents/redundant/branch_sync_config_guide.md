# `Branch Sync Config` Complete Field Guide (Cloud & Local Branch)

`Branch Sync Config` is a **Single DocType** (`tabSingles`) that controls how **this specific server** operates—whether it acts as the **Cloud Master** or a **Local Branch**, how it authenticates requests, how it batches and retains sync records, and how background workers and health monitoring are sized.

> [!NOTE]
> **Why some numeric fields may show `0` after migrating or restoring a backup:**
> When new Monitoring & Worker Topology fields are added to an existing site, MariaDB stores `0` for existing rows in `tabSingles`. In Python (`outbox.py`, `heartbeat.py`, `retention.py`, `deployment.py`), `0` automatically falls back to built-in defaults—listed in the tables below—**except** setting `heartbeat_timeout_seconds = 180` explicitly is strongly recommended so dashboard alerts (`dashboard_api.py`) and heartbeat logic (`heartbeat.py`) agree completely.

---

## 1. Node Identity & Credentials

| Field (`fieldname`) | Current / Type | How It Works in Code | Recommended Value |
| --- | --- | --- | --- |
| **Branch ID** (`branch_id`) | `Data` *(Required)* | Unique node identity. On a **Branch**, it prefixes all locally created POS documents (`autoname_with_branch` -> e.g. `BR01-ACC-PSINV-...`) and is sent in the `X-Branch-ID` HTTP header. Cloud authenticates it against **Cloud Branch Master**. | **Branch:** Exact branch code matching Cloud's `Cloud Branch Master` (e.g. `BR01` or `test_sync`).<br>**Cloud:** `CLOUD` |
| **API Key** (`api_key`) | `Data` | Branch API identifier checked by `check_sync_readiness()` on Branch nodes. On Cloud, each branch's authoritative key lives inside `Cloud Branch Master`. | **Branch:** Exact `API Key` copied from this branch's `Cloud Branch Master` row.<br>**Cloud:** Leave blank or `CLOUD`. |
| **API Secret** (`api_secret`) | `Password` | Encrypted shared secret used by `compute_outbox_signature()` to compute HMAC-SHA256 (`branch_id + timestamp + raw_body`) for Stage 1 Outbox batches, status feedback polls, master-data pulls, and stock delta ACKs. | **Branch:** Exact matching `API Secret` from `Cloud Branch Master` on Cloud.<br>**Cloud:** Leave blank. |
| **Cloud URL** (`cloud_url`) | `Data` | Base URL called by the **Branch** for `receive_sync_batch`, `get_branch_status_updates`, `get_master_updates`, and `ack_stock_delta`. Trailing slashes are trimmed automatically. | **Branch:** `https://cloud.jahankodak.com` (or `http://<cloud-ip>` in staging).<br>**Cloud:** Leave blank. |
| **Is Cloud Server** (`is_cloud`) | `Check` (`0`/`1`) | Master node role switch.<br>- `1` = **Cloud Master**: accepts `receive_sync_batch`, runs Stage 2/3 workers, emits status feed, serves `get_master_updates`.<br>- `0` = **Local Branch**: captures local POS events into `Branch Sync Outbox`, pushes batches to Cloud, polls status updates and master data. | **Branch:** **UNCHECKED (`0`)** *(Never enable on a branch!)*<br>**Cloud:** **CHECKED (`1`)** |
| **Last Master Data Sync** (`last_master_data_sync`) | `Datetime` *(Read-only)* | High-watermark timestamp sent to Cloud (`get_master_updates`) on every 60s poll (`poll_master_data`) so the branch only fetches master records modified since the last successful poll. | **System-managed** (do not edit manually). |

---

## 2. Sync v2 Settings

| Field (`fieldname`) | Default / Type | How It Works in Code | Recommended Value |
| --- | --- | --- | --- |
| **Enable Sync v2** (`sync_v2_enabled`) | `Check` (Default `0`) | Enables the production Outbox V2 pipeline (`receive_sync_batch`, Stage 2/3 processing, status feedback) and disables legacy v1 `receive_sync_event` (`410 V1_ENDPOINT_DEPRECATED`). Keep `0` only while staging before cutover. | **Branch:** **CHECKED (`1`)** in production.<br>**Cloud:** **CHECKED (`1`)** in production. |
| **Outbox Batch Size** (`batch_size`) | `Int` (Default `100`) | Maximum `Branch Sync Outbox` rows claimed per HTTP batch in `process_outbox()` (`outbox.py` clamps between `1` and `250`, defaulting to `100`). Smaller batches keep HTTP payloads compact; larger batches drain backlogs faster. | **Branch:** `100` (can raise to `150–200` on fast links for large backlogs).<br>**Cloud:** `100` (unused). |
| **Last Status Cursor** (`last_status_cursor`) | `Long Int` *(Read-only)* | Monotonic cursor persisted atomically on the **Branch** (`status_feed.py`) recording the highest Cloud `jk_sync_status_change.cursor_seq` applied to local `Branch Sync Outbox`. Prevents duplicate/regressing status updates. | **System-managed** *(Reset to `0` once when cloning a Cloud backup onto a brand-new Branch).* |
| **Inbox Payload Retention (Days)** (`inbox_payload_retention_days`) | `Int` (Default `45`) | Controls hourly `scheduled_retention_cleanup()` (`retention.py`): clears large JSON `payload` blobs on old terminal `PROCESSED` rows (`Branch Sync Inbox` on Cloud, `Branch Sync Outbox` on Branch) while keeping metadata rows intact. Minimum `1`, fallback default `45`. | **Branch & Cloud:** `45` |
| **Status Change Retention (Days)** (`status_change_retention_days`) | `Int` (Default `30`) | Used on **Cloud** by `prune_status_change_history()` to delete `jk_sync_status_change` feed entries older than N days and advance `min_retained_seq`. Branches offline longer than this window automatically trigger cursor-gap reconciliation. Minimum `1`, fallback default `30`. | **Cloud:** `30`<br>**Branch:** `30` (unused locally). |

---

## 3. Monitoring & Worker Topology

| Field (`fieldname`) | Fallback When `0` | How It Works in Code | Recommended Value |
| --- | --- | --- | --- |
| **Worker Heartbeat Interval (Seconds)** (`heartbeat_interval_seconds`) | `5` seconds (`min 1`) | Frequency at which active RQ workers update live heartbeats in Redis and MariaDB (`WorkerHeartbeatSession` in `heartbeat.py`). | **Branch & Cloud:** `5` |
| **Worker Offline Timeout (Seconds)** (`heartbeat_timeout_seconds`) | `180`s in `heartbeat.py` (`45`s in `dashboard_api.py`) | Seconds after a worker's last heartbeat before it is classified as `OFFLINE`. Setting `180` explicitly avoids a mismatch where `dashboard_api.py` falls back to `45`s while 60s cron workers tick once per minute. | **Branch & Cloud:** `180` |
| **Long-Running Job Threshold (Seconds)** (`long_running_job_threshold_seconds`) | `120` seconds (`min 10`) | Duration threshold after which an in-progress job flags a worker as `STUCK` and raises a health alert (`heartbeat.py`). | **Branch & Cloud:** `120` (or `180` on Cloud for heavy multi-invoice shifts). |
| **Metrics Bucket Retention (Days)** (`metrics_retention_days`) | `90` days (`min 1`) | Retention window for 5-minute dashboard chart rollups (`jk_sync_metrics_bucket`) and master sync audit tables (`jk_sync_master_apply_log`, `jk_sync_master_poll_log`) before hourly pruning. | **Branch & Cloud:** `90` |
| **Cloud Stage 2 Workers** (`stage2_worker_count`) | `3` on Cloud (**Ignored on Branch**) | Target `numprocs` for Supervisor queue `jk_sync_stage2` when running `bench jk-sync sync-workers` (`deployment.py`, clamped `1..8`). Completely ignored when `is_cloud = 0`. | **Cloud (`8 vCPU / 32 GB`):** `3`<br>**Branch:** `0` (ignored) |
| **Cloud Stage 3 Workers** (`stage3_worker_count`) | `3` on Cloud (**Ignored on Branch**) | Target `numprocs` for Supervisor queue `jk_sync_stage3` (`deployment.py`, clamped `1..8`) handling parallel branch/warehouse POS consolidation lanes. Completely ignored when `is_cloud = 0`. | **Cloud (`8 vCPU / 32 GB`):** `3` *(do not exceed `3–4` to avoid MariaDB lock contention)*<br>**Branch:** `0` (ignored) |
| **Target Web Workers** (`gunicorn_worker_count`) | `6` on Cloud / `4` on Branch | Target Gunicorn web workers written to `sites/common_site_config.json` by `bench jk-sync sync-workers` (`deployment.py`, clamped `2..16`). | **Branch:** `4`<br>**Cloud (`8 vCPU / 32 GB`):** `6` |

---

## 4. Quick-Apply Configuration Presets

### A. Local Branch Server Preset (e.g. `BR01` / `test_sync`)
```bash
cd ~/frappe-bench
export SITE_NAME="$(cat ~/frappe-bench/sites/currentsite.txt)"

bench --site "$SITE_NAME" execute frappe.db.set_value --args '["Branch Sync Config", "Branch Sync Config", {
  "branch_id": "REPLACE_BRANCH_ID",
  "cloud_url": "https://cloud.jahankodak.com",
  "api_key": "REPLACE_API_KEY",
  "api_secret": "REPLACE_API_SECRET",
  "is_cloud": 0,
  "sync_v2_enabled": 1,
  "batch_size": 100,
  "inbox_payload_retention_days": 45,
  "status_change_retention_days": 30,
  "heartbeat_interval_seconds": 5,
  "heartbeat_timeout_seconds": 180,
  "long_running_job_threshold_seconds": 120,
  "metrics_retention_days": 90,
  "stage2_worker_count": 0,
  "stage3_worker_count": 0,
  "gunicorn_worker_count": 4
}]'
bench --site "$SITE_NAME" execute frappe.db.commit
bench --site "$SITE_NAME" jk-sync sync-workers --role branch
```

### B. Cloud Server Preset (`8 vCPU / 32 GB RAM`)
```bash
cd ~/frappe-bench
export SITE_NAME="$(cat ~/frappe-bench/sites/currentsite.txt)"

bench --site "$SITE_NAME" execute frappe.db.set_value --args '["Branch Sync Config", "Branch Sync Config", {
  "branch_id": "CLOUD",
  "is_cloud": 1,
  "sync_v2_enabled": 1,
  "batch_size": 100,
  "inbox_payload_retention_days": 45,
  "status_change_retention_days": 30,
  "heartbeat_interval_seconds": 5,
  "heartbeat_timeout_seconds": 180,
  "long_running_job_threshold_seconds": 120,
  "metrics_retention_days": 90,
  "stage2_worker_count": 3,
  "stage3_worker_count": 3,
  "gunicorn_worker_count": 6
}]'
bench --site "$SITE_NAME" execute frappe.db.commit
bench --site "$SITE_NAME" jk-sync sync-workers --role cloud
```

> [!IMPORTANT]
> Whenever you change `stage2_worker_count`, `stage3_worker_count`, or `gunicorn_worker_count` and run `bench --site "$SITE_NAME" jk-sync sync-workers`, apply the Supervisor update if prompted:
> ```bash
> sudo bench setup supervisor --user frappe --yes
> sudo supervisorctl reread
> sudo supervisorctl update
> sudo supervisorctl restart frappe-bench-workers: frappe-bench-web:
> ```
