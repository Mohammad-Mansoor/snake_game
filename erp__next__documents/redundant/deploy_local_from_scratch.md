# Local Branch Server Deployment & Debugging Guide (Step-by-Step)

This guide covers the **complete end-to-end setup of a fresh Jahan Kodak Local Branch Server** on **Ubuntu 24.04 LTS**, including:
1. Fresh OS, MariaDB, Frappe Bench, and all required apps (`payments`, `erpnext`, `hrms`, `jahan_kodak`, `jk_sync`).
2. **Restoring your Cloud backup** onto the new Branch site so all Companies, Chart of Accounts, Items, Customers, Users, Warehouses, and POS Profiles match Cloud identically.
3. **Converting the restored Cloud database into a Local Branch node** cleanly.
4. **Configuring, starting, and verifying production background workers & scheduler** in the exact required order.
5. **Canary testing, monitoring dashboards, upgrades, and step-by-step debugging.**

Every command below is copy-paste ready and explains **when** to run it and **what** it does.

---

## Architecture Overview: Which Workers Run on a Local Branch & Why

| Supervisor Program | Count | Role on Local Branch |
| --- | --- | --- |
| `frappe-bench-frappe-web` (`gunicorn`) | `4` | Serves the local ERPNext POS UI & Dashboards (`jk-branch-sync-monitor`, `jk-branch-master-monitor`) to branch cashiers/admins |
| `frappe-bench-frappe-schedule` | `1` | Triggers scheduled crons every **60 seconds**: `process_outbox` (`OUTBOX_SENDER`), `scheduled_poll_status_feedback` (`STATUS_POLLER`), `poll_master_data` (`MASTER_POLLER`), `collect_monitoring_snapshot`; every **5 minutes**: `scheduled_health_check`; every **1 hour**: `scheduled_retention_cleanup` |
| `frappe-bench-frappe-short-worker` | `1` | Executes queued Outbox V2 batch pushes, status feedback polls, master-data pulls, and monitoring snapshots |
| `frappe-bench-frappe-long-worker` | `1` | Executes long-running ERPNext reports, large master sync pulls, and hourly retention cleanup |
| `frappe-bench-redis-cache` & `redis-queue` | `2` | Local Redis cache, RQ job queue, and worker heartbeats |
| `frappe-bench-node-socketio` | `1` | Real-time Desk UI notifications |

> [!IMPORTANT]
> **Branch servers must NEVER run `jk_sync_stage2` or `jk_sync_stage3` workers.** Those queues run ONLY on Cloud. Running `bench --site "$SITE_NAME" jk-sync sync-workers --role branch` automatically ensures those Cloud-only workers are removed from `sites/common_site_config.json` and `Procfile`.

---

## Part A: Fresh Local Server Installation (Ubuntu 24.04 LTS)

### 1. System Update & OS Dependencies
*When to run: Once on a fresh branch machine, as `root` or a `sudo` user.*
*What it does: Installs base OS packages, Git, Python build headers, and `wkhtmltopdf`.*

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y \
  git curl wget software-properties-common cron xvfb \
  libfontconfig wkhtmltopdf libmysqlclient-dev \
  htop jq unzip
```

### 2. Create the Dedicated `frappe` User
*When to run: Once right after OS dependencies.*
*What it does: Creates the non-root `frappe` service account that owns `~/frappe-bench` and runs Supervisor processes.*

```bash
sudo adduser frappe
sudo usermod -aG sudo frappe
su - frappe
```

> [!IMPORTANT]
> After `su - frappe`, execute **all** remaining commands as the `frappe` user unless noted otherwise.

### 3. Install Python, Node.js, Yarn, Redis, Nginx, and Supervisor
*When to run: Once on fresh server.*
*What it does: Installs Frappe v15 language runtimes plus `nginx` and `supervisor` (so workers start automatically on boot and restart if a process exits).*

```bash
# Python 3.12 build & venv tools
sudo apt install -y python3-dev python3-pip python3-venv python3-virtualenv

# Node.js v20.x (Frappe v15 compatible)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g yarn

# Redis, Nginx, Supervisor
sudo apt install -y redis-server nginx supervisor
```

### 4. Install & Tune MariaDB (UTF8MB4 + Branch Sizing)
*When to run: Once before `bench new-site`.*
*What it does: Configures Frappe-required `utf8mb4` encoding and right-sizes InnoDB memory for a branch POS machine.*

```bash
sudo apt install -y mariadb-server mariadb-client

