# Step 1: Migrate database schema & import fixtures
bench --site <site-name> migrate

# Step 2: Build / Recompile frontend assets (JS & CSS)
bench build --app jahan_kodak
# (or 'bench build' to rebuild all apps)

# Step 3: Clear site cache
bench --site <site-name> clear-cache

# Step 4: Restart supervisor services (background workers & web)
sudo supervisorctl restart all


# Export fixtures for a specific app (e.g. jahan_kodak)
bench --site <site-name> export-fixtures --app jahan_kodak

# Export fixtures for all installed apps
bench --site <site-name> export-fixtures

# Standard migration for a specific site
bench --site <site-name> migrate

# Run migrate on all sites managed by this bench
bench migrate

# Build frontend assets for a single app (faster)
bench build --app jahan_kodak

# Rebuild all apps' frontend assets
bench build

# Force clean rebuild (ignores cache, useful if UI changes are not reflecting)
bench build --force

# Force clean rebuild for a specific app
bench build --app jahan_kodak --force

# Clear Python and Redis backend cache
bench --site <site-name> clear-cache

# Clear website/portal page cache (if using ERPNext website)
bench --site <site-name> clear-website-cache

# Restart all supervisor processes (Gunicorn web, Redis workers, Socket.io)
sudo supervisorctl restart all

# Check current status of all supervisor services
sudo supervisorctl status

# Restart only background workers (without restarting the web server)
sudo supervisorctl restart frappe-bench-workers:*

# Restart only web workers
sudo supervisorctl restart frappe-bench-web:*

# Reload supervisor configuration if supervisor.conf changed
sudo supervisorctl reread
sudo supervisorctl update

# Restart the supervisor system daemon itself
sudo systemctl restart supervisor

# Reload / Restart Nginx web server
sudo systemctl reload nginx
sudo systemctl restart nginx