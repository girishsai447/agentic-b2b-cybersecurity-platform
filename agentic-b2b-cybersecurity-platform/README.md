# Agentic CyberSecurity Platform

Agentic CyberSecurity Platform is a full-stack security operations platform for case management, alert triage, enrichment, playbook execution, knowledge handling, and agent-assisted workflow automation.

This repository contains the complete platform:

- `backend/` for the Django API, background workers, integrations, mock data, and domain logic
- `frontend/` for the React + Vite user interface
- `deploy/asp-compose/` for the single-host Docker Compose deployment
- `custom/` hooks for local modules, playbooks, SIEM definitions, and extra Python packages
- `docs/` for design and product material

## Deploy It

The recommended deployment path is the Docker Compose package under `deploy/asp-compose/`. It runs the platform on one host with HTTPS at the edge and PostgreSQL.

### Prerequisites

- Docker Desktop or Docker Engine with Compose support
- Enough disk space for the database, object storage, and logs
- A browser that can reach the host over HTTPS
- Optional: a real hostname and certificate if you do not want the self-signed demo certificate

### Quick start

1. Open `deploy/asp-compose/`.
2. Run the init script. If `.env` does not exist, it is created from `.env.example` with generated secrets.

	```bash
	./scripts/init.sh
	```

3. If you need extra Python dependencies for custom modules or playbooks, place them in `custom/requirements.txt` and pass pip arguments through the init script.

	```bash
	./scripts/init.sh --index-url https://pypi.org/simple
	```

4. If you need a proxy, set the usual environment variables before running init.

	```bash
	HTTP_PROXY=http://proxy.example:8080 HTTPS_PROXY=http://proxy.example:8080 \
	./scripts/init.sh --index-url https://pypi.org/simple
	```

5. Create an administrator after the stack is up.

	```bash
	docker compose exec asp-web python manage.py createsuperuser
	```

6. Open the frontend in your browser using the host and HTTPS port from `.env`.

### Important deployment notes

- The frontend only serves HTTPS.
- If `certs/asp.crt` and `certs/asp.key` do not exist, the frontend generates a self-signed certificate on first start.
- The default certificate SANs include the configured public hostname, `localhost`, and `127.0.0.1`.
- Management UIs for Redis Stack and RustFS are exposed on their own ports by design.
- Do not leave placeholder values in `.env`; the init script refuses to start with obvious placeholder secrets.

### Demo data

The repository includes a mock data importer under `backend/mock/import_mock_data.py`. It seeds a realistic demo workload with cases, alerts, artifacts, enrichments, knowledge, and playbooks.

Because the backend image excludes `backend/mock/`, you may need to copy or mount that folder into the running backend container before invoking the importer.

## Architecture

The platform is split into a thin browser client, a Django API layer, worker processes, and external state services.

```mermaid
flowchart LR
  U[User Browser] --> F[Frontend\nReact + Vite + Ant Design + Nginx]
  F --> W[Web API\nDjango WSGI + Gunicorn]
  F --> A[ASGI API\nDjango ASGI + Uvicorn]
  W --> P[(PostgreSQL)]
  A --> P
  W --> R[(Redis Stack)]
  A --> R
  W --> S[(RustFS S3 Storage)]
  A --> S
  W --> X[Background Workers]
  X --> P
  X --> R
  X --> S
```

### Frontend

The frontend is a React application built with Vite and styled with Ant Design.

It provides the operator experience for:

- authentication and session handling
- dashboard summaries
- cases
- alerts
- artifacts
- enrichments
- playbooks
- knowledge records
- system settings

The frontend uses the API at `/api/` and renders the secure UI over HTTPS.

### Backend

The backend is a Django application split into domain-focused apps. The main API entry points live under `/api/` and are shared by the web and ASGI services.

Core backend domains include:

- `accounts` for users, authentication, API keys, LDAP, and permissions
- `dashboard` for overview metrics
- `cases` for investigations and case workflows
- `alerts` for incoming security events and alert triage
- `artifacts` for entities, indicators, and evidence items
- `enrichments` for enrichment results and external lookups
- `playbooks` for automation definitions and execution
- `knowledge` for reusable analytical knowledge
- `comments` for collaboration on operational records
- `attachments` for uploaded files and stored evidence
- `audit` for activity tracking
- `inbox` for operator task intake
- `webhook` for inbound or outbound integration events
- `settings` for platform configuration
- `mcp` and `agentic` for agent-oriented workflows and integrations
- `common` for shared API, pagination, logging, and helper code

### Background workers

The Compose stack runs dedicated worker processes for long-running automation tasks:

