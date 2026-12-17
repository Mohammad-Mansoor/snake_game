# Production Deployment Guide: ERPNext & Jahan Kodak

This guide provides a comprehensive, step-by-step process for deploying Frappe, ERPNext (including Accounting and Manufacturing), the HRMS module, and the custom `jahan_kodak` app to a fresh Ubuntu production server (like a Hostinger VPS). 

It also includes the standard operating procedure for pulling future updates to your custom app.

---

## Part 1: Initial Server Setup & Prerequisites

### 1. Connect and Create a Dedicated User
Frappe cannot be run as the `root` user. You must create a dedicated user with `sudo` privileges.
```bash
# Log in as root
ssh root@YOUR_SERVER_IP

# Create frappe-user and grant admin privileges
adduser frappe-user
usermod -aG sudo frappe-user

# Switch to the new user
su - frappe-user
cd ~
```

### 2. Install System Dependencies
Update the server and install all required system packages, including Python, Redis, MariaDB, and Nginx.
```bash
sudo apt update && sudo apt upgrade -y

sudo apt install git python3-dev python3-pip redis-server mariadb-server mariadb-client xvfb libfontconfig wkhtmltopdf libmysqlclient-dev nginx curl supervisor pipx ansible -y
```

### 3. Install Node.js & Yarn
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g yarn
```

### 4. Configure the Database (MariaDB)
Frappe requires specific character encoding. Create a custom configuration file.
```bash
sudo tee /etc/mysql/mariadb.conf.d/frappe.cnf <<EOF
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
EOF

# Restart and secure MariaDB
sudo systemctl restart mariadb
sudo mysql_secure_installation
```
*(During secure installation: press Enter for current password, type `Y` to switch to unix_socket, type `Y` to set a new root password, and type `Y` for all subsequent prompts).*

---

## Part 2: Installing Bench & Framework

### 1. Install Bench CLI
```bash
pipx ensurepath
source ~/.bashrc
pipx install frappe-bench
pipx install uv
```

### 2. Initialize the Frappe Environment
```bash
bench init --frappe-branch version-15 frappe-bench
cd frappe-bench
```

---

## Part 3: Downloading Applications

Before creating a site, download all the required applications to your bench. In Frappe v15, ERPNext handles Accounting and Manufacturing, while HRMS is a standalone app.

```bash
# 1. Download ERPNext (Includes Accounting, Manufacturing, Inventory)
bench get-app erpnext --branch version-15

# 2. Download HRMS (Human Resources & Payroll)
bench get-app hrms --branch version-15

# 3. Download Your Custom App
bench get-app https://github.com/Mohammad-Mansoor/new_erp_next.git
```

---

## Part 4: Creating the Site & Installing Apps

### 1. Create the Site
```bash
bench new-site jahankodak.local
```
*(You will be prompted for your MySQL root password and asked to create an Administrator password for the ERPNext web dashboard).*

### 2. Install Apps onto the Site
The installation order is critical. You must install the core apps before your custom app, as your custom app modifies their structure.

```bash
bench --site jahankodak.local install-app erpnext
bench --site jahankodak.local install-app hrms
bench --site jahankodak.local install-app jahan_kodak
```

### 3. Enable Server Scripts & Scheduler
```bash
bench set-config -g server_script_enabled 1
bench --site jahankodak.local enable-scheduler
```

---

## Part 5: Production Setup (Going Live)

Set up Nginx and Supervisor to keep the server running 24/7.

```bash
# Fix a common PATH issue for the setup command
sudo ln -s /home/frappe-user/.local/bin/bench /usr/local/bin/bench

# Generate configs and start services
sudo bench setup production frappe-user

# Fix Nginx Permissions (Allows Nginx to read CSS/JS files)
chmod +x /home/frappe-user

# Final Asset Build and Cache Clear
bench build
bench clear-cache
sudo supervisorctl restart all
```

Your site is now fully deployed! Access it via your Server's IP address.

---

## Part 6: Future Maintenance & Updates Workflow

When you push new code, custom fields, or server scripts to your custom app's GitHub repository, follow this workflow on your VPS to pull the changes safely.

### How to update your Live Server:
Run these commands as `frappe-user` inside the `~/frappe-bench` directory:

```bash
# 1. Pull the latest code from GitHub
bench get-app jahan_kodak

# 2. Sync any new database fields or fixtures
bench --site jahankodak.local migrate

# 3. Rebuild the frontend assets (CSS/JS) if you made UI changes
bench build --app jahan_kodak

# 4. Clear the memory cache
bench clear-cache

# 5. Restart the background workers to apply Python logic changes
sudo supervisorctl restart all
```
