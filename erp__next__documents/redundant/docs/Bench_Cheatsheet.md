# ERPNext & Bench Command Cheatsheet

This document serves as a quick reference for the most important `bench` commands and configuration files used to manage your ERPNext servers and sites.

---

## 1. Starting, Stopping, and Maintenance

### Development Environment
If you are developing locally, you manually start the server.
* **Start Server:** `bench start`
* **Stop Server:** `Ctrl + C` (in the terminal where it's running)

### Production Environment
In production (like your Hostinger VPS), the server runs automatically in the background using `supervisor`.
* **Start/Restart all services:** `sudo supervisorctl restart all`
* **Stop all services:** `sudo supervisorctl stop all`
* **Check status of services:** `sudo supervisorctl status`

### Pausing a Site (Maintenance Mode)
If you need to take a specific site offline temporarily for users while you make updates:
* **Turn ON Maintenance Mode (Stop access):** `bench --site [site-name] set-maintenance-mode on`
* **Turn OFF Maintenance Mode (Restore access):** `bench --site [site-name] set-maintenance-mode off`

---

## 2. Managing Sites

* **Create a new site:** `bench new-site [site-name]`
* **Delete a site completely:** `bench drop-site [site-name] --force`
* **Set default site:** `bench use [site-name]` (Tells Nginx/Bench which site to use if no site is specified).
* **Reset a site:** `bench --site [site-name] reinstall` (Wipes the database and installs a fresh Frappe core).

---

## 3. Managing Apps

* **Download an app from Git:** `bench get-app [repo-url]`
* **Install an app onto a site:** `bench --site [site-name] install-app [app-name]`
* **Uninstall an app from a site:** `bench --site [site-name] uninstall-app [app-name]`
* **Remove an app entirely from the server:** `bench remove-app [app-name]`

---

## 4. Updates & Caching (The "Fix-It" Commands)

Run these whenever you change Python code, Database schemas, or User Interfaces.

* **Sync Database Changes (Migrations):** `bench --site [site-name] migrate`
* **Recompile CSS/JavaScript:** `bench build` (Use `bench build --app [app-name]` to build just one app).
* **Clear Memory Cache:** `bench clear-cache` (Fixes UI glitches and permission caching).
* **Clear Website/Portal Cache:** `bench clear-website-cache`

---

## 5. Backups & Database

* **Take a manual backup:** `bench --site [site-name] backup` (Saves DB, Config, and optionally files).
* **Take a backup WITH files:** `bench --site [site-name] backup --with-files`
* **Restore a database:** `bench --site [site-name] restore /path/to/database.sql.gz`
* **Open MariaDB Console:** `bench --site [site-name] mariadb` (Logs you directly into the database).

---

## 6. Configuration Commands

* **Change a Global Config:** `bench set-config -g [key] [value]`
* **Change a Site Config:** `bench --site [site-name] set-config [key] [value]`

*Example: Enable Server Scripts*
`bench set-config -g server_script_enabled 1`

---

## 7. Important Configuration File Paths

Frappe relies heavily on `.json` files for configuration. Here is where they are and what they do.

### A. Global Configuration
**Path:** `frappe-bench/sites/common_site_config.json`
**Purpose:** Configurations that apply to *all* sites inside this bench.
* **What's inside:** Redis ports, default webserver port (8000), SocketIO port, background worker settings, and global flags (like `server_script_enabled`, `developer_mode`).

### B. Site-Specific Configuration
**Path:** `frappe-bench/sites/[site-name]/site_config.json`
**Purpose:** Secrets and configurations for one specific site.
* **What's inside:** The Database Name (`db_name`), Database Password (`db_password`), encryption key for secure data (`encryption_key`), and the `host_name` (the domain used to access the site). 

### C. Nginx Configuration
**Path:** `frappe-bench/config/nginx.conf`
**Purpose:** The routing rules for the internet to reach your site. It tells Nginx how to forward web traffic to the Python application and how to serve static files.

### D. Supervisor Configuration
**Path:** `frappe-bench/config/supervisor.conf`
**Purpose:** The blueprint for the background processes. It defines the Web Worker, the Redis Queues, and the Python Background Schedulers that run emails and automation.

### E. Static Assets Directory
**Path:** `frappe-bench/sites/assets/`
**Purpose:** This is where `bench build` drops the final, compiled CSS, JS, and image files. Nginx reads directly from this folder to serve the UI quickly. If permissions on this folder are broken, the site will look unstyled (No CSS).
