# Cloud Server Deployment & Debugging Guide (Step-by-Step)

This guide covers everything required to deploy, configure, run, monitor, upgrade, and debug the **Jahan Kodak Cloud Server (Master Node)** from a fresh **Ubuntu 24.04 LTS** machine to full production grade with **multiple Stage 2 and Stage 3 workers**.

Every command below is copy-paste ready and explains **when** to run it and **what** it does.

> **Reference Hardware Profile (5 Branches / ~100,000 POS Invoices per Day):**
> - **Recommended Cloud Sizing:** `8 vCPU / 32 GB RAM / 400 GB SSD (NVMe)`
> - **Worker Allocation:** `6` Gunicorn web workers + `3` `jk_sync_stage2` workers + `3` `jk_sync_stage3` workers + `1` `short` worker + `1` `long` worker + `1` `schedule` process.

---

## Architecture Overview: Which Workers Run on Cloud & Why

Before installing, understand what each Supervisor process does on the Cloud server:

| Supervisor Program | Count | Role on Cloud |
| --- | --- | --- |
| `frappe-bench-frappe-web` (`gunicorn`) | `6` | Handles HTTPS ingress (`receive_sync_batch`, `get_branch_status_updates`, `get_master_updates`, `ack_stock_delta`) + Desk UI/Dashboards |
| `frappe-bench-frappe-schedule` | `1` | Runs 60s crons (`scheduled_stage2_fallback`, `scheduled_stage3_fallback`, `collect_monitoring_snapshot`), 5m `scheduled_health_check`, and 1h `scheduled_retention_cleanup` |
| `frappe-bench-frappe-short-worker` | `1` | Executes short background/cron jobs (fallback triggers, monitoring snapshots, standard Frappe short tasks) |
| `frappe-bench-frappe-long-worker` | `1` | Executes long standard ERPNext jobs and hourly retention cleanup |
| `frappe-bench-frappe-jk_sync_stage2-worker` | `3` | Dedicated RQ queue (`jk_sync_stage2`, 180s timeout) creating/submitting `POS Opening Entry`, `POS Invoice`, `POS Exchange`, `POS Closing Entry` across branches fairly |
| `frappe-bench-frappe-jk_sync_stage3-worker` | `3` | Dedicated RQ queue (`jk_sync_stage3`, 240s timeout) running single-writer per-warehouse/per-shift POS Closing consolidation & GL/SLE posting |
| `frappe-bench-redis-cache` & `redis-queue` | `2` | In-memory cache, RQ job queues, deduplication locks, and live worker heartbeats |

> [!IMPORTANT]
> **Dedicated `jk_sync_stage2` and `jk_sync_stage3` queues run ONLY on Cloud.** Never run them on Branch servers. On Cloud, `bench --site "$SITE_NAME" jk-sync sync-workers --role cloud` automatically configures them in `sites/common_site_config.json` and `Procfile`.

---

## Part A: Fresh Server Installation (Ubuntu 24.04 LTS)

### 1. System Update & OS Dependencies
*When to run: Once on a brand-new server, as `root` or a user with `sudo`.*
*What it does: Installs OS packages needed by Python, Frappe, PDF generation (`wkhtmltopdf`), MariaDB client headers, and tools.*

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y \
  git curl wget software-properties-common cron xvfb \
  libfontconfig wkhtmltopdf libmysqlclient-dev \
  htop jq unzip
```

### 2. Create the Dedicated `frappe` User
*When to run: Once right after OS dependencies.*
*What it does: Frappe/Bench must not run as `root`. Creates the `frappe` OS user and switches into its shell.*

```bash
sudo adduser frappe
sudo usermod -aG sudo frappe
su - frappe
```

> [!IMPORTANT]
> After `su - frappe`, execute **all** remaining commands as the `frappe` user unless noted otherwise.

### 3. Install Python, Node.js, Yarn, Redis, Nginx, and Supervisor
*When to run: Once on fresh server.*
*What it does: Installs Frappe v15 runtime dependencies plus `nginx` (reverse proxy) and `supervisor` (process manager that keeps all web, scheduler, and Stage 2/3 workers alive across crashes and reboots).*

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

### 4. Install & Tune MariaDB (UTF8MB4 + Cloud Sizing)
*When to run: Once before creating the Frappe site.*
*What it does: Installs MariaDB, enforces `utf8mb4` required by Frappe, and allocates InnoDB buffer pool + connection headroom for concurrent Stage 2/3 workers.*

```bash
sudo apt install -y mariadb-server mariadb-client

