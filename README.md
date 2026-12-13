# Afterimage‑Achievement‑Tracker

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0d9488?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0f766e?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-1d4ed8?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-4f46e5?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

## Overview

Afterimage‑Achievement‑Tracker is a lightweight, extensible, and fully open‑source solution for recording, visualising, and analysing personal achievements across a wide variety of domains. Whether you are a gamer tracking in‑game milestones, a professional monitoring career goals, a student logging academic accomplishments, or a hobbyist documenting creative projects, this repository provides a flexible framework that can be tailored to your exact needs.

The core of the project is a clean, modular back‑end written in **Python 3.10+**, paired with a responsive **React** front‑end that runs in any modern browser. Data is stored in a portable **SQLite** database by default, but the architecture supports pluggable storage adapters (PostgreSQL, MySQL, or even cloud‑based NoSQL solutions) without requiring code changes.

All components are deliberately decoupled, making it straightforward to replace or extend any part of the stack. The project follows the **Clean Architecture** principles, ensuring that business logic remains independent from framework‑specific code. Comprehensive unit tests, type hints, and continuous‑integration pipelines guarantee reliability and maintainability over the long term.

The repository also includes a set of ready‑to‑use **templates** for common achievement categories (e.g., gaming, fitness, learning) and a **CLI** tool for power users who prefer terminal interaction. Documentation is written in Markdown and generated automatically for both developers and end‑users, so you can get up and running with minimal friction.

---

## Key Features

- **Multi‑Domain Support** – Pre‑built schemas for gaming, education, fitness, professional development, and a generic “custom” schema for any other use case.
- **Extensible Data Model** – Add new achievement types, custom fields, or hierarchical categories through simple JSON configuration files.
- **Responsive Web UI** – A React‑based dashboard with drag‑and‑drop widgets, filterable tables, and dynamic charts powered by Chart.js.
- **Command‑Line Interface** – Full CRUD (Create, Read, Update, Delete) operations from the terminal, ideal for scripting or automation.
- **Pluggable Storage Layer** – Out‑of‑the‑box SQLite; swap to PostgreSQL, MySQL, or a custom storage adapter with a single configuration change.
- **Role‑Based Access Control (RBAC)** – Define user roles (admin, contributor, viewer) and permissions at the API level.
- **Internationalisation (i18n)** – Built‑in support for multiple languages; translation files are stored in a simple key/value format.
- **Automated Backups** – Scheduled export of the database to JSON or CSV, with optional encryption using AES‑256.
- **Comprehensive Test Suite** – Over 200 unit and integration tests covering API endpoints, data validation, and UI components.
- **Dockerised Deployment** – Official Dockerfile and docker‑compose configuration for one‑click local or production deployment.
- **Theming Engine** – Light, dark, and custom themes that can be switched at runtime without page reloads.
- **Analytics & Reporting** – Generate PDF or HTML reports summarising progress over selectable time windows, complete with visualisations.

---

## Configuration

All configuration files are located in the `config/` directory and are written in **YAML** for readability. The most important files are described below.

### `config/app.yaml`

```yaml
app:
 name: Afterimage Achievement Tracker
 version: "1.3.0"
 environment: production # Options: development, testing, production
 debug: false
 secret_key: "YOUR_RANDOM_SECRET_KEY"
 allowed_hosts:
    - "localhost"
    - "127.0.0.1"
    - "yourdomain.com"
```

- **secret_key** should be a long, random string. Use a password manager to generate it.
- **allowed_hosts** restricts which domains can access the API; adjust for your deployment.

### `config/database.yaml`

```yaml
database:
 engine: sqlite # Options: sqlite, postgresql, mysql
 name: data/achievements.db
 user: ""
 password: ""
 host: ""
 port: ""
 pool_size: 10
```

- For PostgreSQL or MySQL, fill in the `user`, `password`, `host`, and `port` fields.
- The `pool_size` controls the number of concurrent connections; increase for high‑traffic environments.

### `config/achievements.yaml`

```yaml
categories:
 gaming:
    fields:
      - name: title
        type: string
        required: true
      - name: platform
        type: enum
        options: [PC, Console, Mobile]
        required: true
      - name: date_earned
        type: date
        required: true
      - name: points
        type: integer
        required: false
 fitness:
    fields:
      - name: activity
        type: string
        required: true
      - name: distance_km
        type: float
        required: false
      - name: duration_min
        type: integer
        required: false
      - name: date_completed
        type: date
        required: true
```