sudo tee /etc/mysql/mariadb.conf.d/60-jk-sync-local.cnf > /dev/null <<'EOF'
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

# Branch InnoDB & Binlog Hygiene (adjust buffer_pool to ~40% of Branch RAM, e.g. 4G on 8-16 GB RAM)
innodb_buffer_pool_size = 4G
innodb_log_file_size = 512M
innodb_flush_log_at_trx_commit = 1
max_connections = 150
lock_wait_timeout = 60
expire_logs_days = 7

[mysql]
default-character-set = utf8mb4
EOF

sudo systemctl restart mariadb
sudo mysql_secure_installation
```

### 5. Install Frappe Bench & Initialize `frappe-bench`
*When to run: Once as `frappe` user.*
*What it does: Installs `bench` and initializes Frappe v15 in `~/frappe-bench`.*

```bash
sudo pip3 install frappe-bench --break-system-packages

cd ~
bench init frappe-bench --frappe-branch version-15
cd ~/frappe-bench
```

### 6. Download Standard & Custom Jahan Kodak Apps
*When to run: Right after `bench init`.*
*What it does: Downloads `payments`, `erpnext`, `hrms`, `jahan_kodak`, and `jk_sync`.*

```bash
cd ~/frappe-bench

# Standard Frappe / ERPNext Apps
bench get-app payments
bench get-app erpnext --branch version-15
bench get-app hrms --branch version-15

# Custom Jahan Kodak Apps
bench get-app jahan_kodak https://github.com/Mohammad-Mansoor/new_erp_next.git
bench get-app jk_sync https://github.com/Mohammad-Mansoor/new_erp_next_jk_sync.git
```

*(If deploying a specific branch such as `feat/sync-v2-phase1a` before merging to `main`, append `--branch feat/sync-v2-phase1a` on the `jk_sync` `get-app` line.)*

### 7. Create the Local Site & Install All Apps
*When to run: Right after downloading all apps.*
*What it does: Creates an empty site database and installs all 5 apps (`payments`, `erpnext`, `hrms`, `jahan_kodak`, `jk_sync`) so Python/JS modules and dependencies exist before restoring the Cloud backup.*

Replace `branch01.local` with this branch's site name.

```bash
cd ~/frappe-bench
export SITE_NAME="branch01.local"

bench new-site "$SITE_NAME"
bench --site "$SITE_NAME" install-app payments
bench --site "$SITE_NAME" install-app erpnext
bench --site "$SITE_NAME" install-app hrms
bench --site "$SITE_NAME" install-app jahan_kodak
bench --site "$SITE_NAME" install-app jk_sync
bench use "$SITE_NAME"
```

---

## Part B: Restore the Cloud Backup onto the New Branch Site

### Step 1: Take a Fresh Full Backup on the Cloud Server
*Run on the **Cloud Server** via SSH:*

```bash
cd ~/frappe-bench
bench --site cloud.jahankodak.com backup --with-files
ls -lh sites/cloud.jahankodak.com/private/backups/ | tail -n 5
```

Transfer the 3 newest backup files (`*-database.sql.gz`, `*-files.tar`, `*-private-files.tar`) to `~/frappe-bench/backups/` on the new **Local Branch** server (for example using `scp`).

### Step 2: Restore the Cloud Backup & Migrate on the Local Branch
*When to run: On the **Local Branch Server**, right after Part A Step 7 and copying the backup files.*
*What it does: Replaces the empty local database & files with your Cloud master data, builds frontend assets (`jk_sync`), and runs schema migrations (`migrate`) so all DocTypes, raw `jk_sync_*` tables, and sequence counters (`jk_sync_local_outbox_seq`) match your codebase.*

```bash
cd ~/frappe-bench
export SITE_NAME="branch01.local"

# Replace filenames with the exact Cloud backup filenames in ~/frappe-bench/backups/
bench --site "$SITE_NAME" restore ~/frappe-bench/backups/REPLACE-database.sql.gz \
  --with-public-files ~/frappe-bench/backups/REPLACE-files.tar \
  --with-private-files ~/frappe-bench/backups/REPLACE-private-files.tar