sudo tee /etc/mysql/mariadb.conf.d/60-jk-sync-cloud.cnf > /dev/null <<'EOF'
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

# Production InnoDB & Concurrency Tuning (for 32 GB RAM Cloud Server)
# Adjust innodb_buffer_pool_size to ~40-45% of total RAM (e.g. 14G on 32 GB, 6G on 16 GB)
innodb_buffer_pool_size = 14G
innodb_log_file_size = 1G
innodb_flush_log_at_trx_commit = 1
innodb_flush_method = O_DIRECT
max_connections = 300
lock_wait_timeout = 60

# Prevent binary logs from filling the SSD
expire_logs_days = 7

# Slow query visibility
slow_query_log = 1
long_query_time = 2

[mysql]
default-character-set = utf8mb4
EOF

sudo systemctl restart mariadb
sudo mysql_secure_installation
```

### 5. Install Frappe Bench & Initialize `frappe-bench`
*When to run: Once as `frappe` user.*
*What it does: Installs the `bench` CLI and initializes `~/frappe-bench` with Frappe v15.*

```bash
sudo pip3 install frappe-bench --break-system-packages

cd ~
bench init frappe-bench --frappe-branch version-15
cd ~/frappe-bench
```

### 6. Download All Required Apps (Standard + Jahan Kodak Custom)
*When to run: Right after `bench init`.*
*What it does: Downloads `payments`, `erpnext`, `hrms`, `jahan_kodak`, and `jk_sync` into `~/frappe-bench/apps/`.*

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

*(If deploying a specific branch such as `feat/sync-v2-phase1a` before it is merged to `main`, run `bench get-app jk_sync https://github.com/Mohammad-Mansoor/new_erp_next_jk_sync.git --branch feat/sync-v2-phase1a`.)*

### 7. Create the Cloud Site, Install Apps & Run Initial Migrate
*When to run: Right after downloading all apps.*
*What it does: Creates the site database, installs all 5 apps in dependency order, creates `jk_sync_*` raw tables, and compiles frontend JS/CSS assets.*

```bash
cd ~/frappe-bench
export SITE_NAME="cloud.jahankodak.com"

bench new-site "$SITE_NAME"
bench --site "$SITE_NAME" install-app payments
bench --site "$SITE_NAME" install-app erpnext
bench --site "$SITE_NAME" install-app hrms
bench --site "$SITE_NAME" install-app jahan_kodak
bench --site "$SITE_NAME" install-app jk_sync

bench --site "$SITE_NAME" migrate
bench build --app jk_sync
bench use "$SITE_NAME"
```

*(If restoring an existing Cloud database instead of starting empty: create the site & install apps above, run `bench --site "$SITE_NAME" restore /path/to/database.sql.gz --with-public-files /path/to/files.tar --with-private-files /path/to/private-files.tar`, then run `bench --site "$SITE_NAME" migrate && bench build --app jk_sync`.)*

---

## Part B: Configure Cloud Identity & Production Background Workers (Critical!)

Follow these commands **in exact order**. Running `jk-sync sync-workers --role cloud` **before** generating Supervisor ensures `jk_sync_stage2` and `jk_sync_stage3` workers are generated cleanly with zero drift.

### Step 1: Set Cloud Mode & Worker Counts in `Branch Sync Config`
*When to run: Immediately after `migrate`, before setting up Supervisor.*
*What it does: Marks this node as Cloud (`is_cloud = 1`), sets `branch_id = 'CLOUD'`, enables Sync v2 (`sync_v2_enabled = 1`), and stores target worker counts (`3` Stage 2, `3` Stage 3, `6` Gunicorn web workers) used by `jk-sync sync-workers`.*

```bash
cd ~/frappe-bench
export SITE_NAME="cloud.jahankodak.com"

bench --site "$SITE_NAME" execute frappe.db.set_value --args '["Branch Sync Config", "Branch Sync Config", {"branch_id": "CLOUD", "is_cloud": 1, "sync_v2_enabled": 1, "stage2_worker_count": 3, "stage3_worker_count": 3, "gunicorn_worker_count": 6, "inbox_payload_retention_days": 45, "status_change_retention_days": 30}]'
bench --site "$SITE_NAME" execute frappe.db.commit
```

*(You can verify or adjust these later in Desk -> **Branch Sync Config**.)*

