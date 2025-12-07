# SCD Final Project – Dockerized Node.js Vault App
**Saad Abdullah – 23i-3045**  
**December 2025**

Fully containerized Express + MongoDB application with complete CRUD, search, sort, export, backups, statistics, and Docker Compose orchestration.

## Features Implemented (Part 3)
- Search records by title or ID (case-insensitive)
- Sort records by title or creation date (ascending/descending)
- Export all data to `export.txt` with header
- Automatic backup on every create/delete operation (`backups/` folder)
- Vault statistics (total count, last modified, longest title, earliest & latest record)
- MongoDB integration with `.env` configuration
- File-based fallback (`vault.json`) if MongoDB is unavailable

## API Endpoints (Test Using curl)
```bash
curl http://localhost:3000/todo/1
curl http://localhost:3000/search?term=Learn
curl http://localhost:3000/search?term=2
curl http://localhost:3000/sort?field=title&order=asc
curl http://localhost:3000/sort?field=created&order=desc

curl -X POST http://localhost:3000/todo \
  -H "Content-Type: application/json" \
  -d '{"title": "Master Docker", "completed": false}'

curl -X DELETE http://localhost:3000/todo/1
curl http://localhost:3000/export
curl http://localhost:3000/stats

# Project Structure
# -----------------
# .
# ├── index.js            → Express server with all features
# ├── Dockerfile          → Node.js 16 Alpine build
# ├── docker-compose.yml  → MongoDB + backend + private network + volume
# ├── .gitignore          → Excludes .env, backups, export files
# ├── backups/            → Auto-generated backup files
# ├── export.txt          → Generated via /export
# └── README.md

# Quick Start (Clean Machine)
git clone https://github.com/Saad-Abdulah/SCD-Final-Project.git
cd SCD-Final-Project
docker system prune -a --volumes -f
docker compose up --build -d

# Stop & Clean
docker compose down -v

# Completion Summary
# - Parts 1–2: Environment & configuration setup
# - Part 3: All required features implemented
# - Parts 4–5: Docker manual deployment, networking, persistence
# - Parts 6–7: Docker Compose automated full clean-slate setup
# - Final: Fully working, production-ready, documented submission

# Project complete and ready for evaluation.