# Align DB schema, Desk pages, and built JS assets with installed code
bench --site "$SITE_NAME" migrate
bench build --app jk_sync
bench --site "$SITE_NAME" clear-cache
```

---

## Part C: Convert the Restored Cloud Backup into a Local Branch Node (Critical!)

Right after restoring a Cloud backup, this local database is an **exact clone of Cloud**:
- `Branch Sync Config.is_cloud` is still `1` and `branch_id` is `CLOUD`.
- `jk_sync_worker_heartbeat` still contains old Cloud worker rows (causing false `OFFLINE` worker warnings on the local monitor).
- `Scheduler` may be disabled/paused from the backup restore.

Do **NOT** start Supervisor workers or enable the scheduler until you convert this site to Branch mode below!

### Step 1: Prerequisite Check on Cloud Server
Before linking this branch, make sure on the **Cloud Server**:
1. A **Cloud Branch Master** record exists with this branch's exact `branch_id` (e.g. `BR01`), `api_key`, `api_secret`, and `Is Active = 1`.
2. This branch's **Warehouse(s)** on Cloud have `Branch ID` = `BR01`.
3. Every cashier **User** operating at this branch has `Branch ID` = `BR01` on Cloud.

### Step 2: Set Local Branch Identity in `Branch Sync Config`
*When to run: Immediately after `migrate`, while scheduler is still off.*
*What it does: Switches `is_cloud` to `0`, assigns this branch's `branch_id` + Cloud URL + HMAC credentials, enables `sync_v2_enabled = 1`, resets `last_status_cursor = 0` for this fresh branch, and removes cloned Cloud-only runtime heartbeat/lock clutter (without touching ERPNext master data or `tabSeries`).*

Replace `BR01`, `https://cloud.jahankodak.com`, `REPLACE_API_KEY`, and `REPLACE_API_SECRET` with this branch's values from Cloud's **Cloud Branch Master**:

```bash
cd ~/frappe-bench
export SITE_NAME="branch01.local"

bench --site "$SITE_NAME" execute frappe.db.set_value --args '["Branch Sync Config", "Branch Sync Config", {
  "branch_id": "BR01",
  "cloud_url": "https://cloud.jahankodak.com",
  "api_key": "REPLACE_API_KEY",
  "api_secret": "REPLACE_API_SECRET",
  "is_cloud": 0,
  "sync_v2_enabled": 1,
  "batch_size": 100,
  "last_status_cursor": 0,
  "cursor_gap_detected": 0
}]'

# Remove ONLY cloned Cloud heartbeat/runtime lock/poll snapshots on this brand-new branch clone
# (Never deletes ERPNext business documents, masters, or tabSeries)
bench --site "$SITE_NAME" mariadb -e "
DELETE FROM jk_sync_worker_heartbeat;
DELETE FROM jk_sync_runtime_lock;
DELETE FROM jk_sync_cloud_master_poll;
DELETE FROM jk_sync_stage2_worker_lease;
DELETE FROM jk_sync_stage3_group;"

bench --site "$SITE_NAME" execute frappe.db.commit
```

Verify in SQL that `is_cloud` is `0` and `branch_id` is your exact branch ID:
```bash
bench --site "$SITE_NAME" mariadb -e "
SELECT field, value FROM \`tabSingles\`
WHERE doctype = 'Branch Sync Config'
  AND field IN ('branch_id', 'cloud_url', 'is_cloud', 'sync_v2_enabled', 'batch_size', 'last_status_cursor');"
```

Verify **Default Company** is set (`Global Defaults.default_company`, required when applying Cloud stock deltas):
```bash
bench --site "$SITE_NAME" mariadb -e "
SELECT field, value FROM \`tabSingles\` WHERE doctype = 'Global Defaults' AND field = 'default_company';"
```

---

## Part D: Configure & Start Production Branch Workers (Critical Order!)

Follow these exact commands so `frappe-web`, `frappe-schedule`, `short-worker`, `long-worker`, and Redis run automatically in production grade with zero `Worker Config: Drift`.

### Step 1: Reconcile `common_site_config.json` & `Procfile` for Branch Role
*When to run: Immediately after converting `Branch Sync Config` (`is_cloud = 0`), and after any future app upgrade.*
*What it does: Sets `gunicorn_workers = 4` (for `is_cloud = 0`), sets `background_workers = 1`, strips any Cloud-only `jk_sync_stage2` / `jk_sync_stage3` queues from `sites/common_site_config.json` and `Procfile`, and inspects `config/supervisor.conf`.*