### Step 2: Reconcile `common_site_config.json` and `Procfile` for Cloud Role
*When to run: Right after Step 1 (and after any future code pull or worker-count change).*
*What it does: Writes `workers.jk_sync_stage2` (`3` workers, 180s timeout), `workers.jk_sync_stage3` (`3` workers, 240s timeout), `gunicorn_workers = 6`, `http_timeout = 120`, updates `Procfile`, and checks if `config/supervisor.conf` needs host reload.*

```bash
cd ~/frappe-bench
export SITE_NAME="cloud.jahankodak.com"

bench --site "$SITE_NAME" jk-sync sync-workers --role cloud
```

### Step 3: Install & Start Production Supervisor + Nginx
*When to run:*
- **First-time fresh server install:** run `sudo bench setup production frappe --yes` (creates both `/etc/nginx/conf.d/frappe-bench.conf` and `/etc/supervisor/conf.d/frappe-bench.conf`, then starts all services).
- **Existing server after changing worker counts or pulling updates:** run `sudo bench setup supervisor --user frappe --yes` followed by `reread` / `update` / `restart`.

```bash
cd ~/frappe-bench

# A) FIRST-TIME FRESH SERVER ONLY:
sudo bench setup production frappe --yes

# B) Verify / reload Supervisor so all 3 Stage 2 + 3 Stage 3 workers start cleanly:
sudo bench setup supervisor --user frappe --yes
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl restart frappe-bench-workers: frappe-bench-web:
sudo supervisorctl status
```

**Verify you see ALL of these `RUNNING` in `sudo supervisorctl status`:**
- `frappe-bench-web:frappe-bench-frappe-web` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-schedule` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-short-worker-0` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-long-worker-0` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-jk_sync_stage2-worker-0`, `-1`, `-2` (`RUNNING`)
- `frappe-bench-workers:frappe-bench-frappe-jk_sync_stage3-worker-0`, `-1`, `-2` (`RUNNING`)
- `frappe-bench-redis:frappe-bench-redis-cache` & `frappe-bench-redis:frappe-bench-redis-queue` (`RUNNING`)
- `frappe-bench-web:frappe-bench-node-socketio` (`RUNNING`)

### Step 4: Enable & Resume the Frappe Scheduler
*When to run: Right after Supervisor starts (especially critical if you restored a backup where scheduler was disabled/paused).*
*What it does: Activates `frappe-schedule` crons for `scheduled_stage2_fallback`, `scheduled_stage3_fallback`, `collect_monitoring_snapshot`, `scheduled_health_check`, and `scheduled_retention_cleanup`.*

```bash
cd ~/frappe-bench
export SITE_NAME="cloud.jahankodak.com"

bench --site "$SITE_NAME" scheduler enable
bench --site "$SITE_NAME" scheduler resume
bench --site "$SITE_NAME" scheduler status
```

Output must say: `Scheduler is enabled for site cloud.jahankodak.com`.

### Step 5: Warm Heartbeats & Verify Production Worker Health
*When to run: Immediately after Step 4.*
*What it does: Takes an immediate heartbeat snapshot (instead of waiting 60s for the first cron tick) and verifies Redis, MariaDB, RQ queues, Supervisor sync (`in_sync: true`), and online workers.*

```bash
cd ~/frappe-bench
export SITE_NAME="cloud.jahankodak.com"

# Clear cache so new Desk pages & JS bundles load cleanly
bench --site "$SITE_NAME" clear-cache

# Register active Supervisor/RQ workers into jk_sync_worker_heartbeat immediately
bench --site "$SITE_NAME" execute jk_sync.sync.heartbeat.collect_monitoring_snapshot

# Verify worker health & zero Supervisor drift (must report overall_health.status = HEALTHY, supervisor_sync_required = false)
bench --site "$SITE_NAME" jk-sync worker-health

# Verify overall readiness (role = cloud, sync_v2_enabled = 1, scheduler_enabled = true)
bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.check_sync_readiness
```

### Step 6: Enable HTTPS with Let's Encrypt
*When to run: Once DNS A-record for `cloud.jahankodak.com` points to the Cloud server IP and ports 80/443 are open.*
*What it does: Provisions TLS certificates so branch servers communicate securely over `https://`.*

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d cloud.jahankodak.com
```

---

## Part C: Cloud ERPNext & Branch Credential Setup

### 1. Create Branch Credentials in `Cloud Branch Master`
> [!IMPORTANT]
> Cloud authenticates branches using **Cloud Branch Master**, **NOT** Cloud's `Branch Sync Config`. Create **one** `Cloud Branch Master` record for each branch (`BR01`, `BR02`, etc.).

1. Open `https://cloud.jahankodak.com` as `Administrator` and complete the ERPNext Setup Wizard if fresh.
2. Search **Cloud Branch Master** -> **New**.
3. Generate secure credentials from SSH:
   ```bash
   echo "API_KEY=$(openssl rand -hex 16)"
   echo "API_SECRET=$(openssl rand -hex 32)"
   ```
