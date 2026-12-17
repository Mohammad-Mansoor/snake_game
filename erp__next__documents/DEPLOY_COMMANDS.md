# ERPNext Deployment Commands Guide

This guide explains the step-by-step commands you need to run when you want to push your local changes to your repository and pull them onto your production server.

---

## 1. Pushing Changes (From Local/Development Environment)

Whenever you make changes to your custom app (`jahan_kodak`), you need to commit and push them to your Git repository.

```bash
# 1. Navigate to your custom app folder
cd apps/jahan_kodak

# 2. Stage all the modified files
git add .

# 3. Commit the changes with a descriptive message
git commit -m "Describe the changes you made here"

# 4. Push the changes to your remote repository (e.g., GitHub)
git push

# 5. Return to the main bench directory
cd ../..
```

---

## 2. Pulling & Applying Changes (On the Production Server)

After you have pushed your code, you need to log into your production server and apply those changes.

```bash
# 1. Navigate to your bench directory (adjust the path if necessary)
cd /home/frappe/frappe-bench  

# 2. Go into the app folder and pull the latest code from your Git repository
cd apps/jahan_kodak
git pull
cd ../..

# 3. Build the frontend assets (compiles and minifies JavaScript and CSS for the app)
bench build --app jahan_kodak

# 4. Migrate the database 
# This is CRUCIAL as it applies any schema changes and imports updated fixtures 
# (like Print Formats, Custom Fields, Workflows, etc.) from the database into the live site.
# NOTE: Replace [your-production-site-name] with your actual production site folder name.
bench --site [your-production-site-name] migrate

# 5. Restart the Frappe services
# This clears the cache and reloads the backend so that any new Python code takes effect.
bench restart
```

### Alternative Restart Commands
If `bench restart` doesn't work on your specific production setup (which depends on how it was installed), you can restart the services using supervisor:
```bash
sudo supervisorctl restart all
# OR
sudo systemctl restart supervisor
```