```bash
cd ~/frappe-bench
export SITE_NAME="branch01.local"

bench --site "$SITE_NAME" jk-sync sync-workers --role branch
```

### Step 2: Generate & Start Production Supervisor + Nginx
*When to run:*
- **First-time fresh server install:** run `sudo bench setup production frappe --yes` first (generates Nginx + Supervisor configs and enables Supervisor on system boot).
- **Whenever `sync-workers` prints `supervisor_sync_required: true`:** run `bench setup supervisor` + `reread` + `update` + `restart`.

```bash
cd ~/frappe-bench

# A) FIRST-TIME FRESH SERVER ONLY:
sudo bench setup production frappe --yes

# B) Regenerate & load Supervisor cleanly for Branch workers:
sudo bench setup supervisor --user frappe --yes
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl restart frappe-bench-workers: frappe-bench-web:
sudo supervisorctl status
```

**Verify you see ALL of these `RUNNING` in `sudo supervisorctl status` (and NO `jk_sync_stage2` / `jk_sync_stage3`):**
- `frappe-bench-web:frappe-bench-frappe-web` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-schedule` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-short-worker-0` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-long-worker-0` (`RUNNING`)
- `frappe-bench-redis:frappe-bench-redis-cache` & `frappe-bench-redis:frappe-bench-redis-queue` (`RUNNING`)
- `frappe-bench-web:frappe-bench-node-socketio` (`RUNNING`)

### Step 3: Enable & Resume the Frappe Scheduler
*When to run: Right after Supervisor starts (restored backups often leave scheduler disabled/paused, which causes `Scheduler: OFF` in Branch Sync Monitor).*
*What it does: Enables the 60-second Outbox sender, Status Feedback poller, Master Data poller, and monitoring snapshot jobs.*

```bash
cd ~/frappe-bench
export SITE_NAME="branch01.local"

bench --site "$SITE_NAME" scheduler enable
bench --site "$SITE_NAME" scheduler resume
bench --site "$SITE_NAME" scheduler status
```

Output must say: `Scheduler is enabled for site branch01.local`.

### Step 4: Warm Heartbeats & Verify Branch Worker Health + Readiness
*When to run: Immediately after enabling the scheduler.*
*What it does: Immediately populates `jk_sync_worker_heartbeat` (so workers show `ONLINE` right away instead of waiting 60s), verifies `supervisor_sync_required = false`, and runs the pre-flight readiness check (`Branch ID`, `Cloud URL`, `api_key`, `api_secret`, `jk_sync_local_outbox_seq`, `POS User`/`Warehouse` branch mappings).*

```bash
cd ~/frappe-bench
export SITE_NAME="branch01.local"

# Clear cache so newly migrated Desk pages & JS bundles appear cleanly
bench --site "$SITE_NAME" clear-cache

# Immediately snapshot active Branch workers into jk_sync_worker_heartbeat
bench --site "$SITE_NAME" execute jk_sync.sync.heartbeat.collect_monitoring_snapshot

# Verify worker health & zero Supervisor drift (role must be BRANCH, supervisor_sync_required = false)
bench --site "$SITE_NAME" jk-sync worker-health

# Verify readiness (must show ready: true, blockers: [], unmapped_pos_users: [], unmapped_pos_warehouses: [])
bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.check_sync_readiness
```

---

## Part E: Initial Sync & Canary End-to-End Verification

### 1. Run First Master Data Pull & Readiness Check
*When to run: Right after Part D Step 4, before cashiers start billing.*
*What it does: Tests outbound HTTPS + HMAC auth to Cloud, pulls any newer Cloud updates created after the backup timestamp, and registers live heartbeats for `MASTER_POLLER` and `STATUS_POLLER`.*

```bash
cd ~/frappe-bench
export SITE_NAME="branch01.local"

# 1. Test Master Data & Stock Delta pull from Cloud
bench --site "$SITE_NAME" execute jk_sync.sync.master_data.poll_master_data

# 2. Test Status Feedback poll from Cloud (clears Cursor UNKNOWN state)
bench --site "$SITE_NAME" execute jk_sync.sync.outbox.scheduled_poll_status_feedback