- module worker
- case analysis worker
- playbook worker
- ELK action worker

These workers let the UI stay responsive while automation and analysis continue in the background.

### State and storage services

- PostgreSQL stores relational platform data.
- Redis Stack provides caching and runtime coordination.
- RustFS provides S3-compatible object storage for attachments and generated files.

## How It Works

1. The operator opens the frontend in a browser over HTTPS.
2. The frontend authenticates with the backend using JWT or API key based access.
3. The main shell loads the operator workspace and routes into cases, alerts, artifacts, enrichments, playbooks, knowledge, and system settings.
4. The backend persists core records in PostgreSQL and stores binary attachments in RustFS.
5. Redis is used for cache-backed runtime state and coordination.
6. Background workers process automation jobs, case analysis, playbook actions, and other asynchronous work.
7. Custom definitions from `custom/` are loaded at runtime so local modules and playbooks can extend the platform without rebuilding the whole stack.

## User Flow

The normal operator flow is:

1. Sign in.
2. Review the dashboard.
3. Open a case or alert.
4. Inspect linked artifacts and enrichment results.
5. Review related knowledge.
6. Trigger or inspect playbooks.
7. Add comments, upload attachments, and track activity in the audit trail.
8. Adjust system integrations and automation settings when needed.

## Runtime Components

The Docker Compose deployment starts the following services:

- frontend HTTPS gateway
- Django WSGI web service
- Django ASGI service
- module worker
- case analysis worker
- playbook worker
- ELK action worker
- PostgreSQL 17
- Redis Stack
- RustFS
- one-time migration and dependency helper services

The frontend depends on the web and ASGI services being healthy before it reports healthy itself.

## Configuration

Most deployment settings live in `deploy/asp-compose/.env`.

Useful values include:

- `ASP_PUBLIC_HOSTNAME` for the public name used in certificates and browser-facing URLs
- `ASP_BIND` for the frontend bind address
- `ASP_HTTPS_PORT` for the HTTPS port exposed on the host
- `ASP_MANAGEMENT_BIND` for Redis and RustFS management UI exposure
- `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD`
- `REDIS_PASSWORD`
- `RUSTFS_ACCESS_KEY` and `RUSTFS_SECRET_KEY`

Custom runtime extensions live under `custom/`:

- `custom/modules/` for local modules
- `custom/playbooks/` for local playbooks
- `custom/data/modules/` for module development fixtures
- `custom/data/siem/` for SIEM schema files
- `custom/data/playbooks/` for playbook prompts
- `custom/requirements.txt` for extra Python dependencies

After changing only YAML or Python definitions in `custom/`, use the runtime refresh option in the UI. After changing Python dependencies, rerun the custom dependency install step and restart the affected containers.

## Repository Layout

- `backend/asp/` contains Django settings, URL routing, and ASGI/WSGI entry points
- `backend/apps/` contains the domain apps
- `backend/mock/` contains the synthetic SIEM and demo data generators
- `backend/playbooks/` contains built-in playbook logic
- `frontend/src/` contains the React application
- `deploy/asp-compose/` contains the production-style Compose deployment
- `docs/` contains supporting documentation and product material

## Development Commands

Frontend:

```bash
cd frontend
pnpm install
pnpm build
pnpm lint
```

Backend:

```bash
cd backend
python manage.py check
python manage.py migrate
python manage.py createsuperuser
```

If you are working inside the Docker Compose deployment, prefer running management commands through `docker compose exec` so they execute inside the same environment as the running services.

## Operational Notes

- Logs are written to `deploy/asp-compose/logs/` and are also available from `docker compose logs`.
- Static files are collected into a shared volume and served by the frontend container.
- The frontend container serves the UI over HTTPS only.
- If the browser shows an old favicon after a change, hard refresh once to clear cached browser assets.
- If you change custom code or dependencies, restart the relevant worker or web services after the change is loaded.

## Troubleshooting

- If a service stays unhealthy, check `docker compose ps` and the service logs first.
- If the frontend fails health checks, verify the certificate files, the HTTPS port, and that the web and ASGI services are healthy.
- If database or Redis startup blocks the stack, confirm the generated secrets in `.env` are valid and not placeholders.
- If uploads or generated files fail, check the RustFS credentials and bucket settings.
- If custom definitions are not picked up, refresh runtime definitions in the UI or restart the affected worker.

## License And Branding

This README documents the platform as Agentic CyberSecurity Platform. Internal service names and paths may still use short technical prefixes for compatibility with the existing deployment, but the user-facing platform is the Agentic CyberSecurity Platform.


---


