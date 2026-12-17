# Complete Guide: Initializing a Branch Server using a Production Database Dump

This document outlines the exact, step-by-step process for safely creating a perfect 1:1 mirror of your Production Server on your Local Branch Server, avoiding all sync timeout errors, deadlock crashes, and missing account bugs.

## Phase 1: Exporting the Production Dump
*These commands must be run on your **Production/Cloud Server**.*

**1. Navigate to your frappe-bench directory**
```bash
cd /home/frappe-user/frappe-bench
```

**2. Take a full backup of the database and files**
```bash
bench --site jahankodak.local backup --with-files
```

**3. Download the Backup Files**
To securely download these files from your Production Server to your Local Server via SSH, run the following command on your **Local Server's terminal**:
```bash
scp frappe-user@152.239.121.218:/home/frappe-user/frappe-bench/sites/jahankodak.local/private/backups/20260929_223956-jahankodak_local-* /tmp/
```
*(This command securely downloads the database, public files, and private files into the `/tmp/` directory on your local machine).*

---

## Phase 2: Preparing the Local Branch Server
*These commands must be run on your **Local Branch Server**.*

**1. Navigate to your local bench**
```bash
cd /home/anonymous/projects/erp_next/frappe-bench
```

**2. Download the missing HRMS app**
*Because your Production Server uses Salary Components and Payroll, your local server must have the HRMS app downloaded before restoring.*
```bash
bench get-app hrms
```

**3. Create a fresh site for the Branch (Optional but recommended)**
*If you want to start completely fresh and wipe out the old corrupted branch site, drop it and recreate it.*
```bash
bench drop-site branch01.local --force
bench new-site branch01.local
```

**4. Restore the Production Database Dump to the Branch Site**
*This command forcefully injects the production database and all attached files directly into the local branch.*
```bash
bench --site branch01.local restore /tmp/20260929_223956-jahankodak_local-database.sql.gz \
    --with-public-files /tmp/20260929_223956-jahankodak_local-files.tar \
    --with-private-files /tmp/20260929_223956-jahankodak_local-private-files.tar
```

**5. Migrate to ensure all apps and custom fields are synced perfectly**
```bash
bench --site branch01.local migrate
```

---

## Phase 3: Post-Restore Cleanup (In the ERPNext UI)
*Perform these steps in your web browser by logging into your Local Branch Server (`http://branch01.local:8000`).*

**1. Delete Historical Transactions**
When you restored the database, it brought over all Master Data (perfect!) but also all the Cloud's past transactions (Sales Invoices, POS Invoices, Stock Entries). If you want the branch to start at 0 stock and 0 sales:
- In the search bar, type **"Delete Company Transactions"** and open it.
- Select your Company.
- Type the Company name to confirm, and click **Delete**.
*This will wipe all ledgers, invoices, and stock locally, but leave all Items, Customers, Warehouses, and Accounts completely intact!*

**2. Configure the Branch Sync**
- In the search bar, search for **"Branch Sync Config"**.
- Set the **Cloud URL** to your production server URL.
- Set the **Branch ID** to this specific branch's ID (e.g., `branch01.local`).
- Enter the **API Secret**.
- Save.

bench --site branch01.local execute frappe.db.set_value --args '["Scheduled Job Type", "jk_sync.sync.master_data.poll_master_data", "last_execution", "2000-01-01 00:00:00"]'

bench --site branch01.local execute frappe.db.set_value --args '["Scheduled Job Type", "jk_sync.sync.outbox.process_outbox", "last_execution", "2000-01-01 00:00:00"]'



You are finished! The branch is now perfectly initialized, 100% synchronized, and ready to go. The automated incremental sync will take over from here flawlessly!