# 3. Full JSON Local Sync Health Summary
bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.get_sync_health_summary
```

*(Note on Opening Stock: If the Cloud backup already had exact opening warehouse balances at cutover, you do **not** need `sync_opening_stock_from_cloud`. If this branch was provisioned from an older backup or blank stock, run `bench --site "$SITE_NAME" execute jk_sync.sync.master_data.sync_opening_stock_from_cloud` once.)*

### 2. Canary Shift Test (Before Opening Cashiers)
1. On the **Local Branch UI**, open **Branch Sync Monitor** (`/app/jk-branch-sync-monitor`) and confirm:
   - **Scheduler:** `ON`
   - **Redis / MariaDB:** `OK`
   - **Worker Config:** `In Sync`
2. Open **Branch Master Monitor** (`/app/jk-branch-master-monitor`) and confirm `MASTER_POLLER` is healthy.
3. Submit **1** `POS Opening Entry`, **1** `POS Invoice`, and **1** `POS Closing Entry` on the branch.
   - Verify their names are automatically prefixed with your `branch_id` (e.g. `BR01-ACC-PSINV-...`).
4. Wait 60–90 seconds (or trigger `process_outbox` + `scheduled_poll_status_feedback`), then verify in **Branch Sync Outbox**:
   - Status moves `PENDING` -> `SENDING` -> `SENT_AWAITING_PROCESSING` -> **`PROCESSED`**.
   - Both `Cloud Reference` (`cloud_docname`) and `Consolidated Sales Invoice` (`consolidated_sales_invoice`) are populated.

---

## Part F: Updating an Existing Branch Server Safely

Whenever new code is pushed to GitHub (`jk_sync` or `jahan_kodak`):

*What is automated vs. host-privileged:*
- **Automated (`bench migrate` / `jk-sync sync-workers`)**: updates schema/DocTypes/raw `jk_sync_*` tables, rebuilds `common_site_config.json` & `Procfile` for `is_cloud = 0` (removing any Stage 2/3 worker entries), and checks Supervisor drift.
- **Host-privileged (`sudo`)**: regenerating `config/supervisor.conf` and restarting Supervisor processes so running workers pick up the updated Python files.

```bash
cd ~/frappe-bench
export SITE_NAME="$(cat ~/frappe-bench/sites/currentsite.txt)"

# 1. Pull latest code
git -C apps/jahan_kodak pull
git -C apps/jk_sync pull

# 2. Build assets, migrate database, clear cache
bench build --app jk_sync
bench --site "$SITE_NAME" migrate
bench --site "$SITE_NAME" clear-cache

# 3. Reconcile Branch worker topology (never runs Cloud Stage 2/3 queues)
bench --site "$SITE_NAME" jk-sync sync-workers --role branch

# 4. Reload Supervisor & restart ALL Branch web/schedule/short/long workers
sudo bench setup supervisor --user frappe --yes
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl restart frappe-bench-workers: frappe-bench-web:

# 5. Verify all workers are RUNNING, ONLINE, and HEALTHY
sudo supervisorctl status
bench --site "$SITE_NAME" execute jk_sync.sync.heartbeat.collect_monitoring_snapshot
bench --site "$SITE_NAME" jk-sync worker-health
```

---

## Part G: Local Branch Dashboards & Complete Debugging Reference

### 1. Live Local Operations Dashboards
1. **Local Outbox & Sync Monitor:** `http://<branch-ip>/app/jk-branch-sync-monitor`
   - Shows overall health (`HEALTHY`, `DEGRADED`, `CRITICAL`, `OFFLINE`, `UNKNOWN`), Scheduler ON/OFF, Status Poller cursor & status, Redis & MariaDB connectivity/latency, Worker Config Sync/Drift, `OUTBOX_SENDER` / `STATUS_POLLER` / `short` / `long` / `schedule` heartbeats, Outbox counts (`PENDING`, `SENDING`, `RETRY_SEND`, `SENT_AWAITING_PROCESSING`, `BLOCKED_CLOUD`, `DEAD_LETTER_CLOUD`, `PERMANENT_FAILED`, `PROCESSED`), and filterable Outbox drill-down.
2. **Local Master Data & Stock Sync Monitor:** `http://<branch-ip>/app/jk-branch-master-monitor`
   - Accessible directly or via **Branch Sync Monitor -> Branch Master Monitor**.
   - Shows `MASTER_POLLER` heartbeat & recent poll runs (`jk_sync_master_poll_log`), Master Data upsert/rename audit log (`jk_sync_master_apply_log` for `Warehouse`, `Account`, `Item`, `Customer`, `POS Profile`, etc.), Local Master Inventory counts, and `Local Stock Sync Log` rows with full `error_message` & linked `Stock Entry`.