4. Enter:
   - **Branch ID**: exact ID, e.g. `BR01` (must match the Local Branch server **identically**, case-sensitive!)
   - **Branch Name**: e.g. `Branch 01`
   - **API Key**: generated hex key
   - **API Secret**: generated hex secret
   - **Warehouse**: branch primary warehouse (if applicable)
   - **Is Active**: **CHECKED (`1`)**
5. Save securely and copy `Branch ID`, `API Key`, and `API Secret` for setting up that Branch server.

### 2. Configure `Warehouse.branch_id` and `User.branch_id`
- **Warehouses**: Open **Warehouse List** on Cloud -> for every warehouse belonging to a branch, set **Branch ID (`branch_id`)** (e.g. `BR01`) so Cloud routes stock deltas accurately.
- **POS Users**: Open **User List** on Cloud -> for every branch cashier/POS user, set **Branch ID (`branch_id`)** (e.g. `BR01`) so Stage 1 user authorization (`stage1.py`) permits their POS submissions.
- Run `bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.check_sync_readiness` after setup to verify `blockers: []`.

---

## Part D: Updating an Existing Cloud Server Safely

Whenever new `jk_sync` or `jahan_kodak` code is pushed to GitHub:

*What is automated vs. host-privileged:*
- **Automated (`bench migrate` / `jk-sync sync-workers`)**: updates schema/DocTypes/raw `jk_sync_*` tables, builds/reconciles `common_site_config.json` & `Procfile`, and detects Supervisor drift.
- **Host-privileged (`sudo`)**: regenerating `config/supervisor.conf` and restarting Supervisor workers/web processes (`bench migrate` never calls `sudo`).

```bash
cd ~/frappe-bench
export SITE_NAME="$(cat ~/frappe-bench/sites/currentsite.txt)"

# 1. Pull latest code (use `git -C apps/jk_sync pull` if tracking a feature branch)
git -C apps/jahan_kodak pull
git -C apps/jk_sync pull

# 2. Rebuild assets & migrate database
bench build --app jk_sync
bench --site "$SITE_NAME" migrate
bench --site "$SITE_NAME" clear-cache

# 3. Reconcile worker config & check if Supervisor needs reload
bench --site "$SITE_NAME" jk-sync sync-workers --role cloud

# 4. Reload Supervisor & restart ALL web + Stage 2/3 + standard workers so new Python code loads into memory
sudo bench setup supervisor --user frappe --yes
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl restart frappe-bench-workers: frappe-bench-web:

# 5. Confirm all workers are RUNNING, ONLINE, and HEALTHY
sudo supervisorctl status
bench --site "$SITE_NAME" execute jk_sync.sync.heartbeat.collect_monitoring_snapshot
bench --site "$SITE_NAME" jk-sync worker-health
```

---

## Part E: Cloud Dashboards & Complete Debugging Reference

### 1. Live Cloud Operations Dashboards
1. **Branch-to-Cloud Sync Monitor:** `https://cloud.jahankodak.com/app/jk-cloud-sync-monitor`
   - Monitors Stage 1 ingestion, Stage 2 POS processing, Stage 3 consolidation, worker heartbeats (`ONLINE` / `STALE` / `OFFLINE`, `HEALTHY` / `UNHEALTHY`, `IDLE` / `BUSY` / `STUCK`), Redis & MariaDB latency, Supervisor config drift, per-branch throughput, and searchable `Branch Sync Inbox` drill-down.
2. **Cloud-to-Local Master & Stock Monitor:** `https://cloud.jahankodak.com/app/jk-cloud-master-monitor`
   - Accessible directly or via **Cloud Sync Monitor -> Cloud Master Monitor**.
   - Monitors each active branch's last Master Data poll (`jk_sync_cloud_master_poll`), true `Cloud Stock Sync Log` delivery status (`PENDING` -> `FETCHED` -> `ACKNOWLEDGED` / `FAILED`), `local_stock_entry`, `branch_error`, `Cloud Rename Log`, and Master Expansion errors.

