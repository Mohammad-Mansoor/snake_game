# ERPNext & Frappe Git Setup and Deployment Plan

In Frappe/ERPNext architecture, you **do not** version control the entire framework, bench, or official apps (`frappe`, `erpnext`, `hrms`). Instead, all of your customizations (custom DocTypes, Server/Client Scripts, Print Formats) must be packaged inside your custom app (`ziad_app`). **Only this custom app is tracked in GitHub**.

This ensures your app can be installed on any standard Frappe server cleanly, without breaking core framework updates.

## Phase 1: Setting up your Custom App (`ziad_app`) for GitHub

Your custom app is located at `/home/anonymous/projects/erp_next/frappe-bench/apps/ziad_app`. This folder already acts as a Git repository by default when created via `bench new-app`.

1. **Stage and Commit your Customizations:**
   Make sure all your starter code and customizations are inside this app directory. If you created custom DocTypes from the UI, ensure they are tracked in this app by setting their "Module" to your app's module.
   ```bash
   cd /home/anonymous/projects/erp_next/frappe-bench/apps/ziad_app
   git add .
   git commit -m "Initial commit: Starter code and customizations"
   ```

2. **Push to GitHub:**
   - Create an empty repository on GitHub (e.g., named `ziad_app`). Do NOT add a README, `.gitignore`, or license during creation.
   - Link your local app to the GitHub repository and push:
     ```bash
     git remote add origin <your-github-repo-url>
     git branch -M main
     git push -u origin main
     ```

## Phase 2: How to Track UI Customizations in GitHub

When you work in ERPNext, some changes are made directly via the web UI. To make sure these changes move to your live server, you must track them in your custom app using either **Modules** or **Fixtures**.

### 1. Creating NEW DocTypes (Forms/Tables) from the UI
If you create a completely *new* DocType:
- In the DocType creation screen, find the **Module** field.
- Set it to your custom app's module name (e.g., "Ziad App" instead of "Core" or "Selling").
- **What happens:** ERPNext will automatically generate the schema JSON, Python (`.py`), and JavaScript (`.js`) files directly into `/apps/ziad_app/ziad_app/doctype/your_doctype_name`. They are instantly ready to be tracked by Git!

### 2. Adding Fields, Client Scripts, or Server Scripts to EXISTING DocTypes
If you modify standard ERPNext DocTypes (like adding a custom field to "Sales Invoice", or writing a Client Script/Server Script in the UI), these are saved in the database by default. To extract them into your custom app so Git can track them, you must use **Fixtures**.

**Step A: Configure `hooks.py`**
Open `/apps/ziad_app/ziad_app/hooks.py` and add the `fixtures` array. List the DocTypes you want to export:
```python
fixtures = [
    "Custom Field",
    "Client Script",
    "Server Script",
    "Property Setter",
    "Print Format"
]
```
*(Pro tip: You can also use filters if you only want to export specific scripts, but exporting all of them is the easiest way to start).*

**Step B: Export the Fixtures**
Run this command in your `frappe-bench` directory:
```bash
bench export-fixtures
```
**What happens:** Frappe queries the database for all Custom Fields, Scripts, etc., and writes them into JSON and CSV files inside `/apps/ziad_app/ziad_app/fixtures/`. 

### 3. Commit and Push to GitHub
Now that your UI changes are saved as actual files in your app folder (either by the Module setting or by exporting fixtures), you just commit them:
```bash
cd apps/ziad_app
git add .
git commit -m "Added UI customizations: New fields and scripts"
git push
```

*(When you clone this on your live server and run `bench update`, ERPNext will read these files and inject your Custom Fields, Scripts, and new DocTypes directly into the live database!)*

## Phase 3: "Go Live" Deployment Procedure

When you are ready to deploy to a live production server, you cannot just "clone and run" the app directly, because it relies on the Frappe framework. A production Frappe environment requires setting up a production-ready bench.

Here is the standard procedure to deploy your application to a live server:

### Step 1: Prepare the Production Server
The live server must have MariaDB, Redis, Nginx, Node, and Python installed (the standard Frappe prerequisites). 
Install the `bench` CLI on the server and initialize a new empty bench:
```bash
bench init --frappe-branch version-15 frappe-bench
cd frappe-bench
```

### Step 2: Download Core Apps
Download the official ERPNext and HRMS apps to your production bench:
```bash
bench get-app erpnext --branch version-15
bench get-app hrms --branch version-15
```

### Step 3: Clone YOUR Custom App
Clone your starter code repository from GitHub into the production bench:
```bash
bench get-app <your-github-repo-url>
```

### Step 4: Create the Live Site and Install Apps
Create the production database site and install all the apps sequentially, ending with your custom app:
```bash
bench new-site live.yourdomain.com
bench --site live.yourdomain.com install-app erpnext
bench --site live.yourdomain.com install-app hrms
bench --site live.yourdomain.com install-app ziad_app
```

### Step 5: Start the Production Server
Run bench setup to configure Nginx and Supervisor for a production environment, then start the services:
```bash
bench setup production [your-linux-username]
```

---

## Future Updates (Updating the Live Server)

When you make changes locally, push them to GitHub, and want them on your live server, simply run these commands on the live server:

```bash
cd frappe-bench
bench --site live.yourdomain.com backup  # Always take a backup first!
bench update --reset
```
*(The `bench update` command will automatically pull the latest code for all apps from GitHub, run necessary database migrations, build frontend assets, and restart the server).*