### 2. Local DocTypes & Raw Tables to Inspect

| DocType / Table | Purpose on Local Branch | When to Check It |
| --- | --- | --- |
| **`Branch Sync Outbox`** | Local outgoing event queue (`tabBranch Sync Outbox`) ordered strictly by `seq_id` | POS Opening/Invoice/Closing stuck in `PENDING`, `RETRY_SEND`, `SENT_AWAITING_PROCESSING`, `PERMANENT_FAILED`, or `DEAD_LETTER_CLOUD` |
| **`Local Stock Sync Log`** | Cloud-to-Local stock delta log (`status`, `stock_entry`, `retry_count`, `last_attempt_at`, `error_message`) | Stock added on Cloud failed locally or is missing a `Stock Entry` |
| **`Branch Sync Config`** | Local `branch_id`, `cloud_url`, `api_key`, `is_cloud=0`, `sync_v2_enabled=1`, `last_master_data_sync`, `last_status_cursor` | Sync completely stopped, `is_cloud=1` by mistake, wrong `cloud_url`, or cursor stuck |
| **`Cloud Rename Log`** | Master Data renames received from Cloud (`Pending` / `Success` / `Failed`) | Renamed Item or Customer failed locally |
| **`Error Log`** | `tabError Log` (`Outbox V2 Batch Send Error`, `Failed to inject stock delta...`, `Sync Polling Error`, `[JK Sync Alert]`) | Any HTTP 401/403/500, network, stock, or master error |
| `jk_sync_master_apply_log` | Per-record Master Data upsert/rename audit trail (`reference_doctype`, `reference_name`, `status`, `error_message`) | Check whether `Item`, `Customer`, `Warehouse`, `POS Profile` applied cleanly |
| `jk_sync_master_poll_log` | Every branch `poll_master_data()` run (`cursor_before`, `cursor_after`, `master_count`, `stock_count`, `error_count`, `status`) | Check if master polling is running or failing |
| `jk_sync_local_outbox_seq` | Monotonic sequence allocator for `Branch Sync Outbox.seq_id` | Inspect sequence allocation (**never reset or truncate!**) |
| `jk_sync_worker_heartbeat` / `jk_sync_runtime_lock` | Live worker heartbeats & cron singleton locks | Check stale/offline workers or stuck outbox cron lock |

### 3. Copy-Paste Local CLI & SQL Debugging Commands

```bash
cd ~/frappe-bench
export SITE_NAME="$(cat ~/frappe-bench/sites/currentsite.txt)"

# 1. Worker health, readiness, and full JSON health summary
bench --site "$SITE_NAME" jk-sync worker-health
bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.check_sync_readiness
bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.get_sync_health_summary

# 2. Check Supervisor workers & tail worker/scheduler logs
sudo supervisorctl status
tail -n 100 -f ~/frappe-bench/logs/schedule.log ~/frappe-bench/logs/schedule.error.log
tail -n 100 -f ~/frappe-bench/logs/worker.log ~/frappe-bench/logs/worker.error.log
```