- Add new categories or modify existing ones by editing this file; the UI and API will reflect changes automatically after a restart.

### Environment Variables

The application also respects a set of environment variables for containerised deployments:

| Variable | Description | Default |
|----------|-------------|---------|
| `APP_ENV` | Application environment (development/production) | `production` |
| `DB_URL` | Full database URL (overrides `config/database.yaml`) | – |
| `LOG_LEVEL` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`) | `INFO` |
| `BACKUP_SCHEDULE` | Cron‑style schedule for automated backups | `0 2 * * *` (2 AM daily) |

---

## Usage Steps

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Afterimage-Achievement-Tracker.git
cd Afterimage-Achievement-Tracker
```

### 2. Set Up the Development Environment

#### Python Back‑End

```bash
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

#### Front‑End

```bash
cd frontend
npm install
```

### 3. Configure the Application

- Copy the example configuration files:

```bash
cp config/app.example.yaml config/app.yaml
cp config/database.example.yaml config/database.yaml
cp config/achievements.example.yaml config/achievements.yaml
```

- Edit `config/app.yaml` and `config/database.yaml` to match your environment.
- Generate a strong `secret_key` (e.g., using `openssl rand -hex 32`).

### 4. Initialise the Database

```bash
alembic upgrade head # Applies migrations
python scripts/create_admin.py # Creates an initial admin user
```

### 5. Run the Services

#### Option A – Local Development

```bash
# Terminal 1 – API
uvicorn app.main:app --reload

# Terminal 2 – Front‑End
cd frontend
npm start
```

Visit `http://localhost:3000` to interact with the UI, and `http://localhost:8000/docs` for the OpenAPI documentation.

#### Option B – Docker Compose (Production‑Ready)

```bash
docker compose up -d
```

The stack will start three containers: `api`, `frontend`, and `db`. Health checks are built‑in; you can monitor logs with `docker compose logs -f`.

### 6. Adding a New Achievement Category

1. Open `config/achievements.yaml`.
2. Add a new top‑level key under `categories` with a list of `fields`.
3. Restart the back‑end (`docker compose restart api` or stop/start the UVicorn process).
4. The new category will appear in the UI’s “Add Achievement” dialog automatically.

### 7. Generating a Report

```bash
python scripts/generate_report.py --category gaming --output reports/gaming_q1.pdf
```

Supported formats are `pdf`, `html`, and `csv`. The script accepts optional date filters (`--start-date`, `--end-date`).

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---------|--------------|------------|
| **API returns 500 Internal Server Error on startup** | Missing or malformed `app.yaml` | Validate YAML syntax (`yamllint config/app.yaml`). Ensure `secret_key` is present. |
| **Front‑End shows a blank page** | API endpoint unreachable (CORS or network issue) | Verify that the API is running on the expected port (`8000`). Check browser console for CORS errors and adjust `allowed_hosts`. |
| **Database migrations fail** | Alembic version mismatch or corrupted SQLite file | Delete `data/achievements.db` (if safe) and re‑run `alembic upgrade head`. For production, backup before deletion. |
| **Backup files are empty** | Incorrect `BACKUP_SCHEDULE` cron expression | Ensure the cron string follows standard syntax. Test manually: `python scripts/backup.py`. |
| **Role‑based permissions not enforced** | `RBAC` middleware not loaded | Confirm `app.yaml` has `environment: production` and that the `middleware` list includes `rbac`. Restart the service after changes. |
| **CLI commands hang** | Missing `DB_URL` environment variable in the terminal session | Export `DB_URL` before running CLI: `export DB_URL=sqlite:///data/achievements.db`. |
| **Chart.js graphs display “No data”** | Date filters exclude all records | Remove or adjust the date filter in the UI’s chart settings. Verify that records have correct `date_earned` values. |
| **Docker container exits immediately** | Port conflict on host machine | Change the host ports in `docker-compose.yml` (e.g., `8001:8000`). |
| **Internationalisation strings not loading** | Translation file missing a key | Add the missing key to `i18n/en.json` (or the appropriate locale file) and reload the page. |
| **Performance degrades with >10,000 records** | Default SQLite connection pool too small | Increase `pool_size` in `config/database.yaml` and consider switching to PostgreSQL for larger datasets. |

If a problem persists after following the above steps, consult the log files located in `logs/`. The log level can be increased by setting `LOG_LEVEL=DEBUG` in the environment.

---