### 2. Cloud DocTypes & Raw Tables to Inspect

| DocType / Table | Purpose on Cloud | When to Check It |
| --- | --- | --- |
| **`Branch Sync Inbox`** | Main Cloud queue (`tabBranch Sync Inbox`) for incoming branch POS events (Stage 1 -> 2 -> 3) | Missing POS Invoice/Closing, `DEAD_LETTER`, `BLOCKED_BY_DEPENDENCY`, `STAGE2_RETRY_WAIT` |
| **`Cloud Stock Sync Log`** | Outgoing stock deltas (`PENDING`, `FETCHED`, `ACKNOWLEDGED`, `FAILED`, `local_stock_entry`, `branch_error`) | Branch stock missing after Purchase Receipt/Stock Entry, or delta failed on branch |
| **`Cloud Branch Master`** | Per-branch HMAC keys (`branch_id`, `api_key`, `api_secret`, `is_active`) | `HTTP 401` / `AUTH_ERROR` reported by a branch |
| **`Branch Sync Config`** | Cloud role (`is_cloud=1`), `sync_v2_enabled`, worker counts, retention settings | Sync completely idle or Stage 1 rejecting batches |
| **`Cloud Rename Log`** / **`Customer Merge Log`** | Master record renames & customer merges pushed to branches | Renamed Item/Customer mismatch |
| **`Error Log`** | `tabError Log` (`[JK Sync Alert]`, `Sync v2 Stage 1`, `Master Sync Expansion Error`, etc.) | Exceptions or health alerts |
| `jk_sync_cloud_master_poll` | Latest master poll timestamp, cursor & record counts per branch | Branch not polling master data/stock deltas |
| `jk_sync_stage3_group` | Single-writer Stage 3 lane locks (`IDLE`/`LOCKED`, `current_event_id`, `lease_expires_at`) | Consolidation backlog or expired lane lease |
| `jk_sync_stage2_worker_lease` | Active Stage 2 branch claim leases | Stage 2 worker crash / lease stall |
| `jk_sync_dependency` / `jk_sync_dep_anchor` | Dependency graph edges & cached stage flags (`stage2_done`, `processed`) | Event stuck waiting or `BLOCKED_BY_DEPENDENCY` |
| `jk_sync_status_change` / `jk_sync_branch_cursor` | Status feed emitted to branches & monotonic cursor per branch | Branch `Outbox` not advancing from `SENT_AWAITING_PROCESSING` |
| `jk_sync_worker_heartbeat` / `jk_sync_runtime_lock` | Live worker heartbeats & cron singleton locks | `OFFLINE` workers or stuck fallback cron |

### 3. Copy-Paste Cloud CLI & SQL Debugging Commands

```bash
cd ~/frappe-bench
export SITE_NAME="$(cat ~/frappe-bench/sites/currentsite.txt)"

# 1. Worker health, readiness, and full JSON sync health
bench --site "$SITE_NAME" jk-sync worker-health
bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.check_sync_readiness
bench --site "$SITE_NAME" execute jk_sync.sync.monitoring.get_sync_health_summary

# 2. Supervisor process state & worker logs
sudo supervisorctl status
tail -n 100 -f ~/frappe-bench/logs/worker_jk_sync_stage2.log ~/frappe-bench/logs/worker_jk_sync_stage2.error.log
tail -n 100 -f ~/frappe-bench/logs/worker_jk_sync_stage3.log ~/frappe-bench/logs/worker_jk_sync_stage3.error.log
tail -n 100 -f ~/frappe-bench/logs/schedule.log ~/frappe-bench/logs/schedule.error.log ~/frappe-bench/logs/web.error.log
```