```bash
# 3. Outbox summary by status
bench --site "$SITE_NAME" mariadb -e "
SELECT status, COUNT(*) AS cnt, MIN(seq_id) AS min_seq, MAX(seq_id) AS max_seq, MIN(creation) AS oldest
FROM \`tabBranch Sync Outbox\`
GROUP BY status
ORDER BY status;"

# 4. Failing, retrying, blocked, or stalled Outbox rows
bench --site "$SITE_NAME" mariadb -e "
SELECT name AS event_id, seq_id, event_type, source_docname,
       status, cloud_status, retry_count, next_retry_at,
       error_category, LEFT(last_error_summary, 140) AS error_summary
FROM \`tabBranch Sync Outbox\`
WHERE status IN ('RETRY_SEND', 'RETRYABLE_FAILED', 'PERMANENT_FAILED', 'BLOCKED_CLOUD', 'DEAD_LETTER_CLOUD', 'SENDING')
ORDER BY seq_id ASC LIMIT 50;"

# 5. Failed Local Stock Sync Logs (shows exact ERPNext error_message!)
bench --site "$SITE_NAME" mariadb -e "
SELECT status, COUNT(*) AS cnt FROM \`tabLocal Stock Sync Log\` GROUP BY status;

SELECT name AS stock_delta_id, item_code, warehouse, qty_change, status,
       stock_entry, retry_count, last_attempt_at, LEFT(error_message, 160) AS error_message
FROM \`tabLocal Stock Sync Log\`
WHERE status != 'PROCESSED'
ORDER BY modified DESC LIMIT 25;"

# 6. Recent Master Data poll & apply audit logs
bench --site "$SITE_NAME" mariadb -e "
SELECT polled_at, status, master_count, stock_count, rename_count, error_count, duration_ms, LEFT(error_message, 120) AS err
FROM jk_sync_master_poll_log
ORDER BY polled_at DESC LIMIT 15;

SELECT synced_at, reference_doctype, reference_name, action, status, LEFT(error_message, 140) AS err
FROM jk_sync_master_apply_log
WHERE status = 'FAILED'
ORDER BY synced_at DESC LIMIT 25;"

# 7. Branch Sync Config & runtime locks
bench --site "$SITE_NAME" mariadb -e "
SELECT field, value FROM \`tabSingles\` WHERE doctype = 'Branch Sync Config';
SELECT lock_name, locked_by, lease_expires_at, fence_version, updated_at FROM jk_sync_runtime_lock;"

# 8. Recent Local Sync Error Logs
bench --site "$SITE_NAME" mariadb -e "
SELECT creation, method, LEFT(error, 200) AS error_preview
FROM \`tabError Log\`
WHERE method LIKE '%Sync%' OR method LIKE '%Outbox%' OR method LIKE '%JK%' OR method LIKE '%Stock%' OR method LIKE '%Master%'
ORDER BY creation DESC LIMIT 20;"
```

### 4. Local Incident Recovery Playbooks

- **Trigger Outbox, Status Poll, or Master Data Pull Immediately (Manual):**
  ```bash
  bench --site "$SITE_NAME" execute jk_sync.sync.outbox.process_outbox
  bench --site "$SITE_NAME" execute jk_sync.sync.outbox.scheduled_poll_status_feedback
  bench --site "$SITE_NAME" execute jk_sync.sync.master_data.poll_master_data
  ```
- **Clear Large Backlog Faster After Multi-Day Internet Outage:**
  ```bash
  bench --site "$SITE_NAME" execute jk_sync.sync.outbox.process_outbox --kwargs '{"use_scheduler_lock": false}'
  ```
- **Test Cloud Connectivity & `AUTH_ERROR` (`PERMANENT_FAILED`):**
  ```bash
  curl -I https://cloud.jahankodak.com/api/method/ping
  ```
  Verify `Branch Sync Config` (`branch_id`, `api_key`, `api_secret`, `is_cloud=0`) matches **Cloud Branch Master** AND that the cashier `User` has `User.branch_id == <branch_id>` on Cloud. Then bulk-retry safely:
  ```bash
  bench --site "$SITE_NAME" execute jk_sync.sync.retry_ops.bulk_retry_outbox_events \
    --kwargs '{"names": ["REPLACE_WITH_EVENT_ID"], "reason": "Fixed Cloud Branch Master / User branch mapping"}'
  ```
- **`DEAD_LETTER_CLOUD` or `BLOCKED_CLOUD` in Local Outbox:**
  > [!WARNING]
  > **Never** delete or resend `DEAD_LETTER_CLOUD` / `BLOCKED_CLOUD` rows locally. Cloud already received the event and rejected it during Stage 2/3. Fix the issue on **Cloud** (`Branch Sync Inbox` -> **Reopen Dead Letter**), and this branch's 60s status feedback poll will automatically transition the local Outbox to `PROCESSED`.
- **Retry Failed `Local Stock Sync Log` Entries** *(via **Local Stock Sync Log** List View -> select `FAILED` rows -> **Actions -> Retry Selected Stock Deltas**, or CLI)*:
  ```bash
  bench --site "$SITE_NAME" execute jk_sync.sync.master_data.retry_local_failed_stock_deltas \
    --kwargs '{"names": ["REPLACE_WITH_STOCK_LOG_NAME"]}'
  ```
- **Recover Expired `SENDING` Outbox Lease (`expired_leases > 0`):**
  ```bash
  bench --site "$SITE_NAME" execute jk_sync.sync.outbox.recover_expired_outbox_leases
  ```
