# ERPNext Environment Initialization & Setup Report

This report summarizes the completed steps and specifications for your ERPNext/Frappe development environment.

## 📋 Task Checklist & Verification Status

| Task / Goal | Status | Details / Verification |
| :--- | :---: | :--- |
| **Verify Dependencies** | 🟢 Done | Node.js, Python, Yarn, Pip, and Docker are available. |
| **Clone Frappe & ERPNext** | 🟢 Done | Manually provisioned via stable v15 archives to prevent network timeouts. |
| **Configure Upstreams** | 🟢 Done | `frappe` and `erpnext` remotes configured directly to official GitHub repositories. |
| **Initialize Custom App** | 🟢 Done | Scaffolding for `ziad_app` created using `--no-git`. |
| **Custom App Git Config** | 🟢 Done | Manually initialized Git, set user/email config, committed files, and set remote origin to `https://github.com/Mohammad-Mansoor/new_erp_next.git`. |
| **Spin up MariaDB Container** | 🟢 Done | Spun up MariaDB 10.6 container via `mirror.gcr.io` to bypass connection resets. Mapped to port `3306`. |
| **Launch Redis Services** | 🟢 Done | Started background processes for Redis Cache (13000) and Redis Queue (11000). |
| **Create ERPNext Site** | 🟢 Done | Created `development.localhost` and bootstrapped the databases using client binaries. |
| **Install Custom App** | 🟢 Done | Installed `ziad_app` into `development.localhost` and built assets. |

---

## 🛠️ Dev Stack Topology

```mermaid
graph TD
    subgraph Host System [Host Environment]
        bench[Frappe Bench]
        redis_c[Redis Cache: 13000]
        redis_q[Redis Queue: 11000]
        mariadb_cli[MariaDB Client: 127.0.0.1]
    end

    subgraph Docker Container [Containerized Layer]
        db_srv[MariaDB Server: 3306]
    end

    subgraph Git Repositories [Version Control Layout]
        frappe_git[Frappe: upstream/official]
        erpnext_git[ERPNext: upstream/official]
        ziad_git[Ziad App: origin/new_erp_next]
    end

    bench -->|Connects| redis_c
    bench -->|Connects| redis_q
    bench -->|Uses CLI| mariadb_cli
    mariadb_cli -->|TCP Port 3306| db_srv
    bench -->|Tracks| frappe_git
    bench -->|Tracks| erpnext_git
    bench -->|Tracks| ziad_git
```

---

## 🚀 Environment Control Guide

To start developing, follow these sequential steps in your terminal:

1. **Start the Database Container**:
   ```bash
   docker start mariadb-erpnext
   ```
2. **Start the Redis Services**:
   ```bash
   redis-server frappe-bench/config/redis_cache.conf --daemonize yes
   redis-server frappe-bench/config/redis_queue.conf --daemonize yes
   ```
3. **Start the Bench Services**:
   ```bash
   export PATH=$HOME/.local/bin:$PATH
   cd frappe-bench
   bench start
   ```

You can now navigate to `http://development.localhost:8000` (or `http://localhost:8000`) in your web browser. Login credentials:
- **Username**: `Administrator`
- **Password**: `admin`
