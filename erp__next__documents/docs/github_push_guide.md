# The Ultimate Guide: Pushing UI Changes to GitHub in ERPNext

In ERPNext/Frappe, when you write Python or JavaScript files, they are automatically saved to your hard drive. 

However, when you use the Web UI (the Desk) to create **Print Formats, Custom Fields, Client Scripts, Workspaces, or Server Scripts**, those changes are saved inside the **MariaDB database**, *not* in your code files! 

If you just run `git push`, those UI changes will be left behind. To turn those database changes into code files so GitHub can track them, you must **export** them. 

Follow this 3-step checklist every single time you want to push to GitHub.

---

### Step 1: Export Your Database Changes to Code (Fixtures)

Whenever you are done making changes in the UI and are ready to push to GitHub, open your terminal and run this command:

```bash
bench --site development.localhost export-fixtures --app jahan_kodak
```

> [!NOTE] 
> **What does this do?** 
> Your `jahan_kodak` app is already configured (in `hooks.py`) to track UI customizations. When you run this command, Frappe reads the database and creates/updates JSON files in your `apps/jahan_kodak/jahan_kodak/fixtures/` folder. This includes all your Print Formats, Custom Fields, Workspaces, and Scripts!

### Step 2: Stage and Commit the New Files

Now that your database changes are converted into files in your app folder, you can use standard Git commands to stage and commit them.

Navigate to your app directory:
```bash
cd apps/jahan_kodak
```

Check what files were changed or added by the export:
```bash
git status
```
*(You should see files like `fixtures/print_format.json` or `fixtures/custom_field.json` in red).*

Add all changes and commit them:
```bash
git add .
git commit -m "feat: added new print formats and custom fields via UI"
```

### Step 3: Push to GitHub

Finally, push your code to your live repository:
```bash
git push origin main
```

---

### Step 4: Pulling on the Live Production Server

When you log into your live production server to receive these changes, running `git pull` is not enough, because the changes are just JSON files. You must tell the live server to inject those JSON files back into the live database.

Run these commands on your production server:

```bash
# 1. Pull the code from GitHub
cd apps/jahan_kodak
git pull upstream main 
# (Note: Use "git pull origin main" if your remote is named 'origin' instead of 'upstream')

# 2. Go back to your frappe-bench folder
cd ../..

# 3. Migrate the database (This is the magic command!)
bench --site [your-live-site-name] migrate
```

> [!IMPORTANT]
> **Why `bench migrate`?**
> When you run `bench migrate`, Frappe reads your `fixtures/` JSON files and automatically inserts those Print Formats, Custom Fields, and Scripts directly into your live production database.

### Summary Cheatsheet for Local Development
Every time you are ready to push your daily work:
1. `bench --site development.localhost export-fixtures --app jahan_kodak`
2. `cd apps/jahan_kodak`
3. `git add .`
4. `git commit -m "your message"`
5. `git push origin main`
