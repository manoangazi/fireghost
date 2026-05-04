## Production-grade personal finance platform Firefly III + Ghostfolio both databases hosted on Neon Postgres
- Firefly + Ghostfolio both on Neon 
- automated pg_dump backups (7-version rotation) 
- optional offline restore mode (local DB rebuild) 

### model
- SaaS backend (Neon) 
- stateless apps (Docker) 
- backup pipeline (pg_dump rotation) 
A clean system design that is consistent, scalable, and maintainable.

1. SYSTEM OVERVIEW

```
                ┌──────────────────────────┐
                │ Windows Task Scheduler   │
                │ (daily backup trigger)   │
                └──────────┬───────────────┘
                           │
                    backup.bat
                           │
        ┌──────────────────┼──────────────────┐
        ▼                                     ▼
   Firefly III                         Ghostfolio
 (finance system)                 (investment system) 
        └──────────────┬──────────────────────┘
                       ▼
            Neon PostgreSQL (cloud DB)
```

2. FILE STRUCTURE

```
C:\finance-platform\
│
├── docker-compose.yml
├── .env
├── backup.bat
└── backups\
    ├── firefly_*.sql.gz
    ├── ghostfolio_*.sql.gz
```

3. DOCKER-COMPOSE (MINIMAL)

```
version: "3.9"

services:

  firefly:
    image: fireflyiii/core:latest
    container_name: firefly
    restart: unless-stopped
    ports:
      - "8080:8080"
    env_file:
      - .env

  ghostfolio:
    image: ghostfolio/ghostfolio:latest
    container_name: ghostfolio
    restart: unless-stopped
    ports:
      - "3333:3333"
    env_file:
      - .env
```
No databases here — Neon handles everything.

4. ENV FILE (.env)

```
# Firefly
DB_CONNECTION=pgsql
DB_HOST=your-neon-host.neon.tech
DB_PORT=5432
DB_DATABASE=firefly
DB_USERNAME=firefly_user
DB_PASSWORD=your_password
DB_SSLMODE=require
APP_KEY=base64:REPLACE_ME

# Ghostfolio
DATABASE_URL=postgresql://user:pass@your-neon-host.neon.tech:5432/ghostfolio?sslmode=require
```

5. BACKUP SCRIPT (THE CORE OF YOUR SYSTEM)

This replaces everything else.
```
@echo off

set BACKUP_DIR=C:\finance-platform\backups
set TS=%DATE:~10,4%-%DATE:~4,2%-%DATE:~7,2%_%TIME:~0,2%%TIME:~3,2%

if not exist %BACKUP_DIR% mkdir %BACKUP_DIR%

echo Backing up Firefly...

pg_dump "postgresql://USER:PASSWORD@HOST.neon.tech:5432/firefly?sslmode=require" > %BACKUP_DIR%\firefly_%TS%.sql

echo Backing up Ghostfolio...

pg_dump "postgresql://USER:PASSWORD@HOST.neon.tech:5432/ghostfolio?sslmode=require" > %BACKUP_DIR%\ghostfolio_%TS%.sql

echo Compressing...

powershell -Command "Compress-Archive -Path %BACKUP_DIR%\*.sql -DestinationPath %BACKUP_DIR%\backup_%TS%.zip"

del %BACKUP_DIR%\*.sql

echo Rotating backups (keep last 7)...

powershell -Command ^
"Get-ChildItem '%BACKUP_DIR%' -Filter '*.zip' | Sort-Object LastWriteTime -Descending | Select-Object -Skip 7 | Remove-Item -Force"

echo DONE
```

6. WINDOWS TASK SCHEDULER 

Create task: Trigger  Daily   02:00 AM 

Action

```
Program: C:\finance-platform\backup.bat
```

Settings

- Run whether user is logged in or not 
- Highest privileges 

7. FULL RESTORE PROCEDURE

If everything dies, you restore in 3 steps:

STEP 1 — recreate database schema (Neon already holds data)

Nothing needed unless DB was deleted.

STEP 2 — restore Firefly

```
psql "postgresql://..." < firefly_backup.sql
```

STEP 3 — restore Ghostfolio

```
psql "postgresql://..." < ghostfolio_backup.sql
```

STEP 4 — redeploy containers

```
docker compose up -d
```