```bash
# 3. Inbox status summary by branch
bench --site "$SITE_NAME" mariadb -e "
SELECT branch_id, status, COUNT(*) AS cnt, MIN(creation) AS oldest
FROM \`tabBranch Sync Inbox\`
GROUP BY branch_id, status
ORDER BY branch_id, status;"

# 4. Failed, blocked, retry-wait, or dead-letter Inbox events
bench --site "$SITE_NAME" mariadb -e "
SELECT name AS event_id, branch_id, branch_seq_id, event_type, source_docname,
       status, failed_stage, retry_count, error_category,
       LEFT(last_error_summary, 120) AS error_summary,
       LEFT(blocked_reason_summary, 120) AS blocked_reason
FROM \`tabBranch Sync Inbox\`
WHERE status IN ('DEAD_LETTER', 'BLOCKED_BY_DEPENDENCY', 'STAGE2_RETRY_WAIT', 'STAGE3_RETRY_WAIT', 'FAILED')
ORDER BY modified DESC LIMIT 50;"

# 5. Expired or locked Stage 2 / Stage 3 leases
bench --site "$SITE_NAME" mariadb -e "
SELECT name, branch_id, event_type, status, locked_by, lease_expires_at,
       NOW() > lease_expires_at AS is_expired
FROM \`tabBranch Sync Inbox\`
WHERE status IN ('STAGE2_PROCESSING', 'STAGE3_PROCESSING')
ORDER BY lease_expires_at ASC LIMIT 50;

SELECT group_key, lane_type, branch_id, warehouse, status, locked_by, current_event_id,
       lease_expires_at, NOW() > lease_expires_at AS is_expired
FROM jk_sync_stage3_group
WHERE status != 'IDLE' OR lease_expires_at IS NOT NULL;"

# 6. Unsatisfied dependencies (why an Inbox row is waiting/blocked)
bench --site "$SITE_NAME" mariadb -e "
SELECT d.event_id, d.branch_id, d.depends_on_doctype, d.depends_on_name,
       d.required_stage, d.applies_to_stage, d.is_satisfied,
       a.stage2_done, a.processed, a.own_dead_letter_event_id
FROM jk_sync_dependency d
LEFT JOIN jk_sync_dep_anchor a
  ON a.doc_key = CONCAT(d.depends_on_doctype, '::', d.depends_on_name)
WHERE d.is_satisfied = 0
ORDER BY d.id DESC LIMIT 50;"

# 7. Cloud-to-Branch Stock Sync ACK status & Branch Master Poll health
bench --site "$SITE_NAME" mariadb -e "
SELECT branch_id, sync_status, COUNT(*) AS cnt, MAX(modified) AS latest
FROM \`tabCloud Stock Sync Log\`
GROUP BY branch_id, sync_status;

SELECT branch_id, last_poll_at, branch_cursor_sent, cloud_next_cursor,
       master_records_sent, stock_deltas_sent, last_status, LEFT(last_error, 120) AS err
FROM jk_sync_cloud_master_poll
ORDER BY last_poll_at DESC;"

# 8. Recent Sync Error Logs
bench --site "$SITE_NAME" mariadb -e "
SELECT creation, method, LEFT(error, 200) AS error_preview
FROM \`tabError Log\`
WHERE method LIKE '%Sync%' OR method LIKE '%JK%' OR method LIKE '%Stage%' OR method LIKE '%Master%'
ORDER BY creation DESC LIMIT 20;"
```

### 4. Cloud Incident Recovery Playbooks

- **Backlog stuck / workers offline (`QUEUE_OUTAGE`)**:
  ```bash
  sudo supervisorctl restart frappe-bench-workers:frappe-bench-frappe-jk_sync_stage2-worker:*
  sudo supervisorctl restart frappe-bench-workers:frappe-bench-frappe-jk_sync_stage3-worker:*
  bench --site "$SITE_NAME" execute jk_sync.sync.stage2_worker.scheduled_stage2_fallback
  bench --site "$SITE_NAME" execute jk_sync.sync.stage3_worker.scheduled_stage3_fallback
  ```
- **Reopen `DEAD_LETTER` Inbox events** *(fix missing stock/Item/Customer on Cloud first, then reopen via UI **Reopen Dead Letter** or CLI)*:
  ```bash
  bench --site "$SITE_NAME" execute jk_sync.sync.retry_ops.bulk_retry_inbox_events \
    --kwargs '{"names": ["REPLACE_WITH_EVENT_ID"], "reason": "Resolved root cause on Cloud", "allow_dead_letter": 1}'
  ```
- **Unblock `BLOCKED_BY_DEPENDENCY` events**: Never force-retry a blocked child directly — fix and reopen its upstream `DEAD_LETTER` parent (`POS Opening Entry` or `Customer`). The propagation worker automatically unblocks children.
- **Reset `FAILED` `Cloud Stock Sync Log` deltas after fixing missing branch Item/Warehouse** *(via **Cloud Stock Sync Log** List View -> select rows -> **Actions -> Reset Failed to Pending**, or CLI)*:
  ```bash
  bench --site "$SITE_NAME" execute jk_sync.sync.master_data.reset_failed_cloud_stock_logs \
    --kwargs '{"names": ["REPLACE_WITH_STOCK_LOG_NAME"]}'
  ```
