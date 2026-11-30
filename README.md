# TicketDesk Enterprise — Enterprise IT Service Management Platform

**TicketDesk Enterprise** is a full-stack corporate IT Service Management (ITSM) platform built to manage the end-to-end lifecycle of technical support incidents, service requests, Service Level Agreements (SLAs), knowledge base articles, role-based access control, file attachments, operational analytics, and compliance audit trails.

---

## 1. Technology Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Lucide React Icons, React Router v6, TanStack Query v5, Recharts, React Hook Form, Zod, Vitest
- **Backend**: Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2.0 ORM, Alembic Migrations, PyJWT, Bcrypt, Boto3
- **Database**: PostgreSQL 16 (with full relational schema, foreign keys, and composite indexes)
- **File Storage**: Pluggable `StorageProvider` supporting local disk (`STORAGE_PROVIDER=local`) and Amazon S3 (`STORAGE_PROVIDER=s3`) with pre-signed download URLs
- **Serverless Integration**: AWS Lambda S3 `ObjectCreated` event processor (`lambda/file_processor/handler.py`) with structured JSON CloudWatch logging

---

## 2. Quick Start (Local Development)

### Option A: Docker Compose (PostgreSQL + Backend + Frontend)

```bash
cp .env.example .env
docker compose up --build -d
```

### Option B: Running Backend & Frontend Directly

1. **Backend Setup**:
   ```bash
   cd backend
   pip install -r requirements.txt
   alembic upgrade head
   uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```
   *(On startup, the backend automatically verifies schema tables and seeds realistic enterprise demo data if empty.)*

2. **Frontend Setup**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
---

## 3. Running Automated Tests

- **Backend & AWS Lambda Pytest Suite**:
  ```bash
  python -m pip install -r backend/requirements.txt -r backend/requirements-test.txt
  PYTHONPATH=backend pytest backend/tests/test_api.py lambda/file_processor/tests/test_handler.py -v
  ```
- **Frontend Vitest Component & Utility Suite**:
  ```bash
  cd frontend
  npm test
  ```

---

## 5. Documentation Index

- [System Architecture](docs/architecture.md)
- [Database Schema & ER Diagram](docs/database_schema.md)
- [REST API Documentation](docs/api_documentation.md)
- [Local & AWS Cloud Deployment Guide](docs/deployment_guide.md)


## Current workflow and local data

See [Workflow and session behavior](docs/workflow_and_sessions.md) for ticket acceptance, transfers, closed work segments, SLA monitoring, and account isolation. Apply all Alembic migrations before starting an existing database.

Local databases, uploads, `.env` files, runtime caches, and generated account/login exports in `outputs/` are excluded from version control. Department accounts and ticket scenarios created in a local database are not part of this source repository. Configure a fresh environment using `.env.example`; development seed accounts listed above do not describe accounts in an existing local database